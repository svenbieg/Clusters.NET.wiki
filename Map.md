The Map is an [Index](https://github.com/svenbieg/Clusters.NET/wiki/Index) with key-value-pairs.<br>
Items can be added, removed and looked-up in constant low time.<br>
It is comparable to the Dictionary in the standard-library.
```csharp
Clusters.Map<TKey, TValue>
```

## Creation
To create a map You need to specify the key- and the value-type.<br>
```csharp
var map=new Clusters.Map<int, int>(); // Integer-map with integer-values
var map=new Clusters.Map<String, String>(); // String-map with string-values
```

## Access
You can access items by position or by look-up:
```csharp
var item=map.First; // Returns the first item in the map
var item=map.GetAt(0); // Same as above
bool found=map.TryGet(0, out value); // Returns if the key exists and copies the value if present
bool found=map.Contains(5); // Returns if the map contains an item with a key of 5
var it=map.Find(5); // Returns an enumerator at the item with a key of 5 if present
var it=map.Find(5, FindFunc.BelowOrEqual); // Returns an enumerator at the item with a key of 5 or below
uint len=map.Length; // Returns the number of items in the map
```

## Modification
When adding an item it gets inserted at the right position automatically.<br>
You can overwrite an existing item by using the Set-function:
```csharp
bool added=Map.add(5, 0); // True
added=Map.add(6, 0); // True
added=Map.add(5, 1); // False - the item exists already
map.Set(5, 0); // Overwrites the item or adds it if doesn't exist
map[5]=0; // Same as above
bool removed=map.Remove(5); // Remove the item with a key of 5 (true)
removed=map.Remove(4); // False - the item didn't exist
map.RemoveAt(0); // Remove item at position 0
map.Clear(); // Remove all items
```

## Enumeration
### Standard-Enumeration
```csharp
foreach(var item in map)
    Console.WriteLine(item.Key+": "item.Value); // Prints every item to screen in correct order
```
### Reverse-Enumeration
```csharp
for(var it=map.End(); it.HasCurrent; it.MovePrevious())
    Console.WriteLine(it.Current.Key+": "+it.Current.Value); // Prints every item to screen in reverse order
```
### Modifying while enumerating
```csharp
for(var it=map.Begin(); it.HasCurrent; )
    {
    if(it.Key%2==0)
        {
        it.RemoveCurrent(); // Remove every even number
        continue;
        }
    it.MoveNext();
    }
```
