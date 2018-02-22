# Profiler Configuration

The profiler has several configuration options that can either be set as environment variables or configured with an settings file. Environment variables will overwrite configured values from the settings file.

## Environment Variables

| Environment variable              | Value                                    | Description                              |
| :-------------------------------- | :--------------------------------------- | :--------------------------------------- |
| COR_PROFILER_CONFIG               | Path, default `%COR_PROFILER_PATH%.config` | Path to the profiler configuration file, e.g. `C:\Program Files\Coverage Profiler\profiler.config` |
| COR_PROFILER_TARGETDIR            | Path, default `c:/users/public/`         | Target directory for the trace files, e.g. `C:\Users\Public\Traces` |
| COR_PROFILER_LIGHT_MODE           | `1` or `0`, default `0`                  | Enable ultra-light mode by disabling re-jitting of assemblies. |
| COR_PROFILER_ASSEMBLY_FILEVERSION | `1` or `0`, default `0`                  | Print the file and product version of loaded assemblies in the trace file. |
| COR_PROFILER_ASSEMBLY_PATHS       | `1` or `0`, default `0`                  | Print the path to loaded assemblies in the trace file. |
| COR_PROFILER_EAGERNESS            | Number, default `0`                      | Enable eager writing of traces after the specified amount of method calls (i.e. write to disk immediately). This should only be used in conjunction with light mode. |
| COR_PROFILER_PROCESS             | String (optional)                       | The (case-insensitive) name of the executable that should be profiled, e.g. `w3wp.exe`. All other executables will be ignored. |

Please note that the profiler is **also** configured with variables starting with the `COR_PROFILER_` prefix in case of .NET Core applications.

## Settings File

In the settings file you can specify the same configuration options as with environment variables using key-value pairs. The `COR_PROFILER_` prefix, however, is omitted, e.g.:

```
TARGETDIR=C:\Users\Public\Traces
LIGHT_MODE=1
ASSEMBLY_PATHS=1
EAGERNESS=100
```

Please note that you **cannot** register the profiler itself via the settings file, and you **cannot** set the `PROCESS` option via the settings file.