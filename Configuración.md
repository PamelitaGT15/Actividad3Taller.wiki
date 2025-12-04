# Configuración del Sistema – Agenda Empresarial

Esta página describe cómo se configuran los componentes internos del Sistema de Agenda Empresarial, incluyendo la estructura de archivos, rutas, parámetros y requerimientos necesarios para que la aplicación funcione correctamente en el entorno de la empresa.

---

## 1. Configuración del Producto

El sistema no utiliza archivos de configuración tradicionales (como `.properties`, `.env` o `yaml`), pero sí requiere dos archivos CSV que funcionan como el repositorio de datos.

Estos archivos se generan automáticamente la primera vez que se ejecuta la aplicación, siempre que no existan en el directorio actual.

### ✔ Archivos esenciales del sistema

| Archivo | Función |
|---------|---------|
| **clientes.csv** | Almacena la información de todos los clientes registrados. |
| **proveedores.csv** | Almacena la información de los proveedores activos e inactivos. |

---

### ✔ 1.1 Estructura interna de los archivos CSV

Ambos archivos utilizan el mismo formato basado en columnas separadas por comas:

