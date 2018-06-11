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

And this is all that is needed in its most basic form.

### Calculated Properties

Calculated properties are simple and powerful:  A read-only property whose value is usually the result of manipulating the values of other properties.

The *SaveAndNotify()* function returns a *Boolean* value that indicates if there was a change in the property value (and therefore if the *PropertyChanged* event was raised):  If the return value is *true* then the property value changed.  This is useful whenever the class has calculated properties.  For example:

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
    public double FractionOnlineUsers => (double)OnlineUsers / (double)TotalUsers;
}
```

In the previous example, there are two "normal" properties and one calculated property whose value depends on the value of the other two.  Whenever the value of any of the normal properties change, it is understood that the value of the calculated property must also change, and therefore the *PropertyChanged* event for this property is also raised.

## Advanced Features

### Overridable Property Values

It is common to have the need of a property with an automatically calculated value, but also allowing the user/developer to set a different value.  Normally the special value *null* (*Nothing* in Visual Basic.Net) is used in the backing field to signal that there is no override.  When the backing field has a *null* value, the property getter would calculate a value, sometimes based on the values of other properties.  An example of such a case would be:

```c#
public class AutomaticName : wj.DataBinding.NotifyPropertyChanged
{
    #region Properties

    private long m_id;
    public long Id
    {
        get { return m_id; }
        set { SaveAndNotify(ref m_id, value); }
    }

    private string m_name;
    public string Name
    {
        get { return m_name ?? $"Entity ID {Id}"; }
        set { SaveAndNotify(ref m_name, value); }
    }
}
```

In the above example, the overridable property **Name** has code in its getter to ensure that a non-null, non-empty string is always returned.  Actually, for nullable types like *System.String* this is the must-do thing because it is impossible to restrict the data type itself to a non-null value (like in databases where a table column can be set to reject null values).

But what happens with properties of non-nullable types, such as *System.DateTime*?  The immediate choice is *System.Nullable<System.DateTime>*, which brings the conversation to the advanced feature that the **wj.DataBinding.NotifyPropertyChanged* class provides:  An overload of the *SaveAndNotify* function that allows the backing field to be nullable while receiving a non-nullable value.

To depict this with code, let us assume we have a **Sale** class that models a single sale operation in a Point Of Sale (POS) application.  Let us also assume that a business rule dictates that whenever the sale exceeds a threshold total amount, an automatic discount is applied.  However, for special unforeseen cases, the POS application must allow supervisor override and therefore allow a supervisor to enable the by-volume discount on any sale.

```c#
//Assuming that there is an Entity class that in turn inherits from wj.DataBinding.NotifyPropertyChanged.
//NOTE:  Calls to RaisePropertyChanged() for calculated properties omitted in this example for brevity.
public class Sale : Entity
{
    #region Properties

    private double m_byVolumeDiscount;
    public double ByVolumeDiscount
    {
        get { return m_byVolumeDiscount; }
        set { SaveAndNotify(ref m_byVolumeDiscount, value); }
    }

    public List<SaleItem> SaleItems { get; private set; } = new List<SaleItem>();

    //Calculated property.  Sums up the totals of all SaleItem objects.
    public decimal GrossTotal => SaleItems.Sum(si => si.Total);

    private decimal m_byVolumeDiscountThreshold;
    public decimal ByVolumeDiscountThreshold
    {
        get { return m_byVolumeDiscountThreshold; }
        set { SaveAndNotify(ref m_byVolumeDiscountThreshold, value); }
    }

    //Control overridable property of the by-volume discount.
    //Notice how the backing field is nullable, but the property value is not.
    private bool? m_applyByVolumeDiscount;
    public bool ApplyByVolumeDiscount
    {
        get { return m_applyByVolumeDiscount.HasValue ? m_applyByVolumeDiscount.Value : CalculatedApplyByVolumeDiscount; }
        set { SaveAndNotify(ref m_applyByVolumeDiscount, value); }
    }

    private bool CalculatedApplyByVolumeDiscount => GrossTotal >= ByVolumeDiscountThreshold;

    public decimal Total => GrossTotal * (1 - (ApplyByVolumeDiscount ? ByVolumeDiscount : 0));
}
```

The *SaveAndNotify* overload in use allows the developer to write the overridable property of non-nullable data types with the same syntax as the normal properties or overridable properties of nullable data types.