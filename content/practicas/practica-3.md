---
title: "Práctica 3"
date: 2025-11-21

---

![](Aspose.Words.b6a691f5-a1d0-4da9-9e68-baa6cb4f80e7.001.jpeg)

1. **Introducción**

El objetivo de esta práctica fue preparar nuestro entorno de trabajo para programar en Haskell. Haskell es un lenguaje de programación "funcional", lo que significa que aborda la solución de problemas de una manera diferente a otros lenguajes más comunes, enfocándose mucho en la transformación de datos.

La práctica se dividió en dos partes: primero, instalar todas las herramientas necesarias; y segundo, analizar una aplicación de ejemplo (una lista de tareas) para entender cómo funciona Haskell en la práctica.

2. **Primera Sesión: Instalación del Entorno de Desarrollo**

El primer paso fue instalar el ecosistema de Haskell. Afortunadamente, no tuvimos que instalar cada herramienta por separado.

Usamos una herramienta llamada GHCup, que actúa como un instalador y administrador general para todo lo relacionado con Haskell. El proceso fue el siguiente:

Visitamos la página oficial de descargas de Haskell.

Copiamos el comando de instalación que nos proporcionaba la página de GHCup.

Pegamos y ejecutamos ese comando en una terminal de PowerShell (sin modo de administrador, para que se instale correctamente en nuestro usuario).

GHCup se encargó de descargar e instalar automáticamente todo lo que necesitamos. Las herramientas principales que instaló fueron:

GHC (El Compilador): Es el "motor" principal. Es el programa que traduce nuestro código fuente de Haskell (archivos .hs) a un programa ejecutable que la computadora puede entender.

GHCi (El Intérprete): Es una herramienta interactiva, como una "calculadora" de Haskell. Nos permite escribir líneas de código y probarlas al instante sin necesidad de crear un archivo. Es excelente para aprender y experimentar.

Stack y Cabal (Los Gestores de Proyecto): Se pueden ver como los "jefes de obra" de nuestros proyectos. Cuando nuestro programa necesita "ingredientes" extra (código o librerías hechas por otras personas), Stack y Cabal se encargan de buscarlos, descargarlos y asegurarse de que todo funcione junto sin conflictos.

HLS (El Asistente de Código): Es un ayudante que se integra con nuestro editor de texto (como VS Code). Nos da sugerencias, nos marca errores mientras escribimos y nos ayuda a entender el código más rápido.

Al finalizar, abrimos la terminal y escribimos ghci para entrar al intérprete. Esto confirmó que la instalación fue un éxito y que las herramientas estaban listas para usarse.

3. **Segunda Sesión: Análisis de la Aplicación "TODO"**

La segunda parte consistió en entender una aplicación de ejemplo: una lista de tareas pendientes (TODO).

Lo interesante de esta aplicación es que no tiene una interfaz gráfica (ventanas o botones). Es un programa que se usa completamente desde la terminal de comandos.

¿Cómo funciona?

La idea central de la aplicación es muy sencilla: usa un simple archivo de texto (llamado todo.txt) como su base de datos. Cada línea en ese archivo es una tarea pendiente.

El programa funciona leyendo los comandos que le damos. Sus tres funciones principales son:

Añadir una Tarea

Comando: todo add "Comprar leche"

Acción: Cuando el programa ve el comando add, simplemente toma el texto entre comillas ("Comprar leche") y lo añade como una nueva línea al final del archivo todo.txt.

Listar las Tareas Comando: todo list

Acción: El programa lee el archivo todo.txt completo, toma cada línea y la imprime en la pantalla. Para que sea más útil, añade un número al inicio de cada línea (ej. "1. Comprar leche", "2. Estudiar Haskell").

Eliminar una Tarea Comando: todo remove 2

Acción: Esta es la parte más inteligente. Cuando le pedimos eliminar la tarea número 2, el programa lee todas las líneas de todo.txt y crea un nuevo archivo temporal, copiando todas las líneas excepto la número 2. Luego, borra el archivo original y renombra el temporal, actualizando así la lista.

Para compilar este proyecto, usamos la herramienta Stack. Al ejecutar el comando stack build, Stack se encargó de buscar las librerías necesarias, compilar todo el código y entregarnos un único archivo ejecutable (el programa todo) listo para ser usado.

4. **Conclusión**

Esta práctica fue una introducción completa al mundo de Haskell. No solo preparamos nuestro entorno de desarrollo con GHCup, sino que también pudimos ver con un ejemplo práctico cómo Haskell maneja tareas comunes, como leer y escribir archivos (I/O) y procesar comandos del usuario, todo de una manera lógica y estructurada.
