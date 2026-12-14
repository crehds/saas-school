# Modelo entidad-relación inicial de SaaS School (E0–E2)

> **Diseño para revisión de Carlos.** Este documento describe entidades, relaciones y restricciones propuestas; no crea tablas ni migraciones. Se actualizaron las decisiones según la revisión del PR #89.

## Diagrama

```mermaid
erDiagram
    SCHOOLS ||--o{ USERS : registra
    SCHOOLS ||--o{ SCHOOL_YEARS : organiza
    USERS ||--o{ USER_ROLES : recibe
    ROLES ||--o{ USER_ROLES : se_asigna
    SCHOOL_YEARS ||--o{ LEVELS : contiene
    LEVELS ||--o{ GRADES : contiene
    GRADES ||--o{ SECTIONS : tiene
    GRADES ||--o{ COURSES : define
    SECTIONS ||--o{ CLASSES : ofrece
    COURSES ||--o{ CLASSES : se_imparte_en
    USERS ||--o{ CLASSES : ensena
    USERS ||--o{ STUDENT_SECTIONS : se_asigna
    SECTIONS ||--o{ STUDENT_SECTIONS : recibe
    SCHOOL_YEARS ||--o{ STUDENT_SECTIONS : registra

    SCHOOLS {
        int id PK
        string code
        string name
    }

    USERS {
        int id PK
        int school_id FK
        string username
        string full_name
        boolean active
    }

    ROLES {
        int id PK
        string name
    }

    USER_ROLES {
        int school_id FK
        int user_id PK,FK
        int role_id PK,FK
    }

    SCHOOL_YEARS {
        int id PK
        int school_id FK
        int year
        boolean is_current
    }

    LEVELS {
        int id PK
        int school_id FK
        int school_year_id FK
        string name
    }

    GRADES {
        int id PK
        int school_id FK
        int level_id FK
        string name
    }

    SECTIONS {
        int id PK
        int school_id FK
        int grade_id FK
        string name
    }

    COURSES {
        int id PK
        int school_id FK
        int grade_id FK
        string name
    }

    CLASSES {
        int id PK
        int school_id FK
        int section_id FK
        int course_id FK
        int teacher_user_id FK
    }

    STUDENT_SECTIONS {
        int id PK
        int school_id FK
        int school_year_id FK
        int section_id FK
        int student_user_id FK
    }
```

## Cómo interpretar el diseño

- **1:N:** un colegio registra muchos usuarios; un grado tiene muchas secciones.
- **N:M mediante tabla intermedia:** un usuario puede tener varios roles y un rol puede estar asignado a muchos usuarios. `USER_ROLES` relaciona `USERS` con `ROLES`; la combinación `(user_id, role_id)` no debe repetirse.
- **Años escolares:** cada colegio tiene sus propios años en `SCHOOL_YEARS`. El campo `is_current` indica el año vigente que marcará el administrador. La regla de que haya a lo sumo un año vigente por colegio se deberá resolver al implementar el modelo.
- **Niveles y grados por año:** los registros de `LEVELS` y `GRADES` se crean nuevamente para cada año escolar. Los grados pertenecen a niveles que ya están asociados a un año escolar; esto evita modificar la estructura de años anteriores.
- **Clase:** un curso definido para un grado se imparte en una sección y tiene un profesor asignado (`teacher_user_id` referencia un usuario con el rol correspondiente).
- **Asignación de alumnos:** `STUDENT_SECTIONS` vincula un alumno, una sección y un año escolar. Una restricción única en `(student_user_id, school_year_id)` garantiza que cada alumno tenga como máximo una sección por año escolar.
- **Multi-tenancy:** todas las entidades propias de un colegio llevan `school_id`; `SCHOOLS` no lo lleva por representar al colegio y `ROLES` es un catálogo global compartido. `USER_ROLES` sí lleva `school_id`. Por legibilidad no se dibujan todas las flechas repetidas desde `SCHOOLS`.
- **Validación de pertenencia:** la aplicación debe comprobar que las referencias (por ejemplo profesor, sección y curso de una clase) correspondan al colegio de la sesión. Toda consulta por identificador debe filtrar también por `school_id`; si el registro no pertenece al colegio autorizado, la aplicación responde **404**. Por decisión del responsable **no se usarán claves foráneas compuestas** para esta validación.

## Claves únicas

Las siguientes restricciones se deben implementar en la base de datos:

| Entidad | Clave única | Qué evita |
| --- | --- | --- |
| `SCHOOL_YEARS` | `(school_id, year)` | Registrar dos veces el mismo año para un colegio. |
| `CLASSES` | `(section_id, course_id)` | Registrar dos veces el mismo curso en la misma sección. |
| `STUDENT_SECTIONS` | `(student_user_id, school_year_id)` | Asignar un alumno a más de una sección en el mismo año. |

La validación de pertenencia al colegio se realiza en la aplicación y no se sustituye por estas claves únicas. La implementación final también debe comprobar la coherencia del año escolar de la sección y del curso.

## Decisiones confirmadas por el responsable (PR #89)

1. **Niveles y grados:** se recrean cada año escolar para preservar los años previos ante cambios de estructura.
2. **Roles:** `ROLES` es global y no tiene `school_id`; `USER_ROLES` sí pertenece a un colegio.
3. **Aislamiento de colegios:** la aplicación filtra las búsquedas por identificador y por `school_id` de la sesión; cuando no coincide, responde 404. No se utilizarán claves foráneas compuestas para esta comprobación.
4. **Año vigente:** `SCHOOL_YEARS.is_current` indica el año escolar elegido por el administrador.
5. **Unicidad:** se documentan las tres restricciones solicitadas arriba.

**Fuera de alcance de esta tarea:** tablas de notas, horarios y avisos; migraciones Sequelize; autenticación y datos reales.
