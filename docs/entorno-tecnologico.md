# Entorno Tecnológico

## 2.1. Tipo de aplicación

El proyecto consistirá en una aplicación web orientada a la organización laboral, la productividad, la autonomía y la inclusión.

Los usuarios podrán acceder a la plataforma mediante un navegador web, sin necesidad de instalar un programa específico. Su interfaz deberá ser adaptable a distintos dispositivos y contemplar criterios de accesibilidad.

## 2.2. Usuarios y permisos

La plataforma contará con tres grupos principales de permisos:

- Trabajadores: podrán consultar y gestionar sus tareas, organizar su trabajo y administrar su disponibilidad.

- Responsables: podrán coordinar equipos, distribuir tareas y supervisar objetivos.

- Administradores: podrán gestionar usuarios, permisos y configuraciones generales.

Los roles no serán excluyentes. Una misma persona podrá desempeñar varias funciones y acumular diferentes permisos según sus responsabilidades.

## 2.3. Tecnologías propuestas

| Componente | Tecnología | Función |
|---|---|---|
| Frontend | TML, CSS y JavaScript | Desarrollo de la interfaz de usuario. |
| Backend | Python con Django | Lógica de negocio, gestión de usuarios y permisos. |
| Base de datos | PostgreSQL | Almacenamiento de usuarios, tareas y demás información. |
| Servidor web | Nginx | Publicación y gestión de las peticiones web. |
| Control de versiones | Git y GitHub | Seguimiento de cambios y colaboración durante el desarrollo |

## 2.4. Herramientas de desarrollo

Para el desarrollo y la documentación del proyecto se utilizarán inicialmente:

- Windows como sistema operativo del entorno de desarrollo.

- Visual Studio Code como editor de código.

- Git para el control de versiones local.

- GitHub para alojar el repositorio.

- MkDocs para generar y publicar la documentación.

## 2.5. Decisiones técnicas iniciales

La arquitectura se basará en una aplicación web con separación entre interfaz, lógica de negocio y almacenamiento de datos.

Se priorizarán la accesibilidad, la flexibilidad de permisos, la protección de la información y la posibilidad de ampliar las funcionalidades sin tener que modificar toda la estructura del sistema.

Las tecnologías propuestas constituyen una elección inicial y podrán revisarse durante las siguientes fases del proyecto.