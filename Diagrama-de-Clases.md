# Diagrama de Clases - EstudioNet

##  Vista General

![Diagrama de Clases](https://github.com/Hola-Mundo25/estudionet/blob/main/docs/Diagrama%20de%20Clases.EstudioNet.png)

El Diagrama de Clases representa la estructura orientada a objetos del sistema EstudioNet, mostrando las clases principales, sus atributos, métodos y las relaciones entre ellas.

##  Estructura de Clases

###  Clase Usuario
**Responsabilidad**: Gestionar la información y comportamiento de los usuarios del sistema.

**Atributos**:
- `- id: int` (Identificador único)
- `- nombre: String`
- `- email: String`
- `- password: String` (Almacenada de forma segura)
- `- nivel: String` (Nivel de conocimiento)
- `- intereses: String[]` (Lista de intereses)

**Métodos**:
- `+ registrar(): boolean`
- `+ login(): boolean`
- `+ buscarPorIntereses(): Usuario[]`
- `+ unirseAGrupo(GrupoEstudio): boolean`
- `+ crearGrupo(String, String): GrupoEstudio`
- `+ crearPost(String, String): Post`
- `+ comentar(Post, String): Comentario`

###  Clase Post
**Responsabilidad**: Gestionar las publicaciones creadas por los usuarios.

**Atributos**:
- `- id: int` (Identificador único)
- `- titulo: String`
- `- contenido: String`
- `- fecha: Date`
- `- usuario: Usuario` (Referencia al creador)

**Métodos**:
- `+ crear(): boolean`
- `+ editar(String): boolean`
- `+ eliminar(): boolean`
- `+ buscarPorTitulo(String): Post[]`
- `+ agregarComentario(Comentario): boolean`

###  Clase Comentario
**Responsabilidad**: Gestionar los comentarios asociados a las publicaciones.

**Atributos**:
- `- id: int` (Identificador único)
- `- contenido: String`
- `- fecha: Date`
- `- usuario: Usuario` (Autor del comentario)
- `- post: Post` (Post asociado)

**Métodos**:
- `+ crear(): boolean`
- `+ eliminar(): boolean`
- `+ editar(String): boolean`

###  Clase GrupoEstudio
**Responsabilidad**: Gestionar los grupos de estudio y sus miembros.

**Atributos**:
- `- id: int` (Identificador único)
- `- nombre: String`
- `- descripcion: String`
- `- tipo: String` (Público/Privado)
- `- tema: String`
- `- miembros: Usuario[]` (Lista de miembros)

**Métodos**:
- `+ crear(): boolean`
- `+ agregarMiembro(Usuario): boolean`
- `+ eliminarMiembro(Usuario): boolean`
- `+ eliminar(): boolean`
- `+ buscarPorTema(String): GrupoEstudio[]`
- `+ crearPost(String, String): Post`

##  Relaciones entre Clases

### 1. Asociación Usuario - Post (1 a Muchos)
- **Un Usuario** puede crear **muchos Posts**
- **Un Post** pertenece a **un único Usuario**
- **Cardinalidad**: 1..* (Usuario to Post)

### 2. Asociación Usuario - Comentario (1 a Muchos)
- **Un Usuario** puede escribir **muchos Comentarios**
- **Un Comentario** pertenece a **un único Usuario**
- **Cardinalidad**: 1..* (Usuario to Comentario)

### 3. Asociación Post - Comentario (1 a Muchos)
- **Un Post** puede tener **muchos Comentarios**
- **Un Comentario** pertenece a **un único Post**
- **Cardinalidad**: 1..* (Post to Comentario)

### 4. Asociación Usuario - GrupoEstudio (Muchos a Muchos)
- **Un Usuario** puede pertenecer a **muchos Grupos**
- **Un Grupo** puede tener **muchos Usuarios**
- **Cardinalidad**: *..* (implementado mediante colección)