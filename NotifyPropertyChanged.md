# NotifyPropertyChanged

This class is an utility class.  It provides implementation of the *System.ComponentModel.INotifyPropertyChanged* interface, which is fundamental when working with Data Binding under Windows Forms and WPF.

## How to Use

Simply inherit from this class to gain the PropertyChanged event and the ability to raise such event.  The writing of the properties, however, must now be backed up by a private field, but saving data and notifying of the change is very simple.

`
public class Entity : wj.DataBinding.NotifyPropertyChanged
{
    private long m_id;
    public long Id
    {
        get { return m_id; }
        set { SaveAndNotify(ref m_id, value); }
    }
}
`

And that's it in its most basic form.  The *SaveAndNotify()* function returns a Boolean value that indicates whether or not the property value changed (and therefore if the *PropertyChanged* event was fired):  If the return value is *true* then the property value changed.  This is useful whenever the class has calculated properties.  For example:

`
public class GeneralStatistics : Entity //From the previous example
{
    private long m_onlineUsers;
    public long OnlineUsers
    {
        get { return m_onlineUsers; }
        set
        {
            bool changed = SaveAndNotify(ref m_onlineUsers, value);
            if (changed)
            {
                //Notify change of the calculated property.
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
            bool changed = SaveAndNotify(ref m_totalUsers, value);
            if (changed)
            {
                //Notify change of the calculated property.
                RaisePropertyChanged(nameof(FractionOnlineUsers));
            }
        }
    }

    public double FractionOnlineUsers
    {
        get { return (double)OnlineUsers / (double)TotalUsers; }
    }
}
`

In the example above, we have two "normal" properties and one calculated property that depend on the value of the other two.  Whenever the value of one of the former property changes, it is understood that the value of the latter property must also change, and therefore we also raise the *PropertyChanged* event for the calculated property.