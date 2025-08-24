# Diagrama Entidad-Relación (DER) - EstudioNet

##  Vista General

![Diagrama DER](https://github.com/Hola-Mundo25/estudionet/blob/main/docs/DER.png?raw=true)

El Diagrama Entidad-Relación representa la estructura de la base de datos del sistema EstudioNet, definiendo las entidades, sus atributos y las relaciones entre ellas, basado en los requerimientos del sistema.

##  Estructura de la Base de Datos

### Entidades Principales

####  USUARIO
- **idUsuario** (PK): Identificador único del usuario
- **nombre**: Nombre completo del usuario
- **email**: Dirección de correo electrónico (única)
- **contraseña**: Contraseña encriptada
- **nivelConocimiento**: Nivel de conocimiento del usuario

####  POST
- **idPost** (PK): Identificador único de la publicación
- **titulo**: Título de la publicación
- **contenido**: Contenido completo del post
- **fechaCreacion**: Timestamp de creación
- **idUsuario** (FK): Usuario creador del post → USUARIO

####  COMENTARIO
- **idComentario** (PK): Identificador único del comentario
- **contenido**: Texto del comentario
- **fecha**: Timestamp de creación
- **idUsuario** (FK): Usuario que creó el comentario → USUARIO
- **idPost** (FK): Post al que pertenece el comentario → POST

####  GRUPOESTUDIO
- **idGrupo** (PK): Identificador único del grupo
- **nombre**: Nombre del grupo
- **descripcion**: Descripción del propósito del grupo

####  USUARIO_GRUPOESTUDIO (Tabla de Unión M:N)
- **idUsuario** (FK): Usuario miembro del grupo → USUARIO
- **idGrupo** (FK): Grupo al que pertenece el usuario → GRUPOESTUDIO
- **PK compuesta**: (idUsuario, idGrupo)

##  Relaciones del Sistema

### 1. USUARIO → POST (1:N)
- **Un usuario** puede crear **muchos posts**
- **Un post** pertenece a **un único usuario**
- Implementado mediante: `POST.idUsuario` (FK)

### 2. USUARIO → COMENTARIO (1:N)
- **Un usuario** puede escribir **muchos comentarios**
- **Un comentario** pertenece a **un único usuario**
- Implementado mediante: `COMENTARIO.idUsuario` (FK)

### 3. POST → COMENTARIO (1:N)
- **Un post** puede tener **muchos comentarios**
- **Un comentario** pertenece a **un único post**
- Implementado mediante: `COMENTARIO.idPost` (FK)

### 4. USUARIO ↔ GRUPOESTUDIO (M:N)
- **Un usuario** puede pertenecer a **múltiples grupos**
- **Un grupo** puede tener **múltiples usuarios**
- Implementado mediante: **Tabla intermedia USUARIO_GRUPOESTUDIO**
- **PK compuesta**: Garantiza unicidad en la relación

##  Restricciones y Validaciones

### Claves Primarias
- Todas las entidades tienen ID autoincremental como PK
- USUARIO_GRUPOESTUDIO usa PK compuesta para evitar duplicados

### Claves Foráneas
- Integridad referencial garantizada en todas las relaciones
- Restricciones DELETE en cascada para mantener consistencia

### Unicidad
- `email` en USUARIO debe ser único
- PK compuesta en USUARIO_GRUPOESTUDIO evita membresías duplicadas

##  Consideraciones de Diseño

### Normalización
- Estructura en 3ra forma normal para evitar redundancias
- Tablas separadas para entidades principales
- Tabla intermedia para relación muchos-a-muchos

### Escalabilidad
- Diseño preparado para futuras expansiones
- Posibilidad de agregar nuevos atributos sin afectar estructura existente

### Rendimiento
- Índices automáticos en claves primarias
- Índices recomendados en campos de búsqueda frecuente

##  Ejemplos de Consultas

### Obtener todos los posts de un usuario
```sql
SELECT * FROM POST 
WHERE idUsuario = [user_id] 
ORDER BY fechaCreacion DESC;