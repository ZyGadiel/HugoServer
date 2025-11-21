---
title: "Práctica 2"
date: 2025-11-21

---

Reporte de Proyecto: Biblioteca en Python (POO)

Autor: Gadiel Rodriguez Matricula: 372927 Fecha: 17 de octubre de 2025 Materia: Paradigmas de la progrmacion

INTRODUCCION

Este reporte explica el proceso de modernizacion de un sistema de

biblioteca. Originalmente, el sistema estaba hecho en lenguaje C usando un estilo de programacion estructurada. La nueva version se desarrollo en Python aplicando el paradigma de Programacion Orientada a Objetos (POO).

El objetivo principal es demostrar las ventajas que ofrece la POO, como una mejor organizacion del codigo, y como facilita que el sistema pueda crecer y recibir mantenimiento a futuro. Para esto, se aplicaron sus conceptos fundamentales: clase, objeto, encapsulamiento, abstraccion, herencia y polimorfismo.

CONCEPTOS DE POO APLICADOS

A continuacion, se explica cada concepto clave de la POO con un ejemplo de como se uso en el nuevo sistema de la biblioteca.

1\. Clase y Objeto

Concepto: Una CLASE es como un plano o un molde. Define las

caracteristicas (llamadas atributos) y los comportamientos (llamados metodos) que algo tendra. Por si sola, una clase no hace nada, solo es una definicion. Un OBJETO es la cosa real que se crea a partir de ese plano (la clase). Es una “instancia” de una clase, y ya tiene sus propios datos y puede realizar las acciones definidas en el plano.

Ejemplo en el codigo: La clase Usuario es el plano que define como debe ser cualquier usuario de la biblioteca. usuario\_juan es un objeto, es decir, un usuario concreto y real creado a partir de ese plano.

**Definicion de la CLASE (el plano)**

class Usuario: def **init**(self, nombre, usuario\_id): self.\_nombre = nombre self.\_usuario\_id = usuario\_id self.\_items\_prestados = []

def mostrar\_info(self):

`    `print(f"ID: {self.usuario\_id}, Nombre: {self.nombre}")

**Creacion de un OBJETO (el usuario real)**

usuario\_juan = Usuario(“Juan Perez”, “user001”)

1\. Encapsulamiento

Concepto: Este principio consiste en agrupar los datos (atributos) y los metodos que trabajan con esos datos dentro de una misma unidad, que es la clase. Ademas, busca ocultar los detalles internos de un objeto. Los datos se marcan como “privados” para que no se puedan modificar directamente desde fuera, protegiendolos de cambios accidentales o invalidos. Para acceder a ellos o modificarlos, se usan metodos publicos (getters y setters) que actuan como una barrera de control.

Ejemplo en el codigo: En la clase Item, los atributos como \_titulo y estado estan encapsulados (el guion bajo es una convencion para indicar que son “protegidos”). Si alguien quiere cambiar el estado de un item, debe usar el metodo setter @estado.setter. Este metodo revisa que el nuevo estado sea valido (“disponible” o “prestado”) antes de permitir el cambio, asegurando la integridad de los datos.

class Item: def **init**(self, titulo, item\_id, estado=“disponible”): self.\_titulo = titulo # Atributo encapsulado self.\_estado = estado # Atributo encapsulado

@property

def estado(self):

`    `return self.\_estado

@estado.setter

def estado(self, nuevo\_estado):

- Este metodo controla que el nuevo estado sea valido

`    `if nuevo\_estado in ["disponible", "prestado"]:

`        `self.\_estado = nuevo\_estado

`    `else:

`        `print("Error: Estado no valido.")

1\. Abstraccion

Concepto: La abstraccion se enfoca en ocultar la complejidad y mostrar solo la funcionalidad esencial. Es como usar un control remoto: sabes que el boton de encendido prende la television, pero no necesitas conocer los circuitos internos que lo hacen funcionar. En POO, esto se logra con clases abstractas, que definen una interfaz comun (un conjunto de metodos obligatorios) para un grupo de clases hijas, sin decir como debe funcionar cada metodo.

Ejemplo en el codigo: La clase Item es una clase base abstracta. Define que cualquier cosa que sea un “Item” en la biblioteca (como un libro o una revista) DEBE tener un metodo mostrar\_info(). Sin embargo, la clase Item no implementa este metodo, solo lo declara. Esto obliga a las clases hijas, como Libro y Revista, a crear su propia version de mostrar\_info(), garantizando que todos los items se puedan mostrar, aunque lo hagan de forma diferente.

from abc import ABC, abstractmethod class Item(ABC): # … (otros metodos) …

@abstractmethod

def mostrar\_info(self):

- Este metodo es abstracto, no tiene codigo.
- Obliga a las clases hijas a implementarlo.

`    `pass

1\. Herencia

Concepto: La herencia es un mecanismo que permite que una clase nueva (llamada subclase o clase hija) adquiera los atributos y metodos de una clase ya existente (llamada superclase o clase padre). Esto es muy util para reutilizar codigo y crear una jerarquia logica. El hijo hereda todo lo del

padre y ademas puede anadir sus propias caracteristicas o modificar las heredadas.

Ejemplo en el codigo: Las clases Libro y Revista heredan de la clase Item. Gracias a esto, ambas reutilizan automaticamente los atributos titulo, item\_id y estado, asi como sus metodos getter y setter. No hay que volver a escribir ese codigo. Libro solo se preocupa por anadir lo que le es especifico, como autor y genero.

**‘Libro’ es la clase hija que hereda de la clase padre ‘Item’**

class Libro(Item): def **init**(self, titulo, item\_id, autor, genero): # Se llama al constructor de la clase padre (Item) para # inicializar los atributos que se heredan. super().\_\_init\_\_(titulo, item\_id)

- Se anaden los atributos propios de Libro

`    `self.\_autor = autor

`    `self.\_genero = genero

1\. Polimorfismo

Concepto: La palabra significa “muchas formas”. En POO, se refiere a la capacidad de los objetos de diferentes clases de responder a la misma llamada de metodo de maneras especificas para cada clase. Permite tratar a objetos distintos de la misma manera. Si tienes una lista de animales

(perros, gatos, vacas) y a cada uno le pides que haga su sonido, el

polimorfismo se encarga de que el perro ladre, el gato maulle y la vaca muja, aunque la orden (“haz tu sonido”) sea la misma para todos.

Ejemplo en el codigo: Tanto la clase Libro como la clase Revista tienen un metodo que se llama exactamente igual: mostrar\_info(). Si tenemos una lista con varios items (algunos libros, algunas revistas) y recorremos la lista llamando a item.mostrar\_info(), Python automaticamente sabe que version del metodo ejecutar dependiendo de si el objeto es un Libro o una Revista.

**En la clase Biblioteca**

def mostrar\_todos\_los\_items(self): for item in self.\_items: # POLIMORFISMO EN ACCION: # La misma llamada, item.mostrar\_info(), se comporta # diferente si item es un Libro o una Revista. item.mostrar\_info()

COMPARACION: VERSION EN C vs.VERSION EN PYTHON (POO) Organizacion del Codigo

Version en C (Estructurada): Los datos (en structs) y las funciones que los manipulan estan separados. Esto hace que la logica este dispersa y sea mas dificil de seguir.

Version en Python (POO): Los datos (atributos) y la logica (metodos) estan agrupados en objetos. El codigo es mas ordenado, cohesivo y modular.

Proteccion de Datos

Version en C: No hay proteccion real. Cualquier funcion puede modificar los datos de una struct directamente, lo que puede causar errores dificiles de encontrar.

Version en Python: El encapsulamiento protege los datos. Solo se puede acceder a ellos a traves de metodos controlados, lo que aumenta la seguridad y la integridad.

Reutilizacion de Codigo

Version en C: Muy baja. Si se quisiera anadir un nuevo tipo de item como “Mapa”, habria que crear nuevas structs y duplicar o modificar muchas funciones existentes.

Version en Python: Muy alta. Gracias a la herencia, simplemente se crea una nueva clase Mapa que hereda de Item, reutilizando toda la logica base y anadiendo solo lo nuevo.

Escalabilidad

Version en C: Es dificil hacer crecer el sistema. Anadir nuevas funcionalidades a menudo requiere cambiar codigo en muchas partes, aumentando el riesgo de introducir errores.

Version en Python: Es mucho mas sencillo. Es facil anadir nuevas clases o metodos sin afectar el codigo que ya existe, gracias a la modularidad y la abstraccion.

CONCLUSIONES SOBRE LAS VENTAJAS DE POO

La migracion del sistema de biblioteca a Python con POO demostro ser una decision muy acertada. Las ventajas mas importantes que se observaron fueron:

Modularidad y Mantenimiento: El codigo esta organizado en clases logicas (Biblioteca, Usuario, Item). Cada clase es como una pieza independiente, lo que hace que sea mucho mas facil de mantener, depurar y entender. Si hay un error en la clase Usuario, no afectara a la clase Item.

Reutilizacion de Codigo: La herencia fue el concepto mas poderoso para evitar repetir codigo. La logica comun para todos los items de la biblioteca se definio una sola vez en la clase Item, y las clases Libro y Revista la reutilizaron, ahorrando tiempo y esfuerzo.

Flexibilidad y Escalabilidad: El sistema ahora es extremadamente flexible. Gracias al polimorfismo y la abstraccion, si en el futuro se necesita anadir “Peliculas” o “CDs”, solo se tendrian que crear nuevas clases que hereden de Item. El nucleo del sistema (prestamos, devoluciones, etc.) no necesitaria ninguna modificacion.

Codigo mas Intuitivo: La POO permite modelar entidades y procesos del mundo real de una manera mas directa y natural. El codigo resultante es mas facil de leer y entender, ya que las interacciones como biblioteca.prestar\_item(usuario, libro) reflejan claramente lo que esta sucediendo.

En resumen, la Programacion Orientada a Objetos no es solo un conjunto de tecnicas, sino un cambio de mentalidad que guia hacia la creacion de software mas robusto, flexible y sostenible a largo plazo.
