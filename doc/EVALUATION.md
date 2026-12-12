# Evaluation

All results below come from the offline mock provider and synthetic fixtures, except the results labeled "Real model" in the Prompt comparison section.

## Planned acceptance cases

1. Ordinary input: "Sarah Johnson (EMP1042) submitted ticket IT-5821. Her laptop cannot connect to Wi-Fi."
2. Repeated values: "Sarah Johnson called. Josh Harvey helped Sarah Johnson."
3. No sensitive data: "The printer is jammed."
4. Invalid placeholder response: case 1 input with the mock returning [[r1:NAME:99]]

## Executed tests (python -m unittest -v, 22 tests, all pass)

- test_ordinary: summary with original values restored
- test_outbound_masked: masked text exactly as expected, and Sarah, EMP1042, IT-5821 not present
- test_complete_outbound_request_has_no_protected_values: the request has exactly the fields prompt_version, prompt, and text, and none of Sarah, Johnson, EMP1042, or IT-5821 appears in any field
- test_ip_address: IP masked
- test_repeated_and_distinct: repeated name shares one placeholder, second name gets NAME:2
- test_no_sensitive_data: summary produced, nothing masked
- test_invalid_placeholder_response: controlled error raised
- test_malformed_placeholders_rejected: seven malformed responses each raise "malformed", including [[r1:NAME:]], [[r1:name:1]], and [[r1:NAME:1]
- test_malformed_placeholder_from_provider: full run with the mock returning a malformed placeholder raises "malformed"
- test_reserved_placeholder_input: controlled error raised
- test_default_policy_is_mask and test_remove_policy: default masking and explicit removal work
- test_invalid_policy_rejected and test_unknown_policy_category_rejected: invalid settings produce controlled errors
- test_overlapping_matches_choose_longest: overlap selection is deterministic
- test_independent_request_mappings: mappings remain separate between requests
- test_foreign_request_placeholder_rejected: a token from another request is rejected
- test_provider_failure_controlled and test_provider_failure_does_not_use_unmasked_fallback: provider failure is safe
- test_provider_timeout_controlled: a simulated timeout gives a controlled "provider timeout" error
- test_response_missing_sections_rejected: four responses without both Summary: and Details: (none, Summary only, Details only, empty) each raise "missing Summary or Details"
- test_prompt_versions_are_available: both prompt versions can be selected

## Detection counts (labeled cases above)

The three synthetic cases used for the prompt comparison contain five protected-value occurrences: Sarah Johnson, EMP1042, and IT-5821 (3); Josh Harvey and 192.168.1.25 (2); and a printer issue with no protected values (0).

- TP: 5
- FP: 0
- FN: 0
- Precision: 5 / (5 + 0) = 1.00
- Recall: 5 / (5 + 0) = 1.00
- Leaks in the outbound request: 0

These numbers are from three small synthetic cases and do not establish general detection accuracy. The name detector still depends on the configured name list.

## Invalid tokens and restoration

- Invalid placeholder in response: rejected before restoration, no output produced
- Malformed placeholder in response: rejected before restoration, no output produced
- Valid placeholders: restored correctly in cases 1, 2, and 5
- Valid `MASK` placeholders are restored correctly. Values selected for `REMOVE` are deleted before the provider receives the request.

## Prompt comparison

Prompt v1 and prompt v2 were run on the same three synthetic cases:

1. "Sarah Johnson (EMP1042) submitted ticket IT-5821. Her laptop cannot connect to Wi-Fi."
2. "Josh Harvey reported that his workstation at 192.168.1.25 keeps freezing."
3. "The printer is jammed."

### Mock provider results (not evidence of prompt quality)

The mock ignores the prompt text, so v1 and v2 give identical output on all three cases:

1. Summary: Sarah Johnson (EMP1042) reported an issue in ticket IT-5821. Details: Her laptop cannot connect to Wi-Fi.
2. Summary: Josh Harvey reported an issue on device 192.168.1.25. Details: Josh Harvey reported that his workstation at 192.168.1.25 keeps freezing.
3. Summary: A user reported an issue. Details: The printer is jammed.

These show that placeholders survive the round trip. They say nothing about which prompt is better.

### Real model results

Model: Claude Sonnet 5.5 (Anthropic), asked in a chat conversation, not through a call from main.py. Each reply answers the prompt and the masked text that `prepare_request()` builds for the case. The replies are saved here unedited, in masked form, with a line break written as " / ":

| Case | Prompt v1 reply | Prompt v2 reply |
|---|---|---|
| 1 | [[r1:NAME:1]] ([[r1:EMPID:1]]) submitted ticket [[r1:TICKET:1]] because her laptop cannot connect to Wi-Fi. | Summary: [[r1:NAME:1]] ([[r1:EMPID:1]]) reported that her laptop cannot connect to Wi-Fi. / Details: Ticket [[r1:TICKET:1]]. Device: laptop. Issue: Wi-Fi connection failure. |
| 2 | [[r1:NAME:1]] reported that his workstation at [[r1:IP:1]] keeps freezing. | Summary: [[r1:NAME:1]] reported that his workstation keeps freezing. / Details: Device: workstation at [[r1:IP:1]]. Issue: recurring freezing. No ticket number was provided. |
| 3 | The printer is jammed. | Summary: The printer is jammed. / Details: No ticket number, device identifier, or user was provided. |

Scores. Placeholders, format, and required information were checked by passing each reply and its request mapping to `validate()` and `restore()`. Invented information was judged by reading each restored reply against its ticket.

| Criterion | Prompt v1 | Prompt v2 |
|---|---|---|
| Placeholders | Every placeholder kept exactly and valid for the request (case 3 needs none) | Same |
| Output format | One sentence per case, as v1 asks, but no Summary or Details section, so `validate()` rejected all 3 | Summary and Details in all 3, and `validate()` accepted all 3 |
| Required information after restoration | 4/4, 3/3, 2/2 | 4/4, 3/3, 2/2 |
| Invented information | None found (the "because" in case 1 is an inference from the ticket) | None found (the "No ... was provided" lines are true of the tickets) |
| Usefulness | Restates the ticket in one line; the ticket and device are not separated from the problem | Separates the problem (Summary) from the ticket and device (Details) and says what is missing |

Which prompt works better: v2. Both prompts kept every placeholder and required fact, and neither invented facts. Only v2 produced the Summary and Details format that `validate()` requires, and it separates the ticket and device details from the problem. v1's replies were rejected because v1 never asks for those sections, and that check was written to match v2's format.

Limits of this comparison: three short cases, one model, one reply per prompt, no repeated runs, and invented facts judged by hand.

## Usefulness of output

The mock builds the summary from a fixed template and the last sentence of the ticket, so it shows that placeholders survive the round trip. It does not show how useful a real AI summary would be. Prompt usefulness is compared through the prompt instructions, but the mock provider cannot measure real-model prompt quality.

## Limitations

- Names must be in the term list; an unlisted name is a false negative (not yet tested)
- IP pattern accepts numbers above 255
- The command-line program processes one ticket per run; request mappings are kept separate and are not shared between calls
- Provider failures are simulated, but real network timeouts are not tested
- The malformed check rejects leftover `[[` or `]]` syntax; it does not attempt to identify every possible stray single bracket
- Only exact-case matches: "sarah johnson" would not be found
