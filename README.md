# LlanquihueTourApp

## Descripción del sistema

LlanquihueTourApp es una aplicación desarrollada en Java para la gestión de tours turísticos de la agencia Llanquihue Tour. El sistema permite cargar información desde archivos externos, almacenar los datos en estructuras dinámicas y realizar operaciones de visualización, filtrado y búsqueda de registros mediante consola.

En esta nueva versión del proyecto se incorporó una **jerarquía de clases con herencia simple** para representar distintos tipos de servicios turísticos, reutilizando atributos comunes y especializando las características de cada servicio.

Este proyecto fue desarrollado aplicando conceptos de Programación Orientada a Objetos (POO), organización modular mediante paquetes, manejo de archivos, uso de colecciones, composición y herencia.

## Objetivo de la semana 6

Implementar una jerarquía de clases utilizando herencia simple, donde una clase base represente los atributos comunes de los servicios turísticos y las subclases agreguen información específica mediante el uso de `extends`, `super(...)` y la sobrescritura del método `toString()`.

## Funcionalidades

* Carga de datos desde archivo de texto.
* Almacenamiento de información utilizando ArrayList.
* Visualización de todos los tours registrados.
* Filtrado de tours según precio.
* Búsqueda de tours por tipo.
* Implementación de composición entre clases.
* Implementación de herencia simple para distintos servicios turísticos.
* Creación y visualización de servicios turísticos mediante objetos de prueba.

## Estructura del proyecto

### Paquete `model`

* `Tour.java`: representa un tour turístico.
* `Proveedor.java`: representa el proveedor asociado a cada tour.
* `ServicioTuristico.java`: clase base con los atributos comunes de los servicios turísticos.
* `RutaGastronomica.java`: subclase que representa una ruta gastronómica.
* `PaseoLacustre.java`: subclase que representa un paseo lacustre.
* `ExcursionCultural.java`: subclase que representa una excursión cultural.

### Paquete `data`

* `GestorDatos.java`: encargado de leer los datos desde archivo y gestionar las búsquedas.
* `GestorServicios.java`: crea instancias de prueba de los distintos servicios turísticos.

### Paquete `ui`

* `Main.java`: punto de entrada y ejecución del sistema.

## Relación entre clases

La clase `Tour` posee una relación de composición con la clase `Proveedor`. Cada objeto `Tour` contiene un objeto `Proveedor`, representando la entidad encargada de ofrecer el servicio turístico.

Además, la clase `ServicioTuristico` actúa como superclase de `RutaGastronomica`, `PaseoLacustre` y `ExcursionCultural`, reutilizando los atributos comunes mediante herencia.

## Ejecución del sistema

1. Abrir el proyecto en IntelliJ IDEA.
2. Verificar que el archivo `tours.txt` se encuentre en la carpeta `resources`.
3. Ejecutar la clase `Main`.

El sistema mostrará:

* Todos los tours cargados.
* Tours con precio superior a $20.000.
* Resultados de búsqueda por tipo.
* Los servicios turísticos creados mediante herencia.

## Formato del archivo de datos

Cada línea del archivo debe seguir el siguiente formato:

`NombreDelTour;Tipo;Precio`

Ejemplo:

* Ruta Lago Llanquihue;Lacustre;25000
* City Tour Puerto Varas;Cultural;18000
* Excursion Volcan Osorno;Aventura;35000

## Tecnologías utilizadas

* Java
* Programación Orientada a Objetos (POO)
* Herencia
* Composición
* ArrayList
* BufferedReader
* FileReader
* IntelliJ IDEA

## Autor

Benjamín

**Desarrollo Orientado a Objetos I – Duoc UC**
