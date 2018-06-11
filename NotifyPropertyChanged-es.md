# NotifyPropertyChanged

Esta clase provee una implementación general de la interfaz *System.ComponentModel.INotifyPropertyChanged*, que es fundamental cuando se trabaja con vinculación a datos en proyectos Windows Forms y WPF.

## Forma de Uso

Simplemente debe heredarse de esta clase para ganar el evento *PropertyChanged* y la habilidad de desencadenar dicho evento.  La escritura de propiedades, sin embargo, debe ahora estar soportada por un campo privado, pero guardar datos y notificar del cambio es muy simple.

```c#
public class Entity : wj.DataBinding.NotifyPropertyChanged
{
    //Campo privado de soporte para la propiedad Id.
    private long m_id;

    //Propiedad Id que notifica cambios en su valor.
    public long Id
    {
        get { return m_id; }
        set { SaveAndNotify(ref m_id, value); } //Esto es todo lo que se necesita para guardar y notificar.
    }
}
```

Y eso sería todo en su forma más básica.

### Propiedades Calculadas

Las propiedades calculadas son simples y poderosas:  Son una propiedad de sólo lectura cuyo valor es usualmente el resultado de manipular los valores de otras propiedades.

La función *SaveAndNotify()* retorna un valor Booleano que indica si hubo cambio en el valor de la propiedad (y por lo tanto si el evento *PropertyChanged* fue desencadenado):  Si el valor de retorno es *true* entonces el valor de la propiedad cambió.  Esto es útil cuando la clase tiene propiedades calculadas.  Por ejemplo:

```c#
public class GeneralStatistics : wj.DataBinding.NotifyPropertyChanged
{
    private long m_onlineUsers;
    public long OnlineUsers
    {
        get { return m_onlineUsers; }
        set
        {
            //El nuevo valor se almacena y el evento PropertyChanged desencadena si hay cambio.
            bool changed = SaveAndNotify(ref m_onlineUsers, value);
            if (changed)
            {
                //Hubo cambio.  Notificamos del cambio en valor de la propiedad calculada.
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
            //El nuevo valor se almacena y el evento PropertyChanged desencadena si hay cambio.
            bool changed = SaveAndNotify(ref m_totalUsers, value);
            if (changed)
            {
                //Hubo cambio.  Notificamos del cambio en valor de la propiedad calculada.
                RaisePropertyChanged(nameof(FractionOnlineUsers));
            }
        }
    }

    //Propiedad calculada.  Depende del valor de otras dos propiedades.
    public double FractionOnlineUsers => (double)OnlineUsers / (double)TotalUsers;
}
```

En el ejemplo anterior, existen dos propiedades "normales" y una propiedad calculada cuyo valor depende del valor de las otras dos.  Cuando el valor de cualquiera de estas propiedades cambia, se entiende que el valor de la propiedad calculada también debe cambiar, y por lo tanto también desencadenamos el evento *PropertyChanged* para la propiedad calculada.

## Uso Avanzado

### Valores de Propiedad Invalidables

Es común tener la necesidad de una propiedad con un valor calculado automáticamente pero permitiendo que el usuario/desarrollador asigne un valor diferente.  Normalmente se usa el valor especial *null* (*Nothing* en Visual Basic.Net) en la variable de soporte para señalizar que no hay invalidación.  Cuando la variable de soporte tiene el valor *null*, la propiedad calcula un valor, a veces basándose en los valores de otras propiedades.  Un ejemplo de este caso podría ser:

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

En el ejemplo anterior, la propiedad invalidable **Name** tiene código que asegura que la propiedad retorna un texto no-nulo y no-vacío siempre.  De hecho, para tipos de datos anulables como *System.String* esta técnica es necesaria porque no es posible restringir el tipo de datos a valores no-nulos (como en bases de datos donde la columna de una tabla puede configurarse para rechazar valores nulos).

¿Pero qué pasa con las propiedades de tipos de datos no anulables como *System.DateTime*?  La opción inmediata es *System.Nullable<System.DateTime>*, lo que trae a la conversación el uso avanzado que la clase **wj.DataBinding.NotifyPropertyChanged* provee:  Una sobrecarga de la función *SaveAndNotify* que permite que la variable de soporte de la propiedad sea anulable mientras que recibe un valor no anulable.

Para ilustrar esto con código, asumamos que tenemos una clase **Sale** que modela una operación de venta en una aplicación de punto de venta (POS, en inglés).  Asumamos también que una regla de negocio dicta que cuando la venta excede un valor umbral en el total, se aplica un descuento automáticamente.  Sin embargo, para los casos especiales no previstos, la aplicación de POS debe permitir invalidación de supervisor y por lo tanto permitir a un supervisor habilitar el descuento por volumen para cualquier operación de venta.

```c#
//Se asume que existe una clase Entity que a su vez hereda de wj.DataBinding.NotifyPropertyChanged.
//NOTA:  Las llamadas a RaisePropertyChanged() para las propiedades calculadas fueron omitidas en este ejemplo por brevedad.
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

    //Propiedad calculada.  Suma los totales de todos los objetos SaleItem.
    public decimal GrossTotal => SaleItems.Sum(si => si.Total);

    private decimal m_byVolumeDiscountThreshold;
    public decimal ByVolumeDiscountThreshold
    {
        get { return m_byVolumeDiscountThreshold; }
        set { SaveAndNotify(ref m_byVolumeDiscountThreshold, value); }
    }

    //Propiedad invalidable de control del descuento por volumen.
    //Nótese cómo la variable de soporte es anulable pero el valor de la propiedad no lo es.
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

La sobrecarga de *SaveAndNotify* en uso permite que el desarrollador escriba la propiedad invalidable de un tipo de dato no anulable con la misma sintaxis que una propiedad normal o una propiedad anulable de un tipo de datos anulable.