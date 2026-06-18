# Sistema de Gestión y Validación de Resoluciones Académicas

## Descripción General

Este proyecto corresponde al backend del **Sistema de Gestión y Validación de Resoluciones Académicas**, una aplicación web destinada a centralizar la gestión de información institucional dentro de una institución educativa.

La plataforma permite administrar:

- Noticias institucionales
- Resoluciones académicas
- Comentarios de usuarios
- Gestión de usuarios y roles
- Autenticación y autorización
- Validación de información

Su objetivo principal es mejorar la transparencia, la organización y la participación de la comunidad educativa.

---

## Tecnologías Utilizadas

| Tecnología | Versión |
|------------|----------|
| Java | 17 |
| Spring Boot | 3.5.14 |
| Maven | Última estable |
| MySQL | 8+ |
| Spring Data JPA | Incluido |
| Lombok | Incluido |
| Validation | Incluido |
| DevTools | Incluido |

---

## Integrantes

- Mayra Moyano
- Juan Larcher
- Tiago Nicolitsis

---

## Recursos y Repositorios

Toda la documentación, código fuente y material relacionado con el proyecto se encuentra distribuido en los siguientes recursos.

### Repositorio Principal de Documentación

Contiene la documentación general del proyecto, incluyendo análisis, requisitos, diagramas UML, modelo entidad-relación, casos de uso, reglas de negocio y documentación funcional.

🔗 https://github.com/juanetee07/SistemaDeGestionYValidacion

### Documentación del Proyecto

Espacio colaborativo donde se almacenan entregables, diagramas, documentación de análisis, planificación y material de apoyo para el desarrollo.

🔗 https://drive.google.com/drive/folders/1yVQ3Deye0pFSO-RJy3KsgJKkcko_ohHu?usp=drive_link

### Frontend

Aplicación cliente desarrollada con React, encargada de la interfaz de usuario y la experiencia de navegación dentro del sistema.

🔗 https://github.com/MayraMoy/Frontend_Informate_UPC

### Backend

API REST desarrollada con Java 17, Spring Boot y MySQL, responsable de la lógica de negocio, seguridad, persistencia y gestión de la información institucional.

🔗 https://github.com/juanetee07/BackendForoUPC

---

## Estado del Proyecto

🚧 Proyecto actualmente en desarrollo.

### Funcionalidades implementadas

- Estructura base del proyecto.
- Persistencia mediante Spring Data JPA.
- Gestión de usuarios y roles.
- Gestión de noticias institucionales.
- Gestión de resoluciones académicas.
- Control de permisos por rol.

### Próximas funcionalidades

- Implementación de autenticación JWT.
- Auditoría avanzada.
- Historial de versiones.
- Gestión avanzada de archivos adjuntos.
- Sistema de notificaciones.
- Dashboard administrativo.
- Métricas e indicadores institucionales.

---

## Metodología de Trabajo

El proyecto se desarrolla utilizando **Git Flow** como estrategia de trabajo colaborativo.

### Estructura de ramas

```text
main
│
└── develop
      ├── feature/resoluciones
      ├── feature/noticias
      ├── feature/usuarios
      └── feature/comentarios