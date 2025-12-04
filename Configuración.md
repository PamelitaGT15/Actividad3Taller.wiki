# Configuración del Sistema – Agenda Empresarial

Esta página describe la configuración necesaria para que el Sistema de Agenda Empresarial funcione correctamente. Incluye la configuración del producto, los archivos requeridos y las condiciones del entorno donde se ejecutará el sistema.

---

## 1. Configuración del Producto

El sistema no utiliza archivos de configuración complejos como `.properties`, `.env` ni bases de datos externas.  
La única configuración necesaria depende de la correcta ubicación y estructura de los archivos CSV utilizados como almacenamiento local.

### 1.1 Archivos esenciales del sistema

El sistema requiere **dos archivos CSV**, los cuales funcionan como repositorios de datos:

- `clientes.csv`
- `proveedores.csv`

Si estos archivos no existen al ejecutar el programa, **la aplicación los creará automáticamente** con la estructura correspondiente.

---

### 1.2 Estructura interna de los archivos CSV

Ambos archivos comparten el mismo formato en columnas:

```
nombre,empresa,telefono,correo,estatus,notas
```

Ejemplo de `clientes.csv`:

```
Yamín Torres,BLUE INTERNATIONAL,9933310213,toyamin21@gmail.com,ACTIVO,Requiere factura
Ana López,FríoExpress,9932459812,analpz@gmail.com,ACTIVO,
```

Ejemplo de `proveedores.csv`:

```
RefriPro,Tecnologías del Frío,9934678123,contacto@refripro.com,ACTIVO,Proveedor confiable
Suministros del Sur,Refacciones Industriales,9935512876,suministros@gmail.com,INACTIVO,No provee desde 2023
```

---

### 1.3 Ubicación de los archivos

Los archivos **deben estar en la misma carpeta** donde se encuentra el proyecto compilado o el archivo `AgendaEmpresarial.jar`.

Estructura recomendada:

```
/AgendaEmpresarial
 ├── AgendaEmpresarial.jar
 ├── clientes.csv
 └── proveedores.csv
```

Si el usuario elimina accidentalmente uno de los CSV, el sistema lo generará de nuevo al iniciar, aunque vacío.

---

### 1.4 Creación automática de archivos

Al ejecutar el programa:

1. Se verifica si existe `clientes.csv`
2. Se verifica si existe `proveedores.csv`
3. Si falta alguno, se crea automáticamente con su estructura base

Esto permite que el sistema arranque sin errores aun cuando se implemente por primera vez.

---

## 2. Configuración de los Requerimientos

Aunque el sistema es ligero y no requiere servidores ni bases de datos complejas, sí necesita que el entorno cumpla con ciertas condiciones básicas.

---

### 2.1 Requerimientos del entorno

| Requisito | Descripción |
|----------|-------------|
| **Java 17+** | Necesario para compilar y ejecutar los archivos `.java` o el `.jar`. |
| **Permisos de escritura** | Requeridos para crear y modificar los archivos CSV. |
| **Carpeta única del sistema** | Recomendada para organizar los CSV y el JAR. |
| **Terminal / consola** | Para ejecutar comandos como `java` o `javac`. |

No se requieren:

- Servidores web  
- Servidores de aplicaciones  
- Frameworks externos (Spring, Maven, Gradle)  
- Bases de datos SQL  

---

### 2.2 Requerimientos del Usuario Administrador

El usuario administrador debe garantizar:

- Que los archivos CSV no sean abiertos simultáneamente en Excel mientras el sistema está en ejecución (evita bloqueos).  
- Que se realicen respaldos periódicos de los archivos.  
- Que la estructura de columnas de los CSV **no sea alterada manualmente**.  
- Que la carpeta del sistema se mantenga organizada y sin cambios de nombre.  

---

### 2.3 Requisitos para una posible ampliación futura

Si en el futuro se desea convertir el proyecto a una aplicación web o a un sistema más robusto, podrían añadirse:

- Archivo `config.properties` para rutas personalizadas  
- Logs de actividad  
- Integración con MySQL o PostgreSQL  
- Sistema de permisos y usuarios  
- Configuración de entorno (producción/desarrollo)  

En su versión actual, **no es necesario nada de esto**.

---

## 3. Consideraciones Importantes

### 3.1 Seguridad de la información

- Los CSV contienen datos sensibles.  
- No deben subirse a GitHub con información real de clientes o proveedores.  
- Es recomendable mantenerlos solo en dispositivos autorizados.

---

### 3.2 Respaldo recomendado

Crear una carpeta con copias semanales:

```
/Backups
 ├── clientes_backup_2025-12-01.csv
 ├── proveedores_backup_2025-12-01.csv
```

---

### 3.3 Errores comunes a evitar

- Modificar manualmente los encabezados de los CSV.  
- Agregar comas dentro de los campos sin comillas.  
- Abrir los CSV en Excel mientras el sistema está activo.  
- Mover el `.jar` sin mover los CSV.

---

## 4. Resumen

- La configuración del producto se basa únicamente en la correcta ubicación y estructura de los archivos CSV.  
- El entorno requiere Java 17+, permisos de escritura y una carpeta organizada.  
- El administrador debe garantizar respaldos, orden y no modificar manualmente los CSV.  
- No se requieren servidores, bases de datos externas ni frameworks adicionales.  

