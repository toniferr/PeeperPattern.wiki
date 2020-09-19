Se encargan de definir las formas en las que interactúan y reparten responsabilidades las distintas clases y objetos.

## Chain of Responsibility

Evita acoplar el emisor de una petición a su receptor dando a más de un objeto la posibilidad de responder a una petición. Para ello, se encadenan los receptores y pasa la petición a través de la cadena hasta que es procesada por algún objeto. 

El patrón Cadena de Responsabilidad debe usarse cuando:

* hay más de un objeto que puede manejar una petición, y el manejador no se conoce a priori, sino que debería determinarse automáticamente.
* se quiere enviar una petición a un objeto entre varios sin especificar explícitamente el receptor.
* el conjunto de objetos que pueden tratar una petición debería ser especificado dinámicamente.

Las ventajas de este patrón son:

* Reduce el acoplamiento. El patrón libera a un objeto de tener que saber qué otro objeto maneja una petición. Ni el receptor ni el emisor se conocen explícitamente entre ellos, y un objeto de la cadena tampoco tiene que conocer la estructura de esta. Por lo tanto, simplifica las interconexiones entre objetos. En vez de que los objetos mantengan referencias a todos los posibles receptores, sólo tienen una única referencia a su sucesor.
* Añade flexibilidad para asignar responsabilidades a objetos. Se pueden añadir o cambiar responsabilidades entre objetos para tratar una petición modificando la cadena de ejecución en tiempo de ejecución. Esto se puede combinar con la herencia para especializar los manejadores estáticamente.

Por otra parte presenta el inconveniente de no garantizar la recepción. Dado que las peticiones no tienen un receptor explícito, no hay garantías de que sean manejadas. La petición puede alcanzar el final de la cadena sin haber sido procesada.

![chain of responsability](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/chainofresponsability/chainofresponsability.png)

## Command

Permite solicitar una operación a un objeto sin conocer realmente el contenido de esta operación, ni el receptor real de la misma. Para ello se encapsula la petición como un objeto, con lo que además facilita la parametrización de los métodos.

![command](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/command/command.png)

## Interpreter

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/interpreter/interpreter.jpg)

## Iteractor

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/iterator/iterator.png)

## Mediator

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/mediator/mediator.png)

## Memento

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/memento/memento.png)

## Observer

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/observer/observer.png)

## State

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/state/state.png)

## Strategy

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/strategy/strategy.png)

## Template method

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/templatemethod/templatemethod.gif)

## Visitor

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/visitor/visitor.png)