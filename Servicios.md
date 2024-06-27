# Integración de Google Login en la Aplicación de Visualización de Imágenes Médicas

## Introducción

Para asegurar que solo usuarios autorizados puedan acceder a la aplicación de visualización de imágenes médicas, podemos integrar una API de Google Login. Esto permitirá verificar la identidad de los usuarios a través de sus cuentas de Google y compararla con una base de datos de usuarios autorizados, como doctores, radiólogos, tecnólogos y pacientes.

## Requisitos Previos
Cuenta de Google: Necesitas una cuenta de Google para configurar el proyecto en Google Cloud Platform (GCP).  
Google Cloud Project: Crea un proyecto en Google Cloud Platform para acceder a las APIs de Google.  
Base de Datos: Una base de datos (por ejemplo, MySQL, PostgreSQL, etc.) que contenga la lista de usuarios autorizados.  


### 1. Configurar el Proyecto en Google Cloud
* Crear un Proyecto en Google Cloud
* Habilitar API de Google+ y de Autenticación
* Configurar las Credenciales de OAuth 2.0
### 2. Integrar Google Login en la Aplicación
* Instalar Bibliotecas Necesarias.
* Configurar el Inicio de Sesión con Google en el Backend.
* Verificar Usuarios Autorizados

### 3. Configurar la Base de Datos
* Crear una Tabla de Usuarios Autorizados
* Agregar Usuarios Autorizados

Con esta integración, solo los usuarios autorizados pueden acceder a la aplicación de visualización de imágenes médicas después de iniciar sesión con sus cuentas de Google. La autenticación y autorización se manejan de manera segura, permitiendo un acceso controlado a los datos médicos sensibles.

