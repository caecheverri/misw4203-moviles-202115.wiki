## Modelo del Dominio
![dominio](https://i.ibb.co/xgNNs7N/dominio.jpg)

## Modelo de Contexto
![contexto](https://i.ibb.co/k2KSFbz/contexto.jpg)

## Modelo de Componentes
>El diagrama describe los componentes de la aplicación necesarios para implementar las historias relacionadas en el sprint 1

![componentes](https://i.ibb.co/bbSsn9c/componentes.jpg)

* **Views:** Contiene las vistas que implementan las GUI de la aplicación por medio de las clases Activity y Fragments
* **ViewModels:** Contiene las clases que conectan los modelos con las vistas a través de peticiones síncronas e implementaciones del patrón observador
* **Models:** En el modelo se encuentran componentes que implementan lógica de negocio, persistencia, integración, etc.
  * **Repository:** Tiene como responsabilidad exponer los servicio del modelo e implementar la lógica de negocio
  * **ServiceAdapters:** Encapsula la lógica de integración con los servicios del API

## Diagrama de paquetes

![paquetes](https://i.ibb.co/8DKK04s/paquetes.jpg)

## Diagrama de Clases
### Funcionalidad Álbumes
![clases_album](https://i.ibb.co/XFy7pyf/clases-album.jpg)

### Funcionalidad Artistas
![clases_artistas](https://i.ibb.co/xMBsmXg/clases-artista.jpg)
