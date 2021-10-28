## GitFlow
La organización del repositorio se hace aplicando la práctica definida en el modelo GitFlow. Se tiene una rama para “releases” llamada **main**, una rama de “desarrollo” llamada **develop** y ramas para implementación de funcionalidades **features**. Las integraciones entre las ramas de implementación y develop se hacen vía “pull requests”

Al iniciar la implementación de una nueva funcionalidad, el desarrollador debe crear un nuevo branch a partir de _develop_. El nombre del nuevo branch debe seguir la estructura _feature/huxx_nombre_funcionalidad_. 

Al finalizar el desarrollo se debe hacer un _pull request_ para integrar los cambios a _develop_. La aprobación de la integración debe ser asignada a un miembro del equipo previamente definido. Este miembro realiza las pruebas de la funcionalidad y de acuerdo al resultado aprueba o rechaza la solicitud.

## Acuerdos
|Acción   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
| Creación de ramas features | Miembro Equipo | Al momento de iniciar un nuevo desarrollo de una funcionalidad | Ambiente local |
| Solicitud pull request | Miembro Equipo | Al finalizar el desarrollo de la funcionalidad | Portal Github |
| Aprobación pull request | Miembro Equipo | Luego de verificada la funcionalidad del desarrollo | Portal Github |
| Creación release | Miembro Equipo | Todas las funcionalidad comprometidas en el release se encuentran integradas en develop | Portal Github |