The code will look similar to this (another toy example).

```python
import configuration

log_file    = 'provenance.log'
logger_name = 'word_count_logger'

info_start = configuration.logger_info_start(logger_name, log_file)
info_end   = configuration.logger_info_end(logger_name, log_file)

deb = configuration.logger_debug(logger_name, log_file)

warn = configuration.logger_warn(logger_name, log_file)

err = configuration.logger_error(logger_name, log_file)

fatalerr = configuration.logger_fatal(logger_name, log_file)

######### start of main program ############

info_start.info(str(locals()))

print 'this is the main module scope'

x = value
deb.debug(str(locals()))  # plain state change

if something:
    x = new
    value
    deb.debug(str(locals()))  # state changed

else:
    print 'some message'

for i in range(1, 10):
    for j in range(1, 20):
        x = new
        calculated
        value  # state changed but it is inside a loop scope
        for k in range(1, 30):
            y = something
            new
            x = really
            new
            value
            deb.debug(str(locals()))  # inside most place in a loop

print 'main module scope ends'

info_end.info('NONE' + str(locals()))
```