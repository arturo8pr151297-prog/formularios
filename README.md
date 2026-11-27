# Formularios

Aplicación web en Java 17 con Spring Boot.

## Enlaces de ingreso

- [Repositorio en GitHub](https://github.com/arturo8pr151297-prog/formularios)
- [Aplicación local](http://localhost:8080/)

> La aplicación local solo estará disponible mientras el servidor esté iniciado. El proyecto aún no tiene una pantalla ni una ruta de inicio de sesión; el enlace local no representa una página de ingreso.

## Iniciar el proyecto

Desde la carpeta del proyecto, ejecuta en PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

Cuando Spring Boot termine de iniciar, abre [http://localhost:8080/](http://localhost:8080/).

## Base de datos PostgreSQL en Neon

La aplicación usa PostgreSQL. El esquema limpio está en [`src/main/resources/schema.sql`](src/main/resources/schema.sql) y crea las tablas `direccion`, `docente` y `estudiante` sin insertar registros personales. Spring Boot lo ejecuta al iniciar. `CREATE TABLE IF NOT EXISTS` no borra ni modifica tablas que ya existan.

El volcado local `database/formularios_nube.sql` no se sube a Git porque puede contener datos personales.

### Configurar la conexión

1. Copia `.env.example` como `.env` en la carpeta raíz del proyecto.
2. En `.env`, reemplaza `CAMBIAR_POR_LA_NUEVA_CONTRASENA` por la contraseña nueva de Neon. No compartas ni subas `.env` a GitHub.
3. Inicia el proyecto desde PowerShell:

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

Las credenciales se leen desde `.env`; nunca se guardan en el código. `ddl-auto=none` evita que Hibernate altere el esquema. El proyecto aún necesita entidades y repositorios Java para consultar o modificar las tablas.
