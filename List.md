The most simple Cluster is the List. Items can be inserted and removed in constant low time.<br>
It is comparable to the List class in the standard-library.
```csharp
Clusters.List<T>
```

## Creation
To create a List You have to specify the item-type.<br>
```csharp
var list=new Clusters.List<int>(); // Integer-list
var list=new Clusters.List<String>(); // String-list
```

## Access
You can access items by position: 
```csharp
int i=list.First; // Returns the first item in the list 
int i=list[0]; // Same as above
int i=list.GetAt(0); // ..
uint len=List.Length; // Returns the number of items in the list
```

## Modification
```csharp
list.Append(0); // Append a value of 0
list.InsertAt(0, 0); // Insert value 0 at position 0
list.SetAt(0, 0); // Set item at position 0 to 0
list.RemoveAt(0); // Remove item at position 0
list.Clear(); // Remove all items
```

## Enumeration
### Standard-Enumeration
```csharp
foreach(int i in list)
    Console.WriteLine(i.ToSting()); // Print items to screen
```
### Reverse-Enumeration
```csharp
for(var it=list.End(); it.HasCurrent; it.MovePrevious())
    Console.WriteLine(it.Current.ToSting()); // Print items to screen in reverse order
```
### Modifying while enumerating
```csharp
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
