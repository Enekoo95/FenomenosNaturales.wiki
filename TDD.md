# TDD
## Objetivos Técnicos
### Lista:

Desarrollar un sistema capaz de generar proceduralmente un entorno natural.

Generar elementos como terreno, vegetación, rocas y otros elementos naturales.

Implementar diferentes fenómenos naturales dentro del entorno.

Crear un sistema capaz de modificar el estado de los elementos afectados.

Representar diferentes niveles de degradación del entorno.

Utilizar Material Editor para representar visualmente los cambios producidos.

Utilizar Niagara para desarrollar los fenómenos naturales.

Conseguir que los fenómenos interactúen visualmente con los elementos del entorno.

Investigar cómo almacenar y modificar el estado de los elementos afectados.

Mantener una arquitectura que permita añadir nuevos fenómenos y estados de degradación.

## Riesgos Técnicos
Riesgo: Crear un entorno suficientemente variado puede ser complejo.   Solución: Comenzar con un entorno más pequeño y después de ahí hacer algo más complejo.

Riesgo: La degradación se puede convertir muy compleja.                Solución: Utilizar cambios de estado y materiales.

Riesgo: Simular muchos fenómenos puede aumentar el alcance.            Solución: Priorizar una simulación visual.

## Guías de Estilo
El proyecto se hará en Unreal y se usará principalmente C++ y después Blueprints para cosas más secundarias como el menú o la UI.

## Librerías Externas
Como librerías externas se usarán Niagara System, Material Editor y Blueprints.

## Políticas de Ramas
Estará la rama main y de ahí saldrán ramas y los commits se harán poniendo Add, Update y Fix y después la explicación de lo que se ha hecho.

## Presupuesto de Performance
La idea principal es que se haga un entorno y con unos pocos fenómenos dependiendo del tiempo que se tarde en hacer cada uno y hacer que se vea bien la degradación.

## Método de Entrega de Builds
Las builds se harán desde Unreal y se harán poniendo el nombre del proyecto y la versión.

## Versionado
V1: Generación procedural básica, movimiento de cámara y vegetación y elementos naturales.

V2: Primer fenómeno, sistema de degradación y interacción fenómeno entorno.

V3: Hacer más fenómenos, crear materiales de degradación y empezar con el Niagara System.

V4: Terminar todo lo visual e integrar.

## Plataforma y Requisitos
Se hará para PC y se necesitará Windows 11.

## Elección de Engine
Se usará Unreal Engine como motor por los recursos que tiene como Niagara System y poder aprender más sobre el motor.