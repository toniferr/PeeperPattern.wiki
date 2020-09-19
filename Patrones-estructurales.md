Tratan la composición de las clases y objetos. Separan la interfaz de la implementación con el objetivo de crear estructuras más complejas. Nos garantizan que cuando una de las partes cambia, no es necesario cambiar toda la estructura de la aplicación.

## Adapter

Este patrón permite que trabajen juntas clases con interfaces incompatibles.
Para ello, un objeto adaptador reenvía al otro objeto los datos que recibe (a través de los métodos que implementa, definidos en una clase abstracta o interface) tras manipularlos en caso necesario.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/structural/adapter/adapter.png)

## Bridge

Según el libro de GoF este patrón de diseño permite desacoplar una abstracción de su implementación, de manera que ambas puedan variar de forma independiente.

Supongamos que tenemos una clase abstracta en la que se define un método que deberá implementar cada clase que herede de ella: ¿cómo haríamos si una clase hija necesitase implementarlo de forma que realizase acciones diferentes dependiendo de determinadas circunstancias?.

En dichos casos nos resultaría útil el patrón Bridge (puente) ya que 'desacopla una abstracción' (un método abstracto) al permitir indicar (durante la ejecución del programa) a una clase qué 'implementación' del mismo debe utilizar (qué acciones ha de realizar).

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/structural/bridge/bridge.jpg)

## Composite

Este útil patrón permite crear y manejar estructuras de objetos en forma de árbol, en las que un objeto puede contener a otro(s).

En este punto cabe aclarar que las estructuras de este tipo se componen de nodos (un objeto que a su vez contiene otros objetos) y Hojas (objetos que no contienen otros), y que ambos comparten una misma Interface que define métodos que deben implementar.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/structural/composite/composite.png)

## Decorator

Sencillo e interesante patrón que permite añadir funcionalidades a un objeto en aquellos casos en los que no sea necesario o recomendable hacerlo mediante herencia.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/structural/decorator/decorator.png)

## Facade

Este patrón nos permite acceder a un subsistema de forma más sencilla.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/structural/facade/facade.png)

## Flyweight

Este patrón resulta tremendamente útil para evitar crear un gran número de objetos similares, mejorando con ello el rendimiento de la aplicación.

No se trata de crear muchos objetos de forma dinámica, sino de crear sólo un objeto intermedio para cada entidad concreta.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/structural/flyweight/flyweight..jpg)

## Proxy

Este patrón se basa en proporcionar un objeto que haga de intermediario (proxy) de otro, para controlar el acceso a él.

Existen diferentes tipos de proxy:
* Proxy remoto: proporciona un representante local de un objeto situado en otro espacios de direcciones (en otro dispositivo conectado en red).
* Proxy virtual: usados para crear objetos costosos sólo cuando se soliciten.
* Proxy de protección: permiten controlar el acceso a un objeto cuando es accesible o no, dependiendo de determinados permisos.
* Referencia inteligente: un sustito de un puntero, que realiza operaciones adicionales en el momento de accederse al objeto.

![](https://raw.githubusercontent.com/toniferr/PeeperPattern/master/src/main/resources/img/structural/proxy/proxy.png)
