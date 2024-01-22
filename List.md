The most simple Cluster is the list. Items can be inserted and removed in constant low time.<br>
There is no comparable class in the standard-library. A common application could be a flowing text.
```
Clusters.List<T>
```

## Creation
To create a list You have to specify the item-type.<br>
```
Clusters.List<int> list; // Integer-list
Clusters.List<String> list; // String-list
```

## Access
You can access items by position: 
```
int i=list[0]; // Returns the first item in the list
int i=list.GetAt(0); // Same as above
uint len=List.Length; // Returns the number of items in the list
```

## Modification
```
list.Append(0); // Append a value of 0
list.InsertAt(0, 0); // Insert value 0 at position 0
list.SetAt(0, 0); // Set item at position 0 to 0
list.RemoveAt(0); // Remove item at position 0
list.Clear(); // Remove all items
```

## Enumeration
### Standard-Enumeration
```
foreach(int i in list)
    Console.WriteLine(i.ToSting()); // Print items to the screen
```
### Reverse-Iteration
```
for(var it=list.End(); it.HasCurrent; it.MovePrevious())
    Console.WriteLine(it.Current.ToSting()); // Print items to the screen
```
### Modifying while enumerating
```
for(var it=list.Begin(); it.HasCurrent; )
    {
    if(it.Current%2==0)
        {
        it.RemoveCurrent(); // Remove every even number
        continue;
        }
    it.MoveNext();
    }
```
