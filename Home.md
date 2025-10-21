* # Wiki de EstudioNet

## Introducción

**EstudioNet** es una plataforma integral que combina una red social educativa con un marketplace de cursos de programación, diseñada para estudiantes de todos los niveles.

**Historia del proyecto**: Inicialmente concebido como una red social tipo foro para estudiantes, el proyecto evolucionó hacia un ecosistema educativo completo que incluye tanto funciones sociales como un marketplace de cursos.

## Evolución del Proyecto

### Fase 1: Red Social Educativa (original)
El proyecto comenzó como una red social tipo foro dedicada exclusivamente a estudiantes y programadores, con el objetivo de:
- Facilitar la resolución colaborativa de dudas académicas
- Permitir compartir posts y comentarios sobre temas de estudio
- Conectar compañeros de estudio según nivel de conocimiento
- Organizar grupos de estudio por materia

-   **[IEEE 830v1](https://github.com/Hola-Mundo25/estudionet/wiki/IEEE-830v1)** - Especificación de Requisitos de Software.
-   **[Diagrama de Clasesv1](https://github.com/Hola-Mundo25/estudionet/blob/main/docs/Diagrama%20de%20Clases/umloriginal.png)** - Modelo conceptual del sistema.
-   **[Diagrama DERv1](https://github.com/Hola-Mundo25/estudionet/blob/main/docs/DER/original.png)** - Modelo Entidad-Relación de la base de datos.
-   **[READMEv1](https://github.com/Hola-Mundo25/estudionet/wiki/READMEv1)** - Documentación principal del proyecto.

### Fase 2: Red Social + Marketplace 
- Un catálogo completo de cursos de programación
- Sistema de transacciones y carrito de compras
- Perfiles de instructores verificados
- Sistema de reseñas y valoraciones
- Manteniendo todas las funcionalidades sociales originales
### Documentacion definitiva del proyecto
-   **[IEEE 830](https://github.com/Hola-Mundo25/estudionet/blob/main/docs/IEEE830.md)** - Especificación de Requisitos de Software.
-   **[Diagrama de Clases](https://github.com/Hola-Mundo25/estudionet/blob/main/documentos/Diagrama%20de%20Clases/umlv3.png.png)** - Modelo conceptual del sistema.
-   **[Diagrama DER](https://github.com/Hola-Mundo25/estudionet/blob/main/documentos/DER/DERv2.png)** - Modelo Entidad-Relación de la base de datos.
-   **[README](https://github.com/Hola-Mundo25/estudionet/blob/main/README.md)** - Documentación principal del proyecto.

## Integrantes
*  - **Lisandro** [Lichyyyy](https://github.com/Lichyyyy)    
* - **Fernando**  [fercazondev](https://github.com/fercazondev)  
* - **Ivo** [konstantinowivo](https://github.com/konstantinowivo) 
* -**Pilar** (https://github.com/LindaInfinita10)
###  Sprints de Hola-Mundo25
- **[Sprint 1](https://github.com/Hola-Mundo25/estudionet/wiki/Sprint-1)**
- **[Sprint 2](https://github.com/Hola-Mundo25/estudionet/wiki/Sprint2)**

# Clonar repositorio
git clone https://github.com/Hola-Mundo25/estudionet.git
cd estudionet/backend

# Instalar dependencias
pip install -r requirements.txt

# Configurar base de datos
mysql -u root -p < ../database/script.sql

# Ejecutar aplicación
python app.py