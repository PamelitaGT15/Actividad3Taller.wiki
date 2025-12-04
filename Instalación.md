# Instalación del Sistema – Agenda Empresarial

Esta página describe cómo instalar el ambiente de desarrollo, ejecutar pruebas manualmente y cómo implementar el Sistema de Agenda Empresarial en un ambiente local.  

También se explican las consideraciones para una futura implementación en la nube (Heroku u otros servicios).

---

## 1. Instalación del Ambiente de Desarrollo

### 1.1 Requisitos Previos

Antes de comenzar, asegúrate de contar con:

- Java Development Kit (JDK) 17 o superior  
- Git instalado  
- IDE recomendado: NetBeans, IntelliJ o Eclipse  
- Terminal / Consola habilitada  

Verificar instalación de Java:

```bash
java -version
javac -version
```

Ambos deben mostrar la versión 17 o superior.

---

### 1.2 Clonar el Repositorio

Ejecutar:

```bash
git clone https://github.com/PamelitaGT15/AgendaEmpresarial.git
cd AgendaEmpresarial
```

Esto descarga el proyecto en tu equipo.

---

### 1.3 Importar al IDE

1. Abrir el IDE de tu preferencia.  
2. Seleccionar **Open Project**.  
3. Elegir la carpeta `AgendaEmpresarial`.  
4. Confirmar que aparezcan los archivos `.java`.  

El proyecto no utiliza Maven ni Gradle, por lo que la estructura es directa y simple.

---

### 1.4 Archivos CSV

El sistema usa dos archivos para almacenar datos:

- `clientes.csv`  
- `proveedores.csv`

Si no existen, **la aplicación los creará automáticamente** al ejecutarse por primera vez.

Se recomienda mantenerlos en la misma carpeta del `.jar`.

---

## 2. Ejecución de Pruebas Manuales

### 2.1 Compilar el Proyecto

```bash
javac *.java
```

### 2.2 Ejecutar la Aplicación

```bash
java AgendaApp
```

Aparecerá el menú principal:

```
=== AGENDA EMPRESARIAL ===
1. Gestionar clientes
2. Gestionar proveedores
0. Salir
Seleccione una opción:
```

---

### 2.3 Pruebas Manuales Recomendadas

#### A) Registro de datos
- Registrar cliente  
- Registrar proveedor  
- Confirmar existencia en los CSV  

#### B) Búsquedas
- Buscar cliente por nombre  
- Buscar proveedor por empresa  

#### C) Edición
- Modificar teléfono, correo, notas  
- Revisar actualización en los CSV  

#### D) Eliminación / Inactivación
- Confirmar eliminaciones  
- Verificar cambios en estado ACTIVO/INACTIVO  

#### E) Persistencia
- Cerrar la app  
- Reabrir  
- Verificar que los datos se cargan correctamente desde los CSV  

---

## 3. Implementación en Producción

### 3.1 Implementación Local (Recomendada)

1. Compilar el proyecto:  
   ```bash
   javac *.java
   ```

2. Generar el archivo JAR:  
   ```bash
   jar cfe AgendaEmpresarial.jar AgendaApp *.class
   ```

3. Asegurarse de que los archivos estén juntos:

```
AgendaEmpresarial.jar  
clientes.csv  
proveedores.csv  
```

4. Ejecutar en consola:

```bash
java -jar AgendaEmpresarial.jar
```

5. Realizar respaldos periódicos de los CSV.

---

## 3.2 Implementación en la Nube (Heroku)

El sistema actual **NO es una aplicación web**, sino una aplicación de consola local con archivos CSV.  
Por lo tanto, **no puede ejecutarse directamente en Heroku**.

Heroku funciona con aplicaciones web (HTTP).  
Para usar Heroku en el futuro se necesitaría:

1. Convertir el sistema a una aplicación web usando Spring Boot.  
2. Sustituir los CSV por una base de datos en la nube (PostgreSQL).  
3. Empaquetar como JAR o WAR con Maven/Gradle.  
4. Implementar la versión web en Heroku, Render, Railway, etc.

> En la versión actual **no es necesario ni requerido** desplegar en la nube para su funcionamiento en la empresa.

---

## 4. Resumen

- El ambiente de desarrollo se instala con **Java, Git e IDE**.  
- La instalación es ligera, sin servidores ni bases de datos externas.  
- Las pruebas manuales se realizan ejecutando el programa y verificando el comportamiento sobre los CSV.  
- La implementación recomendada es **local** en la computadora administrativa.  
- La implementación en la nube (Heroku) se considera solo como una **posible evolución futura** si el sistema se transforma en una aplicación web.


