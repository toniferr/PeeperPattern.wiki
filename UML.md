Lenguaje de modelado de sistemas de software.
Para visualizar, especificar, construir y documentar un sistema.

### Diagrama de clases

Nombre Clase <br />
(Animal)


Atributos <br />
(+ nombre: String) <br />
(+ patas: int)

Métodos

(+esVegetariano(): Boolean) <br />
(+esCarnivoro(): Boolean)


### NOTA
\+ Public <br />
\- Private <br />
\# Protected <br />


### Herencia 
(Perro extend Animal) - Perro _Flecha continua con triangulo_ Animal 

### Asociación
Empleado _Flecha continua con triangulo sin cerrar_ Equipo
* Una entidad se contruye a partir de otras
* La clase Empleado depende de la clase equipo (Equipo está en el atributo de la clase Empleado)
* La clase Empleado está asociada a la clase Equipo
* La clase Empleado conoce la existencia de la clase Equipo pero la clase Equipo desconoce la clase Empleado

### Dependencia
Impresora _Flecha discontinua con triangulo sin cerrar_ Archivo
* Es una forma de relación de clases, en la que una clase depende de otra
* La clase Impresora usa a la clase Archivo (Archivo está en el método de la clase Impresora)
* Impresora está asociada a Archivo
* La clase Impresora conoce la clase Archivo, pero Archivo desconoce que Impresora exista

### Agregación
Empresa _Rombo vacío con línea contínua_ Cliente
* Tipo de relación dinámica, en donde el tiempo de vida del objecto incluçido es independiente del que lo incluye. Si se elimina la clase Empresa el cliente sigue existiendo

### Composición
Empresa _Rombo lleno con línea contínua_ Empleado
* Tipo de relación estática, el tipo de vida del objecto incluído está condicionado por el tiempo de vida del objecto que lo incluye. Si se elimina la clase Empresa se ha de borrar el Empleado.