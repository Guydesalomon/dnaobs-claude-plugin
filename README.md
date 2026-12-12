# DNAObs for Claude

Gives Claude public [DNAObs](https://dnaobs.com) product help: guides, accepted DNA export formats and current analysis service availability.

## What the server's tools can do

All tools of the DNAObs server (`https://dnaobs.com/mcp`) are read-only.

- **Read:** search, list and open public help guides, check whether an export format or provider is accepted, and check public service availability.
- **Send, publish, delete, pay or change:** not possible. No tool does any of these.
- **Not possible:** uploading DNA files, reading your account or reports, interpreting a genome, or giving a diagnosis.

## Setup
Install the plugin and connect the `dnaobs` server. No sign-in is needed.

## Limits
Do not paste genetic data, medical history, credentials or private report links into the chat for these tools. Availability is an estimate, not the status of your analysis.

## Links

- [Privacy policy](https://dnaobs.com/privacy)
- [Terms of service](https://dnaobs.com/terms)
- [Support](https://dnaobs.com/contact)

## Install in Claude Code

```
/plugin install dnaobs --marketplace Guydesalomon/dnaobs-claude-plugin
```
