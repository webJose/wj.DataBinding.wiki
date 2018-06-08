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

Y eso sería todo en su forma más básica.  La función *SaveAndNotify()* retorna un valor Booleano que indica si hubo cambio en el valor de la propiedad (y por lo tanto si el evento *PropertyChanged* fue desencadenado):  If el valor de retorno es *true* entonces el valor de la propiedad cambió.  Esto es útil cuando la clase tiene propiedades calculadas.  Por ejemplo:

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
    public double FractionOnlineUsers
    {
        get { return (double)OnlineUsers / (double)TotalUsers; }
    }
}
```

En el ejemplo anterior, existen dos propiedades "normales" y una propiedad calculada cuyo valor depende del valor de las otras dos.  Cuando el valor de cualquiera de estas propiedades cambia, se entiende que el valor de la propiedad calculada también debe cambiar, y por lo tanto también desencadenamos el evento *PropertyChanged* para la propiedad calculada.