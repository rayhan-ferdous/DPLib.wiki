While working with database, nothing is special. If any state of any database/document is changed then simply you have to put a debug level log. Just emphasize on these points when you access (read/write/update/delete) database/document:

1. While accessing a database, refer it with an identifier first and then access with that identifier. E.g.
```python
db = couch['my_database']
```
2. While accessing a document in a database, do the same for that. E.g. 

```python
doc = db['515b8699bb33c6b84d5d71b9c900130d']
```
3. Never access database/document with tangled references. E.g. do not write to a document with 

```python
# BAD PRACTICE
couch['my_database']['515b8699bb33c6b84d5d71b9c900130d']['foo'] = 'new value'
```
or
```python
# BAD PRACTICE
db['515b8699bb33c6b84d5d71b9c900130d']['foo'] = 'new value'
```