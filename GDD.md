# GDD
## Overview
La idea principal es un ambiente procedural que con fenómenos naturales y ver como se va degradando el ambiente con el paso de fénomenos.
## Project Pillars
### Simulación Visual

Crear diferentes fenómenos naturales mediante sistemas de partículas, VFX y diferentes técnicas de simulación visual.

### Interacción con el entorno

Hacer que los fenómenos naturales tengan un efecto visual sobre los elementos del entorno.

Por ejemplo, que la lluvia pueda afectar visualmente al suelo o que el viento pueda mover diferentes elementos de la escena.

### Shaders y VFX

Utilizar shaders para modificar y adaptar los materiales del entorno dependiendo del fenómeno que esté sucediendo.

Utilizar VFX y partículas para representar los diferentes fenómenos naturales y conseguir que tengan un resultado visual creíble.

## Project Flow
Estos son los principales estados por los que puede pasar el proyecto:

<img width="960" height="720" alt="Project flow" src="https://github.com/user-attachments/assets/b6c0e493-b847-466f-9261-06f9b626213d" />


## Features y Sistemas
### Generación Procedural

Sistema encargado de generar proceduralmente el entorno natural.

La generación podrá incluir diferentes elementos como: terreno, vegetación, árboles, rocas o agua.

Objetivos: Investigar técnicas de generación procedural, crear diferentes configuraciones del entorno y crear una base sobre la que posteriormente puedan actuar los fenómenos naturales.

### Sistema de Fenómenos Naturales

Sistema encargado de controlar los diferentes fenómenos naturales que pueden producirse dentro del entorno. Cada fenómeno tendrá unas características diferentes y afectará de distinta manera a los elementos del escenario.

Por ejemplo: 

Lluvia:

Agua, suelo mojado, charcosy vegetación afectada.

Fuego:

Vegetación quemada, humo, brasas y superficies afectadas.

### Sistema de Degradación

Sistema encargado de modificar el estado de los elementos del entorno cuando son afectados por un fenómeno natural. Los elementos podrán tener diferentes estados dependiendo de la intensidad o duración de la interacción.

Objetivos: Representar la evolución del entorno, conseguir que los efectos de los fenómenos sean progresivos e investigar diferentes métodos para almacenar y modificar el estado de los elementos.

### Shaders y VFX

Sistemas encargados de representar visualmente los fenómenos naturales y los efectos sobre ellos.

Objetivos: Investigar y desarrollar shaders y VFX, representar fenómenos naturales y estados de degradación y conseguir una buena integración entre los fenómenos y la degradación en el entorno.

## Tutorialización + Accessibilidad
### Tutorialización

Al ser una experiencia experimental, el tutorial será sencillo.

Se explicará:

Cómo generar el entorno, cómo seleccionar un fenómeno, cómo activarlo, cómo modificar sus parámetros, cómo observar los cambios del entorno y cómo pausar y reiniciar la simulación.

### Accesibilidad

Se tendrá en cuenta que la interfaz sea sencilla de diferenciar, que se diferencie bien los estados visuales, que se pueda pausar, reanudar y reiniciar la simulación y una letra legible.

## Objetivo Usuario
El objetivo final sería observar cómo un entorno natural generado proceduralmente cambia y se degrada como consecuencia de diferentes fenómenos naturales.

Para ello el usuario podrá: Generar un entorno, explorar el entorno con la cámara, seleccionar y activar cualquier fenómeno natural, modificar sus parámetros, observar cómo afecta a los elementos en el entorno y reiniciar el entorno y probar otro fenómeno.

## Controles
Mover cámara: WASD

Rotar cámara: Ratón

Zoom: Rueda del ratón

Seleccionar fenómeno: Teclas 1, 2, 3...

Activar fenómeno: Click izquierdo

Modificar parámetros: Interfaz con ratón

Pausar: Esc

Reanudar: Esc

Reiniciar entorno: R o desde el menú de pausa

Salir: Desde el menú de pausa