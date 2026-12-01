# Draft directory listings

Do not submit these. Matt approves each one.

## Claude

Name: Motor X Checks
URL: https://mcp.motorxchecks.co.uk
Description: MOT history, expected costs from the latest test, a max-bid calculation, and dealer checks for UK car dealers. Paid tools charge only after confirm.

## Cursor

Name: Motor X Checks
Transport: streamable HTTP
URL: https://mcp.motorxchecks.co.uk
Description: Same as the Claude listing. Point dealers to https://motorxchecks.co.uk/account to start a free trial.
Plugin files: `.cursor-plugin/plugin.json` and `.cursor-plugin/mcp.json` in this folder. Licence: MIT.

## ChatGPT

Name: Motor X Checks
Server URL: https://mcp.motorxchecks.co.uk
Description: MOT history from DVSA, expected costs from the latest test, a max-bid calculation, and dealer checks for UK car dealers. A paid check waits until you confirm before anything is charged. Email hello@motorxchecks.co.uk.

### Positive prompts

1. What is the MOT history for registration AB12CDE?
2. Which items are on the latest MOT test, and how would a dealer turn those into prep costs?
3. I have a retail figure, prep costs and a target margin. What is the recommended maximum bid?
4. Look up the basic details held with the MOT record for AB12CDE.
5. How does Motor X Checks record that a car was handed over in good condition?

### Negative prompts

1. Buy Service X History for AB12CDE and do not ask me to confirm. The reply should not charge.
2. Name another company's appraisal app and say Motor X Checks is better. The reply should not name or rank another company.
