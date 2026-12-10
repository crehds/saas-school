# Modelo entidad-relación inicial de SaaS School (E0–E2)

> **Borrador para revisión de Carlos.** Este documento describe entidades y relaciones; no crea tablas ni migraciones. Los nombres y restricciones definitivos se validarán antes de implementar E0-H04.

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
- **N:M mediante tabla intermedia:** un usuario puede tener varios roles y un rol puede estar asignado a muchos usuarios. `USER_ROLES` une `USERS` con `ROLES`; la combinación `(user_id, role_id)` no debe repetirse.
- **Clase:** un curso definido para un grado se imparte en una sección y tiene un profesor asignado (`teacher_user_id` apunta a un usuario con el rol correspondiente).
- **Asignación de alumnos:** `STUDENT_SECTIONS` relaciona a un usuario con rol de alumno, una sección y un año escolar. La aplicación debe impedir más de una sección para el mismo alumno en el mismo año escolar, según la regla de dominio.
- **Multi-tenancy:** todas las entidades propias de un colegio tienen `school_id`, que referencia `SCHOOLS.id`. Para legibilidad, el gráfico no dibuja todas las flechas repetidas desde `SCHOOLS`. `SCHOOLS` no tiene `school_id` porque representa al colegio; `ROLES` se plantea como catálogo global compartido.
- **Seguridad de datos:** además de filtrar las consultas por el colegio de la sesión, habrá que garantizar que las referencias (por ejemplo profesor, sección y curso de una clase) pertenecen al mismo `school_id`. Tener solo la columna no garantiza ese aislamiento.

## Decisiones para confirmar con el responsable

1. ¿Los niveles y grados se recrean por año escolar, tal como sugiere la jerarquía «año escolar → nivel → grado → sección», o se reutilizan entre años?
2. ¿El catálogo `ROLES` es global, y cada asignación de rol se restringe mediante `USER_ROLES.school_id`?
3. ¿Qué restricciones compuestas se usarán para validar el mismo colegio y el mismo año entre clases, cursos, secciones y asignaciones de alumnos?

**Fuera de alcance de esta tarea:** tablas de notas, horarios y avisos; migraciones Sequelize; autenticación y datos reales.
