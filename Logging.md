# Logging

Mongoid uses [Logrus](https://github.com/Sirupsen/logrus) to write structured logs.
This allows Mongoid to provide detailed logging when desirable to assist debugging efforts,
while avoiding unnecessary output during typical usage.

The level of logging can be controlled via the `MONGOID_LOG_LEVEL` environment variable.

From most critical (and least chatty) to least critical (and most scroll inducing):

- error
- warn
- info
- debug
- trace

If left unset `MONGOID_LOG_LEVEL`, the default setting is **info**.

## Examples

Run tests with **trace** level logging
```bash
#!/bin/bash

# from within the project root dir
export MONGOID_LOG_LEVEL=trace
grift test
#   (... enjoy your output ...)
```

# Notice
Log outputs may contain sensitive information. Always review your log outputs before sharing them.