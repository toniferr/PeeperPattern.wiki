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

Según el libro de GoF, podemos utilizarlo cuando necesitemos recorrer secuencialmente los objetos de un elemento agregado sin exponer su representación interna.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/iterator/iterator.png)

## Mediator

Una de las ventajas que ofrece la programación orientada a objetos (POO) es la posibilidad de reutilizar el código fuente, pero a medida que creamos objetos que se interrelacionan entre sí es menos probable que un objeto pueda funcionar sin la ayuda de otros.

Para evitar esto podemos utilizar el patrón Mediator, en el que se define una clase que hará de mediadora encapsulando la comunicación entre los objetos, evitándose con ello la necesidad de que lo hagan directamente entre sí.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/mediator/mediator.png)

## Memento

Este patrón de diseño es útil cuando manejamos un objeto que necesitaremos restaurar a estados anteriores (como por ejemplo cuando utilizamos la función de deshacer en un procesador de textos).

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/memento/memento.png)

## Observer

El patrón Observer puede ser utilizado cuando hay objetos que dependen de otro, necesitando ser notificados en caso de que se produzca algún cambio en él.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/observer/observer.png)

## State

Este patrón resulta útil cuando necesitamos que un objeto se comporte de forma diferente dependiendo del estado interno en el que se encuentre en cada momento.

Según el siguiente diagrama en UML podemos apreciar que el objeto cuyo estado es susceptible de cambiar (Contexto) contendrá una referencia a otro objeto que define los distintos tipos de estado en que se puede encontrar.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/state/state.png)

## Strategy

Podemos hacer uso de este patrón para crear un objeto que pueda comportarse de formas diferentes (lo cual se definirá en el momento de su instanciación o creación).

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/strategy/strategy.png)

## Template method

Este sencillo patrón resulta útil en casos en los que podamos implementar en una clase abstracta el código común que será usado por las clases que heredan de ella, permitiéndoles que implementen el comportamiento que varía mediante la reescritura (total o parcial) de determinados métodos.

La diferencia con la forma común herencia y sobreescritura de los métodos abstractos estriba en que la clase abstracta contiene un método denominado 'plantilla' que hace llamadas a los que han de ser implementados por las clases que hereden de ella.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/templatemethod/templatemethod.gif)

## Visitor

Según el libro de GoF este patrón permite añadir funcionalidades a una clase sin tener que modificarla, siendo usado para manejar algoritmos, relaciones y responsabilidades entre objetos.

Así pues, nos resultará útil cuando necesitemos realizar operaciones distintas y no relacionadas sobre una estructura de objetos, aunque si lo utilizamos y luego tenemos que modificar alguna de las clases implicadas, hemos de tener en cuenta que se produce cierto nivel de acoplamiento entre ellas.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/behavioral/visitor/visitor.png)