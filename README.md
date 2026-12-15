# PwLog — security notice

**Do not deploy this version.** The current Java source includes a logging path that writes a password value into a record alongside player information. The previous README's claim that passwords are never recorded is therefore incorrect.

Authentication credentials must not be collected or stored by an audit plugin.

If this version has been installed on a server, disable it, restrict access to existing logs, investigate exposure and notify affected users so they can reset potentially compromised credentials (including reused passwords). Follow applicable incident-response and retention requirements when disposing of sensitive records.

## Requirements for a safe replacement

Record only non-sensitive authentication events, remove all credential collection, minimize personal data, and verify redaction with synthetic inputs before release. Access controls and a documented retention policy are required.

The repository also needs a build and plugin-entry-point review before it can be considered a supported Paper plugin.

This notice supersedes the previous installation and command instructions.
