En esta sección nos centraremos en evaluar y corregir las Historias de Usuario n°01 y n°04.

## HU 01: Visualización de imágenes en las direcciones ortogonales

Con base en la evaluación de arquitectura y las necesidades del cliente, se identificó un problema de rendimiento en la carga de imágenes, especialmente al consultarlas desde la base de datos (BDD).

Para optimizar este aspecto, se modificó la forma de almacenar las imágenes, guardando únicamente la ruta de acceso en la BDD, en lugar de almacenar directamente los archivos. Esto resulta significativamente más eficiente.

## HU 04: Inicio de sesión

En este caso, gracias a las pruebas realizadas en el hito 3 y en función de sus resultados, se decidió implementar mejoras en el proceso de inicio de sesión del sitio web.

La seguridad del inicio de sesión fue optimizada mediante la verificación de intentos de acceso y registros inválidos. Además, se implementó un mejor manejo de la sesión del usuario en el sitio.
