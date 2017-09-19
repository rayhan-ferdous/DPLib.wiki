Say a fatal error occurred and the program aborted in the toy example below. Then we can log the process easily.

```python
info_start.info(str(locals()))

try:

    print 'this is the main module scope'
    
    try:
        open a file
        read the file line by line
        count words
    
    except IOError as e:
        err.error('e' + str(locals()))
    
        print 'file not found in specified directory'

except Exception as fat:
    fatalerr.critical('fat' + str(locals()))    # pass the Exception object name as fatal error message

    print 'any kind of exception that is not resolved'

info_end.info('NONE' + str(locals()))
```