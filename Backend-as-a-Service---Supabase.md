# ¿Qué es Backend as a Service (BaaS) y qué lo diferencia de PaaS y SaaS?

### BaaS
Backend-as-a-Service (BaaS) es un modelo de servicio en la nube en el que los desarrolladores subcontratan todos los aspectos en segundo plano de una aplicación web o móvil para que solo tengan que escribir y mantener el frontend.

[BaaS](https://www.cloudflare.com/es-es/learning/serverless/glossary/backend-as-a-service-baas/)

### Principales diferencias entre PaaS y SaaS:

* BaaS: Se centra en proporcionar solo el backend de una aplicación (bases de datos, autenticación, etc.).

* PaaS: Ofrece una plataforma completa para desarrollar, desplegar y gestionar aplicaciones, incluyendo tanto el backend como el frontend.

* SaaS: Proporciona aplicaciones listas para usar directamente por los usuarios finales, sin necesidad de personalización del backend.

[Diferencia](https://cloud.google.com/learn/paas-vs-iaas-vs-saas)

# ¿Cuáles son las principales ventajas de usar BaaS en proyectos IoT?

### Principales ventajas 

* Mayor eficiencia y velocidad de desarrollo: BaaS permite a los desarrolladores centrarse en la lógica de la aplicación y la experiencia del usuario, en lugar de dedicar tiempo a la construcción y gestión de la infraestructura de backend. Esto acelera el proceso de desarrollo, reduce los costes de desarrollo y permite lanzar aplicaciones más rápido al mercado.

* Reducción de costes: BaaS elimina la necesidad de invertir en servidores, bases de datos, seguridad y otros componentes de backend, lo que reduce significativamente los costes de desarrollo. Los modelos de suscripción de BaaS suelen ser más rentables que la gestión interna de la infraestructura de backend.

* Escalabilidad y fiabilidad: BaaS ofrece una infraestructura escalable que se adapta a las necesidades cambiantes de la aplicación. Los proveedores de BaaS se encargan de la gestión de la infraestructura, garantizando la disponibilidad y el rendimiento de la aplicación.

* Seguridad y cumplimiento: Los proveedores de BaaS se encargan de la seguridad de los datos y la infraestructura de backend, lo que garantiza el cumplimiento de las normas de seguridad y privacidad. Esto libera a los desarrolladores de la responsabilidad de gestionar la seguridad, permitiéndoles centrarse en otros aspectos del desarrollo.

* Integración con otros servicios: BaaS suele ofrecer integraciones con otros servicios, como plataformas de análisis, redes sociales, plataformas de pago y más. Esto simplifica el proceso de desarrollo y permite crear aplicaciones con funciones más completas.

[Ventajas](https://hrdtoolkit.org/baas/)

# ¿Qué es Supabase y cómo se posiciona como alternativa a Firebase?

### Qué es Supabase
Es una plataforma de desarrollo backend que nos permite construir aplicaciones modernas con una base de datos en tiempo real, autenticación y almacenamiento integrado. [Supabase](https://www.luisllamas.es/que-es-y-como-usar-supabase/)

### Cómo se posiciona como alternativa a Firebase
* **Consultas complejas:** Supabase utiliza PostgreSQL, un sistema de base de datos relacional de objetos de código abierto que admite consultas complejas. Firebase ofrece dos tipos de bases de datos: Realtime Database (una base de datos NoSQL en la nube) y Cloud Firestore (una base de datos NoSQL avanzada en la nube).

* **Funciones (sin servidor):** Firebase tiene Cloud Functions, que le permiten ejecutar código backend, mientras que Supabase no tiene una plataforma de funciones sin servidor nativa e integrada, pero puede integrarse con servicios de terceros como AWS Lambda o Azure Functions.

* **Analítica:** Supabase no cuenta con una solución de análisis integrada, pero puede integrarse con herramientas de análisis de terceros. Firebase proporciona análisis de aplicaciones con informes detallados de eventos y datos demográficos de los usuarios.

* **Modelo de precios:** Supabase ofrece modelos de suscripción escalonados con límites que van desde Gratis, Pro ($25/mes) hasta Team ($599/mes), mientras que Firebase cobra según la cantidad de lecturas, escrituras, almacenamiento, etc.

* **Confiabilidad y ecosistema:** Firebase ofrece una gama de extensiones prediseñadas que se integran con otros servicios de Firebase y Google Cloud. Gracias a su madurez y al respaldo de Google, se beneficia de un amplio ecosistema. Esto significa que el almacenamiento de archivos es más escalable, las bibliotecas cliente son más completas, cuenta con análisis de aplicaciones integrado y está mucho más probado. Si bien Supabase no cuenta con algunas de estas funciones integradas, puede ampliarse con extensiones de PostgreSQL, complementos de la comunidad y servicios de terceros.

[Firebase vs. Supabase](https://dev.to/codeparrot/firebase-vs-supabase-4770)

# ¿Qué servicios ofrece Supabase (base de datos, autenticación, almacenamiento, funciones edge, etc.)?

* **Base de datos (Database):** Supabase utiliza PostgreSQL, una base de datos relacional de código abierto conocida por su robustez y escalabilidad. Esto permite a los desarrolladores aprovechar las características avanzadas de SQL para gestionar datos de manera eficiente.

* **Autenticación (Auth):** Ofrece servicios de autenticación que permiten gestionar el registro, inicio de sesión y permisos de los usuarios, facilitando la implementación de sistemas de seguridad en las aplicaciones.

* **Almacenamiento (Storage):** Proporciona soluciones para el almacenamiento y gestión de archivos, permitiendo a las aplicaciones manejar contenido multimedia y otros tipos de datos de manera sencilla y segura.

* **Funciones Edge (Edge Functions):** Supabase permite desplegar funciones serverless escritas en TypeScript o JavaScript que se ejecutan en ubicaciones geográficas cercanas a los usuarios, mejorando el rendimiento y reduciendo la latencia. Estas funciones son útiles para tareas como la escucha de webhooks o la integración con terceros.

* **Actualizaciones en tiempo real (realtime):** Ofrece la capacidad de suscribirse a cambios en la base de datos y recibir actualizaciones instantáneas, lo que es esencial para aplicaciones que requieren sincronización en tiempo real.

[Servicios](https://supabase.com/docs)

# ¿Cómo se puede integrar Supabase con una aplicación web que consume datos de un dispositivo IoT?

### **Enfoques**: Integrar Supabase en una aplicación web que consume datos de un dispositivo IoT puede lograrse mediante los siguientes enfoques:

* **Conexión directa del dispositivo IoT a Supabase:** Utiliza bibliotecas específicas que permiten que dispositivos como ESP32 o ESP8266 se conecten directamente a Supabase. Por ejemplo, la biblioteca ESPSupabase facilita la conexión de estos dispositivos a Supabase a través de su API REST y WebSockets, incluyendo autenticación de usuarios. [Conexión](https://github.com/jhagas/ESPSupabase)

* **Uso de plataformas intermedias para integrar MQTT con Supabase:** Si tu dispositivo IoT utiliza el protocolo MQTT para la comunicación, puedes emplear herramientas como **n8n** o **Peliqan** para crear flujos de trabajo que automaticen la transferencia de datos entre MQTT y Supabase sin necesidad de programar integraciones personalizadas.​ [n8n](https://n8n.io/integrations/mqtt/and/supabase/)

* **Integración a través de plataformas de automatización:** Servicios como **Pipedream** ofrecen integraciones predefinidas entre APIs de dispositivos IoT, como Bolt IoT o Adafruit IO, y Supabase, permitiendo configurar flujos de trabajo que envían datos desde el dispositivo IoT a Supabase y viceversa.

### **Pasos generales para la integración:** 

* Configuración de Supabase:

  - Crea una cuenta en Supabase y configura una base de datos que almacenará los datos del dispositivo IoT.​

  - Define las tablas y estructuras necesarias para almacenar la información proveniente del dispositivo.​

* Conexión del dispositivo IoT:

  - Si el dispositivo es compatible con bibliotecas como ESPSupabase, implementa la conexión directa utilizando las funciones proporcionadas por estas herramientas.​

  - Si el dispositivo utiliza MQTT, configura un broker MQTT y utiliza una plataforma intermedia para conectar este broker con Supabase.​

* Desarrollo de la aplicación web:

  - Utiliza el SDK de Supabase para conectar la aplicación web a la base de datos y acceder a los datos en tiempo real.​

  - Implementa interfaces de usuario que presenten la información del dispositivo IoT de manera intuitiva y en tiempo real.

# Arquitectura de Supabase

![Supabase arquitectura](https://supabase.com/docs/_next/image?url=%2Fdocs%2Fimg%2Fsupabase-architecture.svg&w=640&q=75&dpl=dpl_8k5gn89QYwLwn9x2M6fbnLzNicyY)

* Postgres (base de datos): Postgres es el núcleo de Supabase. No abstraemos la base de datos de Postgres: puedes acceder a ella y usarla con todos los privilegios. Ofrecemos herramientas que hacen que Postgres sea tan fácil de usar como Firebase.

  - Documentos oficiales: [postgresql.org/docs](https://www.postgresql.org/docs/current/index.html)
  - Código fuente: [github.com/postgres/postgres](https://github.com/postgres/postgres) (espejo)
  - Licencia: [Licencia PostgreSQL](https://www.postgresql.org/about/licence/) - Idioma: C

* Estudio (panel de control): Un panel de control de código abierto para administrar su base de datos y servicios.

  - Documentos oficiales: [documentación de Supabase](https://supabase.com/docs)
  - Código fuente: [github.com/supabase/supabase](https://github.com/supabase/supabase/tree/master/apps/studio)
  - Licencia: [Apache 2](https://github.com/supabase/supabase/blob/master/LICENSE)
  - Lenguaje: TypeScript

* GoTrue (Autenticación): Una API basada en JWT para la gestión de usuarios y la emisión de tokens de acceso. Se integra con la seguridad de nivel de fila de PostgreSQL y los servidores de API.

  - Documentos oficiales: [Documentos de referencia de Supabase Auth](https://supabase.com/docs/reference/auth)
  - Código fuente: [github.com/subabase/gotrue](https://github.com/supabase/gotrue)
  - Licencia: [MIT](https://github.com/supabase/gotrue/blob/master/LICENSE)
  - Idioma: Ir

* PostgREST (API): Un servidor web independiente que convierte tu base de datos Postgres directamente en una API RESTful. Lo usamos con nuestra [pg_graphql](https://github.com/supabase/pg_graphql)extensión para proporcionar una API GraphQL.

  - Documentos oficiales: [postgrest.org](https://postgrest.org/)
  - Código fuente: [github.com/PostgREST/postgrest](https://github.com/PostgREST/postgrest)
  - Licencia: [MIT](https://github.com/PostgREST/postgrest/blob/main/LICENSE)
  - Idioma: Haskell

* Tiempo real (API y multijugador): Un motor WebSocket escalable para administrar la presencia de usuarios, transmitir mensajes y transmitir cambios en la base de datos.

  - Documentos oficiales: [documentación de Supabase Realtime](https://supabase.com/docs/guides/realtime)
  - Código fuente: [github.com/subabase/realtime](https://github.com/supabase/realtime)
  - Licencia: [Apache 2](https://github.com/supabase/realtime/blob/main/LICENSE)
  - Idioma: Elixir

* API de almacenamiento (almacenamiento de archivos grandes): Un servicio de almacenamiento de objetos compatible con S3 que almacena metadatos en Postgres.

  - Documentos oficiales: [Documentos de referencia de Supabase Storage](https://supabase.com/docs/reference/storage)
  - Código fuente: [github.com/subabase/storage-api](https://github.com/supabase/storage-api)
  - Licencia: [Apache 2.0](https://github.com/supabase/storage-api/blob/master/LICENSE)
  - Lenguaje: Node.js / TypeScript

* Deno (Funciones de borde): Un entorno de ejecución moderno para JavaScript y TypeScript.

  - Documentos oficiales: [Documentación de Deno](https://deno.land/)
  - Código fuente: [Código fuente de Deno](https://github.com/denoland/deno)
  - Licencia: [MIT](https://github.com/denoland/deno/blob/main/LICENSE.md)
  - Lenguaje: TypeScript / Rust

* postgres-meta(gestión de bases de datos): Una API RESTful para administrar tu Postgres. Recupera tablas, añade roles y ejecuta consultas.

  - Documentos oficiales: [supabase.github.io/postgres-meta](https://supabase.github.io/postgres-meta/)
  - Código fuente: [github.com/subabase/postgres-meta](https://github.com/supabase/postgres-meta)
  - Licencia: [Apache 2.0](https://github.com/supabase/postgres-meta/blob/master/LICENSE)
  - Lenguaje: Node.js / TypeScript

* Supervisor: Un agrupador de conexiones Postgres multiinquilino y nativo de la nube.

  - Documentos oficiales: [Páginas de GitHub de Supavisor](https://supabase.github.io/supavisor/)
  - Código fuente:[supabase/supavisor](https://github.com/supabase/supavisor)
  - Licencia: [Apache 2.0](https://github.com/supabase/supavisor/blob/main/LICENSE)
  - Idioma: Elixir

* Kong (puerta de enlace API): Una puerta de enlace API nativa de la nube, construida sobre NGINX.

  - Documentos oficiales: [docs.konghq.com](https://docs.konghq.com/)
  - Código fuente: [github.com/kong/kong](https://github.com/kong/kong)
  - Licencia: [Apache 2.0](https://github.com/Kong/kong/blob/master/LICENSE)
  - Idioma: Lua

# ¿Qué conceptos de base de datos relacional se deben considerar al usar Supabase?

* Tablas y Columnas:

  - Definición: Las tablas son estructuras que almacenan datos en filas y columnas. Cada columna tiene un tipo de dato específico que define el tipo de información que puede contener.​

  - Prácticas Recomendadas: Al crear tablas, es importante definir claramente los nombres y tipos de datos de las columnas para asegurar la integridad y coherencia de los datos. ​

* Claves Primarias y Foráneas:

  - Clave Primaria (Primary Key): Es una columna o conjunto de columnas que identifica de manera única cada fila en una tabla.​

  - Clave Foránea (Foreign Key): Es una columna que establece una relación entre dos tablas, apuntando a la clave primaria de otra tabla. Esto es fundamental para mantener la integridad referencial y establecer relaciones entre datos. ​

* Relaciones entre Tablas:

  - Uno a Uno (1:1): Cada fila en la tabla A se relaciona con una única fila en la tabla B.​

  - Uno a Muchos (1:N): Una fila en la tabla A puede estar relacionada con múltiples filas en la tabla B.​

  - Muchos a Muchos (N:N): Múltiples filas en la tabla A pueden estar relacionadas con múltiples filas en la tabla B, generalmente gestionadas mediante una tabla intermedia.​

  - Implementación en Supabase: Supabase detecta automáticamente las relaciones basadas en las claves foráneas definidas, facilitando la consulta y gestión de datos relacionados. ​

* Consultas y Joins:

  - Joins: Permiten combinar filas de dos o más tablas basadas en una columna común, esencial para recuperar datos distribuidos en múltiples tablas.​

  - Consultas Anidadas: Supabase permite realizar consultas que incluyen datos relacionados, aprovechando las relaciones definidas para simplificar la recuperación de información compleja. ​

* Índices:

  - Propósito: Mejoran el rendimiento de las consultas al permitir un acceso más rápido a los datos.​

  - Consideraciones: Es importante crear índices en columnas que se utilizan frecuentemente en condiciones de búsqueda o en cláusulas JOIN, pero evitando la sobrecarga de demasiados índices que pueden afectar el rendimiento de las operaciones de escritura.​

* Integridad Referencial y Restricciones:

  - Integridad Referencial: Garantiza que las relaciones entre tablas sean coherentes, por ejemplo, impidiendo la eliminación de una fila que es referenciada por una clave foránea en otra tabla.​

  - Restricciones (Constraints): Incluyen reglas como NOT NULL, UNIQUE y CHECK que aseguran la validez y coherencia de los datos ingresados en las tablas.​

* Normalización:

  - Objetivo: Organizar los datos para reducir la redundancia y mejorar la integridad.​

  - Aplicación: Dividir datos en múltiples tablas relacionadas y eliminar duplicaciones innecesarias, facilitando la actualización y mantenimiento de la base de datos.​

* Extensiones de PostgreSQL:

  - Utilización en Supabase: Supabase permite habilitar extensiones que amplían las funcionalidades de PostgreSQL, como PostGIS para datos geoespaciales o pgcrypto para funciones criptográficas.