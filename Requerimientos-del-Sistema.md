# Requerimientos del Sistema – Agenda Empresarial

Esta página describe los requerimientos técnicos necesarios para instalar, ejecutar y mantener el Sistema de Agenda Empresarial desarrollado para Thermo Aire y Refrigeración del Golfo.  
Los requerimientos están organizados en categorías para facilitar su consulta y asegurar una implementación adecuada dentro del entorno operativo de la empresa.

---

## 1. Servidor de Aplicación / Web

El sistema **NO utiliza servidor de aplicación ni servidor web**, ya que está diseñado como una aplicación local basada en consola. Se ejecuta directamente en cualquier equipo con Java.

### ✔ Entorno requerido:
- **Equipo local** (computadora de oficina en Windows, Linux o macOS)
- **No requiere Tomcat, GlassFish, Apache, Nginx ni servidores externos**
- **No requiere navegador para funcionar**
- **No necesita conexión a internet** para operar una vez instalado

---

## 2. Base de Datos

El sistema **no utiliza una base de datos tradicional** como MySQL, SQL Server u Oracle.

### ✔ Mecanismo de almacenamiento:
El almacenamiento se realiza mediante **archivos CSV**, que actúan como una mini base de datos:

- `clientes.csv`
- `proveedores.csv`

### Características del almacenamiento CSV:
- Se crean automáticamente si no existen  
- Son fáciles de respaldar, mover y restaurar  
- No requieren instalación adicional  
- Se leen y escriben usando librerías estándar de Java  
- Permiten operación rápida para agendas de tamaño pequeño y mediano

---

## 3. Paquetes Adicionales

La aplicación utiliza únicamente las librerías estándar del JDK, por lo que **no requiere paquetes externos ni frameworks adicionales**.

### ✔ Paquetes utilizados:
- `java.io`  
  Manejo de archivos: lectura y escritura de CSV.

- `java.util`  
  Colecciones como `List` y `ArrayList`.

- `java.nio.file`  
  Manejo seguro de rutas y verificación de existencia de archivos.

### ❌ No requiere:
- Maven  
- Gradle  
- Spring Boot  
- JavaFX / Swing  
- Bibliotecas de terceros  

Esto hace que el proyecto sea muy ligero y portable.

---

## 4. Versión de Java

Para asegurar compatibilidad y estabilidad se recomienda utilizar:

| Componente | Versión recomendada |
|-----------|----------------------|
| **JDK** | Java 17 LTS |
| **Compilador** | javac 17+ |
| **Ejecución** | java 17+ |
| **IDE recomendado** | NetBeans, IntelliJ o Eclipse |

> Nota: Aunque Java 11 o 21 podrían funcionar, el proyecto fue diseñado y probado en **Java 17**, por lo que es la versión oficial.

---

## 5. Requerimientos del Sistema Operativo

El programa puede ejecutarse en:

- ✔ Windows 10 / 11  
- ✔ Ubuntu / Linux Mint / Debian  
- ✔ macOS (Intel o Apple Silicon con Rosetta)

Requerimientos mínimos:

- 4 GB RAM  
- 300 MB de espacio en disco  
- Permisos para crear y modificar archivos locales  

---

## 6. Requerimientos de Usuario

Para operar correctamente el sistema:

- El usuario debe tener permisos básicos de lectura/escritura en la carpeta donde se ejecuta el programa  
- Se recomienda mantener **un respaldo semanal** de los CSV  
- El equipo de oficina debe contar con **Java instalado**  

---

## 7. Dependencias del Proyecto

Dependencias internas obligatorias para el funcionamiento:

- `AgendaApp.java` (interfaz y flujo principal)
- `Cliente.java` (modelo de clientes)
- `Proveedor.java` (modelo de proveedores)
- `clientes.csv` (base de datos de clientes)
- `proveedores.csv` (base de datos de proveedores)

> Sin estos archivos, la aplicación no puede operar correctamente.

---

## 8. Consideraciones Adicionales

- Si los archivos CSV se eliminan accidentalmente, el sistema los re-crea vacíos al iniciar.  
- No se recomienda abrir los CSV simultáneamente en Excel mientras se ejecuta la aplicación (podría bloquearlos).  
- Los datos sensibles no deben subirse a GitHub, únicamente datos ficticios de prueba.

---

## 🧾 Conclusión

El Sistema de Agenda Empresarial es extremadamente ligero y portable, ya que está diseñado para ejecutarse en cualquier entorno con Java instalado.  
No requiere servidores, bases de datos complejas ni frameworks externos, lo que facilita su adopción por parte de pequeñas empresas con recursos tecnológicos limitados.
