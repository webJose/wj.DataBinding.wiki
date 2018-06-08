# ObservableCollectionEx

This class inherits from the .Net-provided *ObservableCollection* class and provides a mechanism to freeze (and unfreeze) the *CollectionChanged* event.  The main purpose is to minimize impact of collection changes in collections bound to data-bound controls and therefore, the corresponding UI thread.

## How to Use

This class can be used instead of a regular *ObservableCollection* with no changes in code (other than the type change) since it inherits from this class.

Now, to take advantage of the new feature, a couple of extra lines need to be added:  Before making large changes to the collection items (or the contents of the collection), freeze the *CollectionChanged* event; now make the large changes; finally, unfreeze the *CollectionChanged* event.

**IMPORTANT**:  In order to unfreeze the event, code must call the **UnfreezCollectionNotifications** method as many times as the **FreezeCollectionNotifications** method was called.  Otherwise the events will not unfreeze.  For example, if The freezing method is called within a loop, the unfreezing method must be called in a loop that loops the same number of times.

```c#
//Let's imagine that there is a property named **SearchResults** of type *ObservableCollectionEx*
//that holds search results of some data type.

//First, we freeze the *CollectionChanged* event.
SearchResults.FreezeCollectionNotifications();
//Now we clear the previous search results, if any.
SearchResults.Clear();
//Now we search.
IEnumerable<SomeDataType> results = SomeDataRepository.Find(someSearchCriteriaObject);
//Now we add the search results to the collection.
foreach (SomeDataType r in results)
{
    SearchResults.Add(r);
}
//All done.  Now unfreeze the *CollectionChanged* event.  This will automatically raise the event
//unless of course, the collection has been configured differently than its default behavior.
SearchResults.UnfreezeCollecitonNotifications();
```

The call to *UnfreezeCollectionNotifications()* triggers a single *CollecitonChanged* event of type *Reset*.  Any well-behaved data-bound control will take it as a signal to reset its internal state and therefore its visible state to reflect the new state of the collection.  In the case of the *DataGrid* control in WPF, it means the rows are all eliminated and then re-created.  It sounds like a lot of effort, but in fact it is considerably faster.  With a regular *ObservableCollection* collection, a *CollectionChanged* event would have fired for each inclusion and for the call to *Clear()*.

There is even further gain in specialized UI controls, such as Telerik's grid control that provide additional functionality such as dropdowns in column captions that allow sorting and searching.  If the grid were sorted, each time a new item is added (and therefore a *CollectionChanged* event is raised) the control would re-sort or re-filter.  With a single event raised, re-sorting or re-filtering is done only once, no matter how many items change, are added or removed.

As personal experience, and the main driver for creating this class, I had a Telerik-related problem.  I was working on a project for my company in Silverlight and Telerik.  The bug report specified minutes and minutes of waiting for a list to refresh.  The problem arose whenever the filtering feature of the grid had been used as described earlier, making the fill loop incredibly slow for a mere 5000 records.  With this new class, the fill loop and update of the grid control went down to less than half a second.

## Advanced Usage

Well over 99% of the cases will require nothing more than what was described in the *How to Use* section, but just in case there is a particular implementation that requires it, automatic raising of the *CollectionChanged* event can be turned off.

There are two ways to turn off automatic event raising:

1. During construction:  Simply pass *false* to the constructor.

```c#
ObservableCollectionEx<SomeDataType> collection = new ObservableCollectionEx<SomeDataType>(false);
```

2. At any other time:  Simply set the property *AutoFireEventOnUnfreeze* to *false*.

```c#
collection.AutoFireEventOnUnfreeze = false;
```

Whenever automatic event firing is turned off, the *CollectionChangedWhileFrozen* property will retain a Boolean value that indicates if the *CollectionChanged* event was raised while the collection had the event frozen last.  The value will reset to *false* the next time event firing becomes frozen.

The fact that the value of *CollectionChangedWhileFrozen* automatically changes to *false* when automatic event firing is turned on is noteworthy.  This is done like this because an event has already been fired and a value of *true* in this property could cause confusion.  It is very simple to know if the collection changed while event firing was frozen in scenarios with a collection with automatic event firing on:  The automatic *CollectionChanged* event is fired.  The automatic event is only fired if it was fired while they were frozen.