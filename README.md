# PwLog Official

A Java plugin project for Paper servers. The [Gradle configuration](build.gradle) targets Java 21, compiles against Paper API 1.21.1 and names the output `PwLog.jar`.

## Review before deployment

Authentication events can contain sensitive information. Review the [source and plugin resources](src/) before considering this plugin for a live server. This README makes no claim that a build redacts credentials.

- Test with synthetic accounts in an isolated environment.
- Check that logs contain only the event outcome and necessary timing information. Exclude passwords, command arguments and reusable secrets.
- Restrict access to logs and define when records expire.

The [legacy PwLog repository](https://github.com/nicholasgameproductions-rgb/pwlog) has a separate build history.
