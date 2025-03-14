# Arquitectura de Software y Decisiones de Diseño
## 1. Introducción
Este documento describe la arquitectura de software elegida para gestionar la información de los estudiantes en un salón de clases. La solución debe ser escalable, eficiente y fácil de mantener, facilitando la búsqueda y ordenamiento de estudiantes mediante una interfaz intuitiva.

## 2. Estilo Arquitectónico
Se ha seleccionado la arquitectura Cliente-Servidor con MVC (Modelo-Vista-Controlador), ya que permite separar la lógica de negocio de la presentación y facilita la escalabilidad del sistema.

* **Modelo (M)**: Representa los datos de los estudiantes y maneja la lógica de almacenamiento y recuperación.
* **Vista (V)**: Interfaz gráfica o API para interactuar con el usuario.
* **Controlador (C)**: Maneja las solicitudes del usuario, interactúa con el modelo y actualiza la vista.

## 3. Tecnologías y Herramientas
* **Backend**: Django (Python)
* **Base de Datos**: MySQL
* **Frontend**: React
* **Despliegue**: Docker + Heroku/AWS.


## 4. Decisiones de Diseño Clave
Uso de una base de datos relacional en lugar de una NoSQL debido a la necesidad de estructurar y ordenar los datos de los estudiantes.
Implementación de búsqueda eficiente usando índices en la base de datos para mejorar el rendimiento.
Uso de Paginación y Caché para mejorar la velocidad de acceso a la lista de estudiantes en grandes volúmenes de datos.