# Container

This is a very simple, yet powerful little class for .Net development that allows the developer to extend any class with additional properties for the purposes of **Data Binding** in Windows Forms and WPF (Windows Presentation Foundation).

The trick is super simple:  The *Container* class provides the necessary logic to fake other object's properties as if they were its own.  The object does not provide extra properties itself other than the *DataObject* property, but this property is hidden by means of the *BrowsableAttribute* attribute, so it does not show up when an object of this class is bound to, for instance, a *DataGridView* control.

## How to Use

Usage is super simple:  Add a new class to your project that inherits from the *Container* class, add the wanted properties and voilá!, objects of this new class will have both the properties added to the class as well as the properties of the contained object.

The most popular use of this class is to add a *Selected* Boolean property in grid scenarios so a checkbox is added to each row of the grid.

```c#
public class Selectable<TEntity> : wj.DataBinding.Container<TEntity>
    where TEntity:  System.ComponentModel.INotifyPropertyChanged
{
    private bool m_selected;
    public bool Selected
    {
        get { return m_selected; }
        set { SaveAndNotify(ref m_selected, value); }
    }

    public Selectable(TEntity dataObject)
        : base(dataObject)
    { }
}
```

The above would be the ideal example of a Selectable class, one that allows containment of an arbitrary object (as long as it implements *INotifyPropertyChanged*) and gives it a *Selected* property that converts to a checkbox in, say, a *DataGridView* control (Windows Forms) o *DataGrid* control (WPF).

To view samples in Windows Forms and Windows Presentation Foundation (WPF), you may visit [the samples repository](https://github.com/webJose/wj.DataBinding-Samples).