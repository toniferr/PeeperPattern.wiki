Utilizados en lugar de la instanciación directa (Objecto objecto = new Objecto()) a través de constructor (afecta al proceso de creación de objectos). Ofrecen flexibilidad a la hora de crear objetos y como se inicializan.

## Factory Method

Consiste en utilizar una clase constructora (al estilo del Abstract Factory) abstracta con unos cuantos métodos definidos y otro(s) abstracto(s): el dedicado a la construcción de objetos de un subtipo de un tipo determinado. Es una simplificación del Abstract Factory, en la que la clase abstracta tiene métodos concretos que usan algunos de los abstractos; según usemos una u otra hija de esta clase abstracta, tendremos uno u otro comportamiento.

Las clases principales en este patrón son el creador y el producto. El creador necesita crear instancias de productos, pero los tipos concretos de cada producto no deben estar reflejadas en el propio creador sino que las posibles subclases del creador deben poder especificar los tipos concretos, subclases, de los productos para utilizar.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/creational/factorymethod/factorymethod.png)

## Abstract Factory
![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/creational/abstractfactory/abstractfactory.png)

## Builder
![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/creational/builder/builder.png)


## Prototype
## Singleton