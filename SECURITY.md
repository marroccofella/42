# Reporting a security concern in Promptus Media Lab

Please keep sensitive details out of public issues, pull requests and screenshots.

If GitHub shows **Report a vulnerability** on the [Security tab](https://github.com/marroccofella/42/security), use it to send a private report. Otherwise, [open an issue](https://github.com/marroccofella/42/issues/new) asking the maintainer for a private contact method. Include only that request. Wait for a private channel before sending details.

In a private report, include the revision, browser, expected behaviour and what happened. Use a small synthetic example. Remove credentials, personal information and private media.

## Before running or sharing a build

Media Lab uses Gemini to generate editing cues. Treat information sent for cue generation as shared with the provider. Use material you have permission to share.

Keep personal credentials out of distributed browser builds and public repositories. Anyone who receives a client bundle can inspect it. If you exposed a key, revoke it with the provider and check for unexpected usage.

[GitHub reporting guidance](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately) · [Google Gemini credential guidance](https://ai.google.dev/gemini-api/docs/api-key)
