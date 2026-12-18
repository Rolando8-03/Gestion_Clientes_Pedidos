# Gestión de clientes y pedidos

**Asignatura:** Programación de Aplicaciones de Escritorio

Aplicación JavaFX con Hibernate para registrar clientes y pedidos. Genera un PDF de pedidos mediante la plantilla JasperReports del repositorio.

## Ejecutar

Requiere JDK 21, PostgreSQL y Maven. Usa `mvnw.cmd` en Windows o `./mvnw` en Linux y macOS.

Prepara la base con los scripts `sql/00_crear_base.sql`, `sql/01_esquema.sql` y, si necesitas registros de prueba, `sql/02_datos_ejemplo.sql`. Consulta la [entrega del curso](docs/entrega_original.md) para los parámetros de conexión y el script de pruebas. Después ejecuta `./mvnw javafx:run` o `mvnw.cmd javafx:run` en Windows.
