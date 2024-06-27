# Integración de Google Login en la Aplicación de Visualización de Imágenes Médicas

## Introducción

Para asegurar que solo usuarios autorizados puedan acceder a la aplicación de visualización de imágenes médicas, podemos integrar una API de Google Login. Esto permitirá verificar la identidad de los usuarios a través de sus cuentas de Google y compararla con una base de datos de usuarios autorizados, como doctores, radiólogos, tecnólogos y pacientes.

## Requisitos Previos
Cuenta de Google: Necesitas una cuenta de Google para configurar el proyecto en Google Cloud Platform (GCP).
Google Cloud Project: Crea un proyecto en Google Cloud Platform para acceder a las APIs de Google.
Base de Datos: Una base de datos (por ejemplo, MySQL, PostgreSQL, etc.) que contenga la lista de usuarios autorizados.
Pasos para la Integración

### 1. Configurar el Proyecto en Google Cloud

Crear un Proyecto en Google Cloud:

Ve a la consola de Google Cloud.
Crea un nuevo proyecto.
Habilitar API de Google+ y de Autenticación:

En la consola de Google Cloud, ve a "API y Servicios" > "Biblioteca".
Habilita la API de Google+ y la API de Autenticación.
Configurar las Credenciales de OAuth 2.0:

Ve a "Credenciales" en "API y Servicios".
Crea una nueva credencial de tipo "ID de cliente de OAuth".
Configura una pantalla de consentimiento OAuth y proporciona los detalles necesarios.
Guarda el ID de cliente y el secreto del cliente, los necesitarás para configurar la autenticación en tu aplicación.


### 2. Integrar Google Login en la Aplicación