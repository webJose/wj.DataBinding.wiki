# Container

Esta simple pero poderosa clase para desarrollo en .Net permite al desarrollador extender cualquier clase con propiedades adicionales para los propósitos de **Vinculación a datos** en Windows Forms y WPF (Windows Presentation Foundation).

El truco es muy simple:  La clase *Container* provee la lógica necesaria para falsificar las propiedades de otro objeto como si fueran suyas.  El objeto no provee propiedades adicionales excepto por la propiedad *DataObject*, pero esta propiedad está escondida mediante el uso del atributo *BrowsableAttribute*, así que no se muestra cuando un objeto de esta clase es vinculado a, por ejemplo, un control *DataGridView*.

## Forma de Uso

Su uso es muy simple:  Agregue una nueva clase a su proyecto que herede de la clase *Container*, agregue las propiedades deseadas y ¡voilá!, los objetos de esta nueva clase tendrán tanto las propiedades agregadas a la clase como las propiedades del objeto contenido.

El uso más popular de esta clase es agregar una propiedad Booleana *Selected* (Selección) en escenarios de grilla de forma que una casilla de verificación aparezca para cada fila de la grilla.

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

El ejemplo anterior sería el ejemplo ideal de una clase Seleccionable, una que permite contener un objeto arbitrario (siempre que implemente *INotifyPropertyChanged*) y provee una propiedad *Selected* que se traduce a una casilla de verificación en, por ejemplo, un control *DataGridView* (Windows Forms) o *DataGrid* (WPF).

Para ver ejemplos en Windows Forms y Windows Presentation Foundation (WPF), puede visitar [el repositorio de ejemplos](https://github.com/webJose/wj.DataBinding-Samples).