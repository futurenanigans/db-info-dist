# db-info

A read-only SQL Server catalog inspector for coding agents. This repository holds release archives of the db-info Claude Code plugin; install it from the [toolchest](https://github.com/futurenanigans/toolchest) marketplace:

```
/plugin marketplace add futurenanigans/toolchest
/plugin install db-info@toolchest
```

Alpha builds. The plugin carries the tool as one `bin/db-info.dll` and runs it with `dotnet`, so no native executable exists for Defender to quarantine; the first run of each release unpacks the tool into the per-user data folder. The prerequisite is the .NET 10 runtime on PATH. Nothing is installed globally.

The tool finds objects and columns, describes tables, indexes, procedure parameters and result shapes, traces dependencies, samples data and runs one guarded `SELECT`. Every command runs in a transaction that is rolled back, with `ApplicationIntent=ReadOnly` on the connection. Connection strings come only from user-secrets under id `db-info`, one `ConnectionStrings:<name>` key per database, so none passes through the command line. The `db-info` skill covers the commands and the configuration.

Each release lists the SHA-256 of its archive in `SHA256SUMS`; the toolchest entry pins the same hash, and Claude Code refuses an archive that does not match.
