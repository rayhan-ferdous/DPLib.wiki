Consider toy this code snippet.
```python
def f(a, b):
    if something:
        do something
    else:
        do something other

    calculate something
    return a+b

def g(a, b, c):
    if something:
        do something
    else:
        return a+b+c
    
    return a*b*c

print 'this is the main module scope'

print 'main module scope ends'
```

Now, look at this modified toy code snippet with Info level logging with
`info_start.info(str(locals()))`
and
`info_end.info('return object name' + str(locals()))    # pass the return identifier name as info message`

```python
info_start.info(str(locals()))

def f(a, b):
    info_start.info(str(locals()))
    if something:
        do something
    else:
        do something other

    calculate something

    r = a+b    # always return something as an identifier
    info_end.info('r' + str(locals()))    # pass the return identifier name as info message
    return r

def g(a, b, c):
    info_start.info(str(locals()))
    if something:
        do something
    else:
        r = a+b+c    # always return something as an identifier
        info_end.info('r' + str(locals()))    # pass the return identifier name as info message
        return r

    r = a*b*c    # always return something as an identifier
    info_end.info('r' + str(locals()))    # pass the return identifier name as info message
    return r

print 'this is the main module scope'

print 'main module scope ends'

info_end.info('NONE' + str(locals()))    # if there is no return value, pass NONE
```