## Modelo del Dominio
![dominio](https://i.ibb.co/xgNNs7N/dominio.jpg)

## Modelo de Componentes
>El diagrama describe los componentes de la aplicación necesarios para implementar las historias relacionadas en el sprint 1

![componentes](https://i.ibb.co/2t4GbVT/componentes.jpg)

* **Views:** Contiene las vistas que implementan las GUI de la aplicación por medio de las clases Activity y Fragments
* **ViewModels:** Contiene las clases que conectan los modelos con las vistas a través de peticiones síncronas e implementaciones del patrón observador
* **Models:** En el modelo se encuentran componentes que implementan lógica de negocio, persistencia, integración, etc.
  * **Repository:** Tiene como responsabilidad exponer los servicio del modelo e implementar la lógica de negocio
  * **ServiceAdapters:** Encapsula la lógica de integración con los servicios del API

## Diagrama de Clases
>Se toma como ejemplo la funcionalidad de mostrar el listado de álbumes para describir las clases principales requeridas para implementar la solución. 

![clases](https://i.ibb.co/qMxHmKY/clases.jpg)
