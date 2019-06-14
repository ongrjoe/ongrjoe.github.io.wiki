* https://wikidocs.net/16

***
* https://www.tutorialspoint.com/python/python_dictionary.htm
* dictionary 정의
```
dict = {'Name': 'Zara', 'Age': 7, 'Class': 'First'}
print "dict['Name']: ", dict['Name']
print "dict['Age']: ", dict['Age']
```
* Updating Dictionary
```
dict = {'Name': 'Zara', 'Age': 7, 'Class': 'First'}
dict['Age'] = 8; # update existing entry
dict['School'] = "DPS School"; # Add new entry

print "dict['Age']: ", dict['Age']
print "dict['School']: ", dict['School']
```
* Delete Dictionary Elements
```
dict = {'Name': 'Zara', 'Age': 7, 'Class': 'First'}
del dict['Name']; # remove entry with key 'Name'
dict.clear();     # remove all entries in dict
del dict ;        # delete entire dictionary

print "dict['Age']: ", dict['Age']
print "dict['School']: ", dict['School']
```

### Built-in Dictionary Functions & Methods
* `cmp(dict1, dict2)` 
Compares elements of both dict.
 
* `len(dict)`
Gives the total length of the dictionary. This would be equal to the number of items in the dictionary.
 
* `str(dict)` 
Produces a printable string representation of a dictionary
 
* `type(variable)` 
Returns the type of the passed variable. If passed variable is dictionary, then it would return a dictionary type.
 

### Python includes following dictionary methods 
* `dict.clear()` 
Removes all elements of dictionary dict
 
* `dict.copy() `
Returns a shallow copy of dictionary dict
 
* `dict.fromkeys() `
Create a new dictionary with keys from seq and values set to value.
 
* `dict.get(key, default=None) `
For key key, returns value or default if key not in dictionary
 
* `dict.has_key(key) `
Returns true if key in dictionary dict, false otherwise
 
* `dict.items() `
Returns a list of dict's (key, value) tuple pairs
 
* `dict.keys() `
Returns list of dictionary dict's keys
 
* `dict.setdefault(key, default=None)` 
Similar to get(), but will set dict[key]=default if key is not already in dict
 
* `dict.update(dict2)` 
Adds dictionary dict2's key-values pairs to dict
 
* `dict.values()` 
Returns list of dictionary dict's values
 
