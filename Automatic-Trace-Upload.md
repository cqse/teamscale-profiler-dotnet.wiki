# Automatic Trace Upload

The profiler can automatically upload all produced trace files to Teamscale or
move them to a file system directory (e.g. a network share).

To configure this, set `COR_PROFILER_UPLOAD_DAEMON=1` and configure the uploader process
with the `UploadDaemon.json` file.

In all cases, you must specify an assembly from which to read the program version.
This will be used to select the correct PDB files to map the trace file contents
back to source lines in the original code.

- To upload to Teamscale, please configure the `teamscale` property of the JSON file
- To upload to a file system directory, please configure the `directory` property of
  the JSON file and delete the `teamscale` property

When properly configured, the uploader process will run in the background after the
profiler is launched for the first time. It writes a log file (`UploadDaemon.log`) to the
directory that contains the `UploadDaemon.exe`. To configure logging, you can edit the
`nlog.config` file in the same directory.

## Example: Teamscale upload

**UploadDaemon.json:**

```json
{
    "versionAssembly": "YourAssembly",
    "teamscale": {
        "url": "http://localhost:8080",
        "username": "build",
        "accessToken": "u7a9abc32r45r2uiig3vvv",
        "project": "your_project",
        "partition": "Manual Tests",
    }
}
```

## Example: Move to network share

**UploadDaemon.json:**

```json
{
    "versionAssembly": "YourAssembly",
    "directory": "\\\\yourserver.localdomain\\some\\directory",
}
```

