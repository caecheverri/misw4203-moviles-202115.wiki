## Modelo del Dominio
![dominio](https://i.ibb.co/xgNNs7N/dominio.jpg)

## Modelo de Contexto
![contexto](https://i.ibb.co/k2KSFbz/contexto.jpg)

## Modelo de Componentes
![componentes](https://i.ibb.co/bbSsn9c/componentes.jpg)

>Los componentes identificados separan la aplicación en las tres capas propuestas por el estilo de arquitectura MVVM, de acuerdo a las siguientes responsabilidades por componente

* **Views:** Contiene los elementos que implementan las GUI de la aplicación como vistas, reglas de navegación, adaptadores de datos, etc
* **ViewModels:** Contiene las clases que conectan los modelos con las vistas a través del patrón observador
* **Models:** Contiene elementos que implementan lógica de negocio, persistencia, integración con recursos externos, además del modelo de datos de la aplicación.

## Diagrama de paquetes

![paquetes](https://i.ibb.co/5LrvvC1/paquetes.jpg)

>Los paquetes definidos agrupan las clases que implementan patrones de diseño o elementos del estilo de arquitectura MVVM

* **adapters:** Clases que adaptan los datos usados al gestionar listas de elementos en la GUI
* **fragments:** Clases usadas para reutilizar un Activity de la aplicación
* **viewmodels:** Clases que implementan los conectores de la capa view con la capa model, usando el patrón de diseño Observer
* **repositories:** Clases que implementan el patrón de diseño Repository en la capa model, su finalidad es exponer las funcionalidades responsables de persistir información e integrarse con recursos externos.
* **servicesadapters:** Clases que implementan el patrón ServiceAdpater, el cual centraliza la lógica de integración con recursos externos que pueden ser consumidos por red, bluetooth, etc. Para el caso de la aplicación, se consume el API REST de los servicios.

## Diagrama de Clases
### Funcionalidad Álbumes
![clases_album](https://i.ibb.co/VY1YLYH/clases-album.jpg)

### Funcionalidad Artistas
![clases_artistas](https://i.ibb.co/Jmcf4bD/clases-artista.jpg)

### Funcionalidad Coleccionistas
![clases_coleccionistas](https://i.ibb.co/FnF3CRQ/arquitectura-clases-colecionista-drawio.png)

### Funcionalidad Detalle Album
![clases_cancion.png](https://i.postimg.cc/2jBh8YBk/Cancion-Diagrama.png)](https://postimg.cc/0rPbcLfF)