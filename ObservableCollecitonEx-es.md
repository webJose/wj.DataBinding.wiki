# ObservableCollectionEx

Esta clase hereda de la clase *ObservableCollection* provista por .Net y provee un mecanismo para congelar (y descongelar) el evento *CollectionChanged*.  El propósito principal es minimizar el impacto que producen los cambios en colecciones vinculadas a controles de vinculación a datos y por lo tanto el hilo de ejecución de la interfaz gráfica (UI).

## Forma de Uso

Esta clase puede utilizarse en vez de la clase regular *ObservableCollection* sin cambio alguno en el código (aparte del cambio de tipo) debido a que hereda de esta clase.

Ahora bien, para aprovechar la nueva funcionalidad, es necesario agregar un par de líneas extra:  Antes de hacer cambios grandes a los elementos de la colección (o a los contenidos de la colección), el evento *CollectionChanged* se congela; luego se hacen los cambios grandes; finalmente se descongela el evento *CollectionChanged*.

**IMPORTANTE**:  Para descongelar el evento, el código debe llamar al método **FreezeCollectionNotifications** tantas veces como fue llamado el método **FreezeCollectionNotifications**.  De lo contrario el evento no se descongelará.  Por ejemplo, si el método de congelación se ejecuta dentro de un bucle, el método de descongelación debe llamarse dentro de un bucle que itere la misma cantidad de veces.

```c#
//Imaginemos que existe una propiedad llamada **SearchResults** de tipo *ObservableCollectionEx*
//que contiene los resultados de búsqueda de algún tipo.

//Primero debemos congelar el evento *CollectionChanged*.
SearchResults.FreezeCollectionNotifications();
//Ahora borramos cualquier resultado de búsqueda anterior, si existe.
SearchResults.Clear();
//Ahora buscamos.
IEnumerable<SomeDataType> results = SomeDataRepository.Find(someSearchCriteriaObject);
//Ahora agregamos los resultados de la búsqueda a la colección.
foreach (SomeDataType r in results)
{
    SearchResults.Add(r);
}
//Todo listo.  Ahora descongelamos el evento *CollectionChanged*.  Esto automáticamente desencadena el evento,
//a menos claro que la colección haya sido configurada de forma diferente a su comportamiento por defecto.
SearchResults.UnfreezeCollecitonNotifications();
```

La llamada a *UnfreezeCollectionNotifications()* desencadena un único evento *CollectionChanged* de tipo *Reset*.  Cualquier control capacitado para vinculación a datos que se comporte como se espera tomará esto como una señal de rehacer su estado interno y por lo tanto su estado visible para reflejar el nuevo estado de la colección.  En caso del control *DataGrid* de WPF, esto significa eliminar todas las filas y luego recrearlas.  Esto pareciera mucho esfuerzo pero en realidad es considerablemente más rápido.  Con una colección *ObservableCollection* regular, se hubiera desencadenado el evento *CollecitonChanged* una vez por cada inclusión y una vez más por la llamada a *Clear()*.

Hay aún más ganancia en controles de interfaz gráfica especializados, tales como la grilla de Telerik que provee funcionalidad adicional en la forma de controles desplegables en los títulos de columna que permiten ordenamiento y filtro.  Si la grilla estuviere ordenada, cada vez qwue un nuevo elemento es agregado (y por lo tanto el evento *CollecitonChanged* es desencadenado), el control re-ordenaría o aplicaría el filtro nuevamente.  Con un único evento desencadenado, el ordenamiento o filtro se aplica una sola vez, sin importar cuántos elementos cambien, sean agregados o removidos.

Como experiencia personal, y la principal motivación para crear esta clase, tuve un problema con Telerik.  Trabajaba en un proyecto para rmi compañía con Silverlight y Telerik.  El reporte del defecto especificaba que la actualización de una lista tardaba minutos y minutos.  El problema aparecía cuando la funcionalidad de filtro de la grilla había sido usada, haciendo que el bucle de llenado fuese increíblemente lento para unos meros 5000 registros.  Con esta nueva clase el tiempo del bucle de llenado y actualización de la grilla bajó a menos de medio segundo.

## Uso Avanzado

Más del 99% de los casos no necesitarán más de lo que se ha explicado en la sección *Forma de Uso*, pero en caso de que exista una implementación particular que lo requiera, el desencadenamiento automático del evento *CollectionChanged* puede apagarse.

Existen dos formas de apagar el desencadenamiento automático:

1. Durante la construcción:  Simplmente debe pasarse *false* al constructor.

```c#
ObservableCollectionEx<SomeDataType> collection = new ObservableCollectionEx<SomeDataType>(false);
```

2. En cualquier otro momento:  Simplemnete debe asignarse *false* a la propiedad *AutoFireEventOnUnfreeze*.

```c#
collection.AutoFireEventOnUnfreeze = false;
```

Siempre que el desencadenamiento automático esté apagado, la propiedad *CollectionChangedWhileFrozen* retendrá un valor Booleano que indica si el evento *CollectionChanged* fue desencadenado mientras la colección tuvo dicho evento congelado por última vez.  El valor cambiará a *false* la próxima vez que el desencadenamiento automático se congele.

Es importante notar el hecho de que el valor de *CollectionChangedWhileFrozen* automáticamente cambia a *false* cuando el desencadenamiento automático está encendido.  Esto es así porque un evento ya fue desencadenado y un valor de *true* en esta propiedad podría causar confusión.  Es muy fácil saber si la colección cambió mientras el desencadenamiento estuvo congelado en escenarios con una colección con desencadenamiento automático:  El evento *CollectionChanged* fue desencadenado.  El evento automático solamente se dispara si fue disparado mientras estuvo congelado.