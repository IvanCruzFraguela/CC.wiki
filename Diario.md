*12/02/2015:*

**Clases de librería. ¿Cómo vamos a hacer con todas esas clases que ya están en el sistema al incluir sus namespaces?**

El problema surge con MessageBox.Show. Se plantea: 
``//new StaticCall("MessageBox","Show","Hola");
El tema es que eso se debería convertir en algún tipo de clase y llamada a método pero... ¿Cómo hacerlo? Habría que tener creadas todas las clases, clases estáticas, métodos, propiedades etc de todo. Y deberías ir por ahí dado que será el final del camino. Otro camino, quedarte con las cadenas y generar eso será un atraso al final.


*28/01/2015:*

**Problema de los Tipos de Datos a considerar. Solución**

Ya está en vías de solución. Hay un interfaz que provee un "Nombre" al tipo de dato. De momento parece que es lo único que hace falta. Se creó una Clase para alojar clases que contengan los tipos de datos básicos. También Espacios de Nombres de Librería. Uno de los problemas que vamos a tener es el de las librerías de .net que se usen. Tengo el problema de DateTime. No es un dato básico pero casi. No es una clase, es una estructura. A ver cómo creo ese tipo de cosas.

*26/01/2015:*

**Problema de los Tipos de Datos a considerar**

Tipos de datos, y el problema surge con cómo almacenar el tipo a devolver en un Método de una Clase, pueden ser, entre otros: Tipos de Datos básicos, Clases generadas por el programa, Clases o Estructuras de .net o librerías de terceros.

¿Qué hacer con esto? La solución sencilla es almacenarlo como cadenas de texto y generar lo que se encuentre allí pero lo ideal sería tener todo "Controlado" y por tanto predefinido.

De momento con cadenas pero sería algo fantástico unir de otra forma este tema y minimizar las "cadenas" en el código fuente.

<code>Nota:</code>

<code>No consigo apuntar todo. Ya se han creado descendientes de fichero, namespace, clase, etc.

*26/01/2015:*

**Contenidos en Clase**

Hay una serie de cosas que se pueden contener en una clase:

Constructors,Destructors,Constants,Fields,Methods,Properties,Indexers,Operators,Events,Delegates,Classes,Interfaces,Structs.

Evidentemente va a pasar mucho tiempo antes de necesitar todas pero ya habría que tener en cuenta que las podrá haber. Especialmente relevante me parece el que una clase pueda estar contenida dentro de otra.

Tocará hacer un interfaz.

*22/01/2015:*

**Problema de Clase, FicheroCS y NameSpace.**

Una clase se escribirá en un FicheroCS y pertenece a un NameSpace. El namespace hay que abrirlo antes de escribir la clase pero no necesariamente se cierra después lo mismo pasa con el FicheroCS. El NameSpace se puede escribir en varios ficheros y un fichero puede tener varios NameSpace. Lo que quiero escribir realmente son clases.

Una posible solución chapucera puede ser abrir y cerrar el namespace cada vez que se crea una clase.
Se me ocurre otra mejor. La clase no se escribe en el fichero hasta que se “genera” por lo tanto un namespace pordrá saber por fichero qué clases tiene dentro. Con eso lo que se crearían serían “namespaces a escribir” que habría que ir almacenando y escribir al final en cada fichero que toque.

Se me ocurre también el problema de las clases "partial" que estarán en dos, o más ficheros.

*22/01/15:*

**Problema de los TList o contenedores que escriban en el contenido quien los contiene.**

Habrá muchos objetos que contendrán otros objetos. Se podría solucionar fácilmente con un TList, pero para la mayoría estaría bien que el objeto contenido supiese quien lo contiene. En patrones sería un composite pero realmente la clase contenida no tiene porqué contener a otras del mismo tipo.
También habrá que tener en cuenta que habrá clases contenidas en dos tipos de contenedores. Ejemplo: Clase, contenida en FicheroCS y en NameSpace.

Con generación de código, cuando funcione , será más fácil este tipo de cosas. Aún no sé cómo pero será más fácil resolverlas.
