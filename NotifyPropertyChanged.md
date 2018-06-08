# NotifyPropertyChanged

This class provides a general implementation of the *System.ComponentModel.INotifyPropertyChanged* interface, which is fundamental whenever work is done with data binding in Windows Forms and WPF (Windows Presentation Foundation) projects.

## How to Use

A class simply must inherit from this base class in order to gain the *PropertyChanged* event and the ability to raise it.  Writing (setting) properties, however, now require a backing private field, but saving data and notifying of the data change is very simple.

```c#
public class Entity : wj.DataBinding.NotifyPropertyChanged
{
    //Backing private field for the Id property.
    private long m_id;

    //Id property that notifies changes on its value.
    public long Id
    {
        get { return m_id; }
        set { SaveAndNotify(ref m_id, value); } //This is all that is needed to save and notify.
    }
}
```

And this is all that is needed in its most basic form.  The *SaveAndNotify()* function returns a Boolean value that indicates if there was a change in the property value (and therefore if the *PropertyChanged* event was raised):  If the return value is *true* then the property value changed.  This is useful whenever the class has calculated properties.  For example:

```c#
public class GeneralStatistics : wj.DataBinding.NotifyPropertyChanged
{
    private long m_onlineUsers;
    public long OnlineUsers
    {
        get { return m_onlineUsers; }
        set
        {
            //The new value is stored and the PropertyChanged event is fired if there is change.
            bool changed = SaveAndNotify(ref m_onlineUsers, value);
            if (changed)
            {
                //There was change.  We notify of the change in value of the calculated property.
                RaisePropertyChanged(nameof(FractionOnlineUsers));
            }
        }
    }

    private long m_totalUsers;
    public long TotalUsers
    {
        get { return m_totalUsers; }
        set
        {
            //The new value is stored and the PropertyChanged event is fired if there is change.
            bool changed = SaveAndNotify(ref m_totalUsers, value);
            if (changed)
            {
                //There was change.  We notify of the change in value of the calculated property.
                RaisePropertyChanged(nameof(FractionOnlineUsers));
            }
        }
    }

    //Calculated property.  Its value depends on the value of the other two properties.
    public double FractionOnlineUsers
    {
        get { return (double)OnlineUsers / (double)TotalUsers; }
    }
}
```

In the previous example, there are two "normal" properties and one calculated property whose value depends on the value of the other two.  Whenever the value of any of the normal properties change, it is understood that the value of the calculated property must also change, and therefore the *PropertyChanged* event for this property is also raised.