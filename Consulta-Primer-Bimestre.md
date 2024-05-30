## Clases en Python
Al crear una nueva clase, se crea un nuevo tipo de objeto, permitiendo crear nuevas instancias de ese tipo. Cada instancia de clase puede tener atributos adjuntos para mantener su estado. Las instancias de clase también pueden tener métodos (definidos por su clase) para modificar su estado.

Comparado con otros lenguajes de programación, el mecanismo de clases de Python agrega clases con un mínimo de nuevas sintaxis y semánticas.
### Crear clase Python
Crear una clase en Python se puede hacer en tan sólo dos líneas de código haciendo uso de la palabra class. 
![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/f144e16d41f275f24e1b49f5c010256e6e0642b9/Imagenes/Clase1.png)
### Añadir atributos a la clase
Podemos añadir algún atributo de clase. En este caso tenemos atributos generales que pertenecen a la clase y no a la instancia.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/f144e16d41f275f24e1b49f5c010256e6e0642b9/Imagenes/Atributo1.png)
## Constructores en Python
### Añadir constructor a la clase
Se podría decir que toda clase tiene un constructor, que recibe unos parámetros de entrada cuando el objeto es creado. Creamos por lo tanto el constructor __init__. Nótese la diferencia entre atributo1 y argumento1 (pista, atributo de clase vs instancia).

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/f144e16d41f275f24e1b49f5c010256e6e0642b9/Imagenes/constructor1.png)
### Añadir métodos a la clase
A parte de atributos y el constructor, toda clase tiene un conjunto de funciones o métodos que realizan diferentes funcionalidades. Creamos la funcion1()

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/f144e16d41f275f24e1b49f5c010256e6e0642b9/Imagenes/Metodos1.png)
## Objetos en Python
### Crear objeto
A diferencia de la clase, un objeto define una clase particular, con unos atributos particulares para ese objeto. Es decir, el objeto es la instancia de la clase. Se puede crear usando () sobre la clase y pasando los argumentos de entrada separados por ,.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/f144e16d41f275f24e1b49f5c010256e6e0642b9/Imagenes/objeto1.png)

### Acceder a métodos y atributos

Una vez tenemos el objeto mi_clase, podemos acceder a todo su contenido, tanto métodos como atributos de clase o de instancia. Simplemente hay que usar el objeto . y el método o atributo.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/f144e16d41f275f24e1b49f5c010256e6e0642b9/Imagenes/Atributo1.png)

## Listas en Python

Las listas en Python son un tipo de dato que permite almacenar datos de cualquier tipo. Son mutables y dinámicas, lo cual es la principal diferencia con los sets y las tuplas.

### Crear listas Python

Las listas en Python son uno de los tipos o estructuras de datos más versátiles del lenguaje, ya que permiten almacenar un conjunto arbitrario de datos. Es decir, podemos guardar en ellas prácticamente lo que sea. Si vienes de otros lenguajes de programación, se podría decir que son similares a los arrays.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/116e2a5d95fac481a10ecd4671908ee70c992199/Imagenes/lista1.png)

También se puede crear usando list y pasando un objeto iterable.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/116e2a5d95fac481a10ecd4671908ee70c992199/Imagenes/lista2.png)

Una lista sea crea con [] separando sus elementos con comas ,. Una gran ventaja es que pueden almacenar tipos de datos distintos.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/116e2a5d95fac481a10ecd4671908ee70c992199/Imagenes/lista3.png)

Algunas propiedades de las listas:

* Son ordenadas, mantienen el orden en el que han sido definidas
* Pueden ser formadas por tipos arbitrarios
* Pueden ser indexadas con [i].
* Se pueden anidar, es decir, meter una dentro de la otra.
* Son mutables, ya que sus elementos pueden ser modificados.
* Son dinámicas, ya que se pueden añadir o eliminar elementos.

## Tupla

Las tuplas en Python son un tipo o estructura de datos que permite almacenar datos de una manera muy parecida a las listas, con la salvedad de que son inmutables

### Crear tupla Python

Las tuplas en Python o tuples son muy similares a las listas, pero con dos diferencias. Son inmutables, lo que significa que no pueden ser modificadas una vez declaradas, y en vez de inicializarse con corchetes se hace con (). Dependiendo de lo que queramos hacer, las tuplas pueden ser más rápidas.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/116e2a5d95fac481a10ecd4671908ee70c992199/Imagenes/tupla1.png)

También pueden declararse sin (), separando por , todos sus elementos.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/116e2a5d95fac481a10ecd4671908ee70c992199/Imagenes/tupla2.png)

### Operaciones con tuplas

Como hemos comentado, las tuplas son tipos inmutables, lo que significa que una vez asignado su valor, no puede ser modificado. Si se intenta, tendremos un TypeError.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/116e2a5d95fac481a10ecd4671908ee70c992199/Imagenes/Tupla3.png)

Al igual que las listas, las tuplas también pueden ser anidadas.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-Kevinme789/blob/116e2a5d95fac481a10ecd4671908ee70c992199/Imagenes/tupla4png)

## Bibliografia
yacklyon. (2019, 2 octubre). CURSO de PYTHON 2020 🐍 CLASES y OBJETOS i [Vídeo]. YouTube. https://www.youtube.com/watch?v=xOhz-8PZmw0

yacklyon. (2019, octubre 3). CURSO de PYTHON 2020 🐍 CLASES y OBJETOS II [Vídeo]. YouTube. https://www.youtube.com/watch?v=-zL3J0haQ2I

yacklyon. (2019c, octubre 17). CURSO de PYTHON 2020 🐍 CONSTRUCTORES [Vídeo]. YouTube. https://www.youtube.com/watch?v=ElObT5rOx2M

9. Clases. (s. f.). Python Documentation. https://docs.python.org/es/3/tutorial/classes.html

📗 Crear clase. (s. f.). El Libro de Python. https://ellibrodepython.com/crear-clase-python

📗 Listas en Python. (s. f.). El Libro de Python. https://ellibrodepython.com/listas-en-python

📙 Tuplas en Python. (s. f.). El Libro de Python. https://ellibrodepython.com/tuplas-python
