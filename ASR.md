# Requerimientos Arquitectónicamente Significativos (ASR)
## 1. Escalabilidad
* Descripción: El sistema debe ser capaz de manejar un crecimiento en la cantidad de estudiantes sin degradar el rendimiento.
* Impacto en la Arquitectura:

Uso de una base de datos relacional con índices optimizados para mejorar la búsqueda y el ordenamiento.
Posibilidad de escalar horizontalmente con balanceo de carga si se aumenta la demanda.
Implementación de paginación en las consultas para evitar sobrecarga en la base de datos.
## 2. Rendimiento y Eficiencia
* Descripción: La búsqueda y ordenamiento de estudiantes debe realizarse en menos de 2 segundos para un conjunto de hasta 10,000 registros.
* Impacto en la Arquitectura:

Uso de índices en la base de datos para optimizar las consultas.
Aplicación de técnicas de caching para reducir las consultas repetitivas.
Selección de estructuras de datos eficientes para manejar listas de estudiantes (por ejemplo, árboles balanceados para búsquedas rápidas).
## 3. Mantenibilidad y Modularidad
* Descripción: El código debe ser fácil de extender y modificar sin afectar otras partes del sistema.
* Impacto en la Arquitectura:

Uso del patrón Modelo-Vista-Controlador (MVC) para separar responsabilidades.
Aplicación de inyección de dependencias para desacoplar componentes.
Organización del código en módulos independientes, permitiendo la evolución del sistema con nuevas funcionalidades sin afectar la estructura actual.
## 4. Seguridad y Control de Acceso
* Descripción: Solo usuarios autorizados deben poder modificar la lista de estudiantes.
* Impacto en la Arquitectura:

Implementación de autenticación y autorización basada en roles (JWT o OAuth).
Cifrado de datos sensibles en la base de datos.
Protección contra ataques de inyección SQL y validación de entrada para evitar vulnerabilidades.
## 5. Disponibilidad y Confiabilidad
* Descripción: El sistema debe estar disponible al menos el 99.9% del tiempo.
* Impacto en la Arquitectura:

Uso de servidores con alta disponibilidad en la nube (AWS, Azure, Heroku).
Implementación de backup automático de la base de datos para evitar pérdida de información.
Manejo de errores y logs centralizados para monitorear el estado del sistema.