# Documentación lista enlazada - lenguaje C 

## Crear un evento y una lista unidireccional de eventos

EL crear un evento para ingresarlo en una lista enlazada, hace como referencia a un nodo el cual será conectado con otros y así seguir una secuencia, además, es un punto de intersección, conexión o unión de varios elementos que confluyen en el mismo lugar.

Se crea un nodo llamado evento, el cual tiene un nombre tipo char, y un nodo evento con el conecta en el estado siguiente. y por consecuente se hace una lista de nodos conectados en una sola dirección, esta va a tener un nodo head (primero), un nodo last (ultimo), y una bandera de estados llamada "isempty".

![](https://1.bp.blogspot.com/-6_Py1RLT98Y/XuGYm2B6RCI/AAAAAAAAAC8/InFaZvhfzQoz66EXeRrJhgXvFHzzEhSvQCK4BGAsYHg/w400-h295/lista.png)

## Crear una lista de eventos

Realizando una lista de nodos o eventos, tenemos que esta siempre al crearse debe comenzar con su puntero de cabeza de nodo debe ir apuntando a NULL, al igual que su puntero a nodo ultimo ya que no cuentan con ningun nodo adentro, y al estar vacía va a iniciar con la bandera "isempty" en 0.


## Añadir nodo (addevent)

para añadir un nodo dentro de la lista entonces vamos a realizar los siguientes pasos:
1. Iteración dentro de la lista para verificar si hay algun nodo con el mismo nombre, si si entonces se rejecta.
2. Verificamos con una condición si la bandera de "isempty" está vacía (en 0):
> Si la lista está vacía, entonces se procede a añadir un nuevo nodo colocando los punteros de la lista apuntándole, tanto el puntero de la cabeza (Head), como el de la cola (last) hacia el nodo a ingresar, y por consiguiente, se pone la bandera de la lista "isempty" en 1 para indicar que la lista ya no está vacía por si se quiere ingresar otro nodo.

> Si la no está vacía, entonces se procede a unir nodos, esto se hace añadiendo el nodo que se va a agregar al final, entonces, se va a llamar al nodo ultimo de la lista "this.last" y se va a indicar que su siguiente va a ser el nodo actual "this.last.next=nodo", y luego se coloca el puntero de la cola de la lista apuntando hacia el nodo que se acaba de agregar "this.last=nodo".


![](https://www.monografias.com/trabajos101/las-istas-enlazadas/ximage002.jpg.pagespeed.ic.aVeI_N7MKO.jpg)


## vaciar la lista

para vaciar la lista, simplemente es como borrar o liberar espacio en la memoria dinámica, siendo así implementar el comando "free(this)", para liberar ese espacio ocupante de la lista.

## enlistar elementos de la lista

Es bastante sencillo, lo único que se tiene que hacer es una condición, lo cual permite identificar si la bandera de la lista "isempty" está en 0 o en 1:
> Si la bandera está en 0, es porque la lista está vacía y simplemente se imprime que está vacío.

> Si la bandera está en 1, es porque la lista tiene nodos en ella, a lo cual se procede a hacer un bucle condicional while y antes de el se crea un nodo auxiliar que va a ser igual al nodo cabeza de la lista "this.head", el bucle lo que va a decir es que mientras el nodo auxiliar sea diferente de un nulo, entonces va a imprimir el nombre (char) del nodo al que sea igual, y luego ese nodo pasa a ser igual al siguiente de ese nodo actual que está representando (nodo=nodo.next;).

## Buscar un elemento en la lista

Esta función nos va a permitir buscar un elemento en la lista enlazada, devolviendo así el nombre del elemento cuando este es buscado y encontrado. Siendo lo anterior de la siguiente manera:
1. se crea un nodo auxiliar que va a ser la cabeza de la lista "this.head", que al igual modo que cuando se va a enlistar los elementos de la lista, este va a estar en un bucle while con la misma condición de iterar mientras el nodo auxiliar sea diferente de NULL.
2. Se crea una condición dentro del bucle while, la cual va a estar al pendiente de cada iteración, verificando si el nombre del nodo ingresado como parámetro en la función es igual al nombre del nodo auxiliar que está iterando, si es así simplemente retorne el nodo que se pidió.
3. como final del bucle while, el nodo continúa su rumbo iterando, siendo así el siguiente de su actual "nodo= nodo.next;".
4. si al final de todas las iteraciones se llega a nulo, se retorna un NULL.

## Remover un evento (nodo) de la lista

Para poder remover o eliminar un nodo de la lista enlazada de eventos, dispondremos de la función creada anteriormente de "buscar un evento", entonces se va a crear dos nodos auxiliares, uno va a verificar si con la función "buscar nodo" le retorna NULL o no, y se procede a hacer lo siguiente:

> Si el valor retornado al nodo auxiliar 1 es igual NULL, significa que no está el nodo en la lista enlazada, por ende simplemente acaba la función con un "return".

> Si el valor retornado al nodo auxiliar 1 es diferente de NULL, entonces lo que se hace es que se va a iterar en la lista con el otro nodo auxiliar (auxiliar2) en la lista e irá comparando nombres del nodo siguiente si es que es igual con el nombre ingresado como parámetro en la función, luego de esto, si encuentra que al evaluar el nodo siguiente el nombre de ese concuerda con el que se quiere eliminar, entonces, simplemente el nodo actual va a ser igual al siguiente del siguiente "nodo=noso.next.next;". 



  
 



