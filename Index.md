The index is used for sorting. Items can be added, removed and looked-up in constant low time.<br>
It is comparable to HashSet in the standard-library.
```
Clusters.Index<T>
```

## Creation
To create an Index You need to specify the item-type.<br>
```
var index=new Clusters.Index<int>(); // Integer-index
var index=new Clusters.Index<String>(); // String-index
```

## Access
You can access items by position or by look-up:
```
int i=index.First; // Returns the first item in the index
int i=index.GetAt(0); // Same as above
bool found=index.Contains(5); // Returns if the index contains the number 5
var it=index.find(5); // Returns an iterator at number 5 if present
var it=index.find(5, FindFunc.BelowOrEqual); // Returns an iterator at number 5 or below
uint count=index.Length; // Returns the number of items in the index
```

## Modification
When adding an item it gets inserted at the right position automatically.<br>
You can overwrite an existing item by using the Set-function:
```
bool added=index.Add(5); // True
added=index.Add(6); // True
added=index.Add(5); // False - the item has existed already
index.Set(5); // Same as above without return value
bool removed=index.Remove(5); // Remove number 5 (true)
removed=index.Remove(4); // False - the item didn't exist
index.RemoveAt(0); // Remove item at position 0
index.Clear(); // Remove all items
```

## Enumeration
### Standard-Enumeration
```
foreach(var i in index)
    Console.WriteLine(i.ToString()); // Print items to screen in correct order
```
### Reverse-Enumeration
```
for(var it=index.End(); it.HasCurrent; it.MovePrevious())
    Console.WriteLine(it.Current.ToString()); // Print items to screen in reverse order
```
### Modifying while enumerating
```
for(var it=index.Begin(); it.HasCurrent; )
    {
    if(it.Current%2==0)
        {
        it.RemoveCurrent(); // Remove every even number
        continue;
        }
    it.MoveNext();
    }
```
