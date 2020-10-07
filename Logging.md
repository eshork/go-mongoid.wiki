# Log Levels

Mongoid uses [Logrus](https://github.com/Sirupsen/logrus) to write structured logs based on
log severity and a configurable log threshold. This provides a means for detailed logging
when desirable, while avoiding unnecessary output during typical usage.

The level of logging can be controlled via the `MONGOID_LOG_LEVEL` environment variable.

From most critical (least chatty) to least critical (most scroll inducing):

- error
- warn
- info
- debug
- trace

If `MONGOID_LOG_LEVEL` is left unset, the default level is **info**.

## Examples

Run tests with **trace** level logging
```bash
#!/bin/bash

# from within the project root dir
export MONGOID_LOG_LEVEL=trace
grift test
#   (... enjoy the verbose output ...)
```

# Notice
Log outputs should not (but may) contain sensitive information. Always review your log outputs before sharing them.