Using debug is very easy. Whenever any objects state changes, call a debug level logger after that immediately.
By object state change, we mean - change in any kind of variable, identifier, reference, list, dictionary etc.

Just keep in mind these points:
1. If the change is happening inside a nested loop statement, then use debug in the inside most scope. It will automatically cover all the changes.
2. If it is about condition check or simple console output with print statement, then don't use debug because they are not changing any object sate. But you have to use debug inside an if statement's scope if it is changing any state.

```python
info_start.info(str(locals()))

print 'this is the main module scope'

x = value

if something:
    x = new value
else:
    print 'some message'
    
for i in range(1, 10):
    for j in range(1, 20):
        x = new calculated value
        for k in range(1, 30):
            y = something new
            x = really new value

print 'main module scope ends'

info_end.info('NONE' + str(locals()))
```

The code snippet above should look like below after putting some debug.

```python
info_start.info(str(locals()))

print 'this is the main module scope'

x = value
deb.debug(str(locals()))    # plain state change

if something:
    x = new value
    deb.debug(str(locals()))    # state changed
    
else:
    print 'some message'

for i in range(1, 10):
    for j in range(1, 20):
        x = new calculated value    # state changed but it is inside a loop scope
        for k in range(1, 30):
            y = something new
            x = really new value
            deb.debug(str(locals()))    # inside most place in a loop
            
print 'main module scope ends'

info_end.info('NONE' + str(locals()))
```
