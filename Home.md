## Descripción
Un sistema gestor de base de datos que permite realizar las funciones básicas: insertar, crear, modificar y eliminar.

## Estructuras de datos
Las estructuras usadas en los diferentes programas son: Tupla_catalogo y Tupla_dato para manejar los datos del diccionario de datos y los datos en sí, respectivamente. Además, se usa una estructura nodo_lista_columnas_tabla para los nodos en los programas que necesiten listas enlazadas. También, se utiliza una estructura llamada coordenadas_col_a_modificar en el método modify, la cual sirve para almaccenar un número de tabla y uno de columna. 
Tupla_catalogo posee varios atributos, los cuales son: identificador_unico, numero_columna y dato. Identificador_único se refiere al número exclusivo de esa tabla; todos los bloques relacionados con esa tabla comparten este número. Número_columna se refiere al número de posición que tiene ese específico bloque. Las columnas se almacenan como bloques separados, por esto, cada columna tiene un número de acuerdo a la posición en que fue guardada (1-2-...). Dato contiene el valor específico de ese bloque. En el caso de tupla_catalogo, este es el nombre de la columna o el nombre de la tabla, dependiendo del bloque que sea.
Tupla_dato posee los siguientes atributos: Tabla_perteneciente, numero_columna, donde_empieza, numero_bloque, siguiente_bloque y dato. Tabla_perteneciente se refiere al número específico de tabla al cual pertenece este bloque de dato; es decir, coincide con el identificador_unico de la tabla en la tupla_catalogo. Numero_columna indica la posición en la que se encuentra ese bloque según las columnas; coincide con el numero_columna de la tabla en la tupla_catalogo. Donde_empieza indica la posición en la que comienza este elemento, o tupla. Un elemento se guarda en varios bloques, dependiendo de la cantidad de atributos que tenga la tabla; donde_empieza indica el inicio de este elemento según su posición en el archivo users.dat. Numero_bloque indica la posición del bloque separado según el archivo users.dat. Siguiente_bloque indica la posición del siguiente bloque válido; es decir, muestra el siguiente bloque en archivo que pueda tomarse en cuenta, o sea que no haya sido borrado. Dato almacena la información de este bloque, sea un número o una cadena de caracteres, como un nombre.
Nodo_lista_columnas_tabla es una estructura que funciona como un nodo de una lista simplemente enlazada. Tiene los atributos dato, y sig. Dato almacena el valor importante que luego será recuperado por algún método que necesite de la lista. Sig indica la posición del siguiente nodo.
Coordenadas_col_a_modificar tiene los atributos tabla y col; estos almacenan el identificador de la tabla y el de la columna. Se usa únicamente en el programa modify.

## Funciones de gestión
Las funciones de gestión se describen de la siguiente forma:
<br/>
a)	Create: El programa create se encarga de construir una tabla con los argumentos solicitados, en el diccionario de datos, o sea, en catalog.dat. Esto permite, luego, ingresar elementos que cumplan con las especificaciones de esta tabla. Se debe indicar el nombre de la nueva tabla, así como los tipos de atributos con sus nombres de atributos. Un ejemplo simple de instrucción es (./create Tabla_Personas text-nombre int-id); esto se explicará a fondo más adelante.<br/>
b)	Insert: El programa insert se encarga de agregar elementos a una tabla específica. Luego de que la tabla haya sido creada, se pueden ingresar elementos que pertenezcan a esta, los cuales se almacenan en el archivo users.dat. Se pueden especificar todos o solo ciertos argumentos de un elemento; los atributos que no se ingresen al momento de insertar quedarán con un valor nulo (null).<br/>
c)	Delete: El programa delete se encarga de eliminar elementos de la tabla. Los datos de una tabla, sea en el diccionario de datos o de algún elemento, se guardan en bloques de datos. Cada bloque representa una columna; es decir, si una tabla tiene tres columnas un elemento de esta tabla ocupará tres bloques de datos para guardarse. El programa delete elimina los elementos de forma superficial; no elimina físicamente el dato, sino que coloca los datos de los bloques del elemento en -1. Esto provoca que cuando se realice una lectura de los datos, por parte de otro método, los elementos con datos “-1” son ignorados.<br/>
d)	Modify: El programa modify se encarga de cambiar valores de ciertos elementos en una tabla específica. Este método revisa en la tabla indicada los valores de una columna específica. Donde encuentre el valor encontrado lo cambia por el valor nuevo. Esto quiere decir que si en una tabla varios elementos comparten el mismo valor de columna al usar el modify se cambian todos, no solo uno.<br/>
e)	Select: El programa select se encarga de mostrar todos los datos de varias columnas de una tabla específica. Se pueden solicitar una, varias o todas las columnas de una tabla, esto depende de lo que desee el usuario. Luego, se muestran en pantalla todos los elementos con las columnas solicitadas

## Argumentos de entrada
a) Create: Para el funcionamiento del create, se digita el nombre de la nueva tabla, seguido del, o los atributos que contenga esta tabla. Los tipos de atributo permitidos son int (número entero), float (número flotante) y text (texto). La sintaxis para crear una tabla nueva es la siguiente: ./create <nombre_tabla> <tipo_columna_1-nombre_columna_1> <tipo_columna_2-nombre_columna_2> …<br/>

b) Insert: Para llevar a cabo su función, el usuario debe digitar una sentencia en donde se indica en cual tabla se desea agregar el elemento y el valor correspondiente a cada columna. Para insertar correctamente debe ingresar la siguiente sentencia en la aplicación de consola:
./insert into <nombre_tabla> <nombre_columna_a> <nombre_columna_b> ... values <valor_columna_a> <valor_columna_b> ...
<br/>
c) Delete: Para que pueda funcionar correctamente, el usuario debe digitar una sentencia en donde se indica de cual tabla se desea eliminar el elemento y el valor correcto correspondiente a una columna de este. Para proceder a eliminar un elemento de una tabla, se debe ingresar la siguiente sentencia en la aplicación de comandos:
./delete from <nombre_tabla> where <nombre_columna> = <dato_columna>
<br/>
d) Modify: Para activar correctamente el método, el usuario digita la sentencia donde se indica la tabla que desea modificar, seguido del nuevo dato y finalmente la condición de modificación. La sintaxis completa del método modify es la siguiente: ./modify from <nombre_tabla> <dato_nuevo> where <nombre_columna> = <dato_a_modificar>
<br/>
e) Select: Para lograr su funcionamiento, se llama a la función select, seguido de las columnas solicitadas (o ‘*’ en caso de que pida todas las columnas) y luego se indica la tabla en la que se buscará. Para seleccionar elementos de una tabla existente, la sentencia puede ser de la siguiente forma:
./select <columna_a> <columna_b> ... from <nombre_tabla>

## Retorno

a) Create: Este método ingresa bloques de tupla_catalogo en el catalog.dat. Si la tabla fue creada correctamente, el create devuelve un mensaje indicando que la tabla fue creada. Si hubo algún error de sintaxis se devuelve un aviso del error que impidió la creación de la tabla. Este método crea el archivo catalog.dat en caso de que no exista ninguno.
b) Insert: si cuando el programa parseo la sentencia ingresada no encontró ningún error, este procederá a guardar los bloques correspondientes en users.dat y notifica al usuario que la operación resultó exitosa. De lo contrario, se mostrará en pantalla que no se pudo ingresar el elemento y el motivo del porqué. Este método crea el archivo users.dat en caso de que este aún no exista.<br/>
c) Delete: Dentro del archivo users.dat, donde se encuentran los datos, se ubican los bloques correspondientes y se cambian sus valores por -1. De esta forma serán ignorados por los demás métodos (están programados para que así funcionen). Si la sentencia no tuvo ningún error a la hora de “parsearla” y el proceso anterior resultó exitoso, el programa notificará al usuario que la operación se llevó a cabo. De lo contrario, se mostrará el mensaje de que no se eliminó el elemento y la causa de esto.<br/>
d) Modify: Este método modifica uno o varios elementos que cumplan con los requisitos solicitados de forma directa, o sea en el archivo users.dat. Se encarga de reemplazar un bloque específico por la nueva versión de este (con alguna corrección). Si se encuentran valores por modificar en la tabla, simplemente se ejecuta el programa. En caso contrario, se le advertirá al usuario que hubo un error de sintaxis, o que no se encontró ningún elemento con el valor buscado.<br/>
e) Select: Se crea una lista simplemente enlazada con los valores de los bloques ubicados de los elementos correspondientes, uno detrás del siguiente. En caso de que existiera algún error, fuera por escritura incorrecta o la no existencia de algún atributo solicitado, como una tabla o una columna, esto se le notificará al usuario. En otro caso, el programa imprime la lista en forma de tabla, según la cantidad de columnas buscadas. Si no hay datos en la tabla buscada y esta existe, se imprime una tabla vacía, dado que la lista estará vacía.

## Plataforma Técnica
Lenguaje C.<br/>
Compatibilidad con Windows y Linux.<br/>

## Autores
Kevin Morales Marín
José Pablo Zamora Rodríguez
José Pablo Solano Morgan


