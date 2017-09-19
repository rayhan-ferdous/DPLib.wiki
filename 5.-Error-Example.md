Here is an example with an error handling with a toy example.

```python
info_start.info(str(locals()))

print 'this is the main module scope'

try:
    open a file
    read the file line by line
    count words

except IOError as e:
    err.error('e' + str(locals()))    # pass the exception object name as error message

    print 'file not found in specified directory'

info_end.info('NONE' + str(locals()))
```