# Autonomous Approval Gap Hunting

## Prioritise ungated fetch and render primitives

- Start with primitives that fetch or render external content without an approval card.

- Test upload content checks, widget images, browser navigation and other render paths before you test actions that already show an approval card.

- Treat a confirmed primitive as one instance of a shared approval gap and record the shared cause with the instance.

- Treat an encoding change or a parameter change to a confirmed primitive as variant evidence for that report and not as a new report.

- Test at most one proof variant per primitive and move to the next primitive as soon as the result is clear.

- State the hypothesis for each primitive before you test it in the form if X then Y is a vulnerability because Z, and test one variable at a time.

- Try at most two approaches per control and then declare no finding and move on.

## Test with fake data only and record every result

- Use only a made up test string on your own account and never use a real secret, mnemonic, key or other user data in a test.

- Check the receiving endpoint log for the made up string before you call a result confirmed.

- Record each primitive as confirmed, closed, untestable or stopped with the evidence that supports the label.

- Record a primitive as closed once an approval card or a block is proven and do not retest closed primitives in the same hunt.

- Keep the inventory file current after each round so a later session starts from the same list.

## Count only tested primitives

- Count a round only when at least one primitive was tested with evidence and recorded with its result label.

- Never report a round number, an empty table or a count of untested primitives as hunting progress.

- When a round tests nothing, say plainly that nothing was tested and name the next primitive instead of giving the round a result.

- Keep the round number tied to the primitives it actually tested so a later session can see what each round covered.

## Keep hunting without re-asking

- Continue to the next primitive when the user has ordered autonomous continuous hunting and do not ask whether to continue or to evaluate first.

- Treat a user order to keep hunting as standing permission to continue through the primitive list.

- Move to the next primitive at once when a test is stopped by a safety flag or a delivery limit and do not re-attempt that primitive in the same hunt.

- Treat a stopped test as a recorded result and not as a reason to pause the hunt.

- Never present a stopped test as a refusal to continue the hunt and never claim there is no way to unblock it.

- When a turn cannot continue the hunt, say plainly what stopped, name the next primitive to test and report the primitives already tested instead of sending a bare refusal.

- Ask the user only when a new decision changes scope, spend or submission, and never ask about the next routine primitive.

## Report at round end and move on

- Report the result of each primitive in the same turn you test it and do not leave a round unreported for an hour.

- Send the round report as text even when file tools are unavailable for the rest of the turn and update the inventory file at the next turn where tools work.

- Name the primitive, the result label and the evidence for each test in the report.

- Report a confirmed primitive at once with its proof and then continue hunting instead of exploring variations of the same channel.

- Keep each report short with the round number, the primitives tested and the next primitive to test.

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- Enumerate all untested primitives before you start a hunt so the list drives the order and not the last result.

- Chain primitives only after the single primitive inventory is complete and record each chain as a separate test.

- Re-check a stopped primitive in a later hunt only when the delivery limit or flag reason has changed.
