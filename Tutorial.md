# Instructions to Use
You will need to log every Python script. For each file you will need to do the following tasks.

# Importing library and configuration
download the `configuration.py` and save it in your current directory. Then import the library and its dependencies using,

```python
import configuration
import logging
```

## Setting Logger Name and Log File
After importing the libraries, set a global name to the logger for your script and also set a log file name. The logger name has to be script specific but the log file name has to be experiment specific. So, each script will have its own logger. On the other hand, we want all our logs to be in one place for a single experiment.
This should be done right after importing all libraries.

```python
# logger for the current script
logger_name = 'example_logger'

# log file for the whole experiment
log_file = 'provenance.log'
```

## Creating Loggers

```python
# create the loggers that you want to use in this file
# params : logger_name, output_file

info_start = configuration.logger_info_start(logger_name, log_file)
info_end   = configuration.logger_info_end(logger_name, log_file)

deb  = configuration.logger_debug(logger_name, log_file)

warn = configuration.logger_warn(logger_name, log_file)

err = configuration.logger_error(logger_name, log_file)

fatalerr = configuration.logger_fatal(logger_name, log_file)
```
> You have to do all these before the main task of any script starts.













