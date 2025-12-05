# Uso del Sistema – Agenda Empresarial

Esta página sirve como manual de uso para dos tipos de usuarios:  
- **Usuario final**, quien registra y consulta información.  
- **Usuario administrador**, quien se encarga de la gestión de archivos, respaldos y mantenimiento.

El sistema funciona en modo consola y permite gestionar clientes y proveedores de manera sencilla y directa.

---

# 1. Manual para Usuario Final

El usuario final es la persona encargada de registrar, buscar, editar y consultar información dentro de la agenda empresarial.

---

## 1.1 Iniciar el Sistema

### Si se usa el archivo `.jar`:

```bash
java -jar AgendaEmpresarial.jar
```

### Si se ejecuta desde el código fuente:

```bash
java AgendaApp
```

Al iniciar, aparece el menú principal:

```
=== AGENDA EMPRESARIAL ===
1. Gestionar clientes
2. Gestionar proveedores
0. Salir
Seleccione una opción:
```

---

# 1.2 Gestión de Clientes

Al seleccionar **1. Gestionar clientes**, aparece:

```
--- CLIENTES ---
1. Registrar cliente
2. Buscar cliente
3. Editar cliente
4. Eliminar / Inactivar cliente
5. Mostrar todos los clientes
0. Volver al menú principal
```

### Registrar cliente

El sistema pedirá:

```
Nombre:
Empresa:
Teléfono:
Correo:
Notas:
```

Al finalizar:

```
Cliente registrado correctamente.
```

El registro queda guardado en `clientes.csv`.

---

### Buscar cliente

El usuario puede buscar por:

- Nombre  
- Empresa  
- Teléfono  

Ejemplo:

```
Ingrese nombre a buscar: Ana
Resultado encontrado:
Ana López | FríoExpress | 9932459812 | ACTIVO
```

---

### Editar cliente

El sistema muestra los datos actuales y permite modificarlos.  
Si un campo se deja vacío, se mantiene el valor anterior.

---

### Eliminar o inactivar cliente

Siempre se pide confirmación:

```
¿Desea eliminar este cliente? (S/N):
```

Los clientes inactivos siguen almacenados, pero marcados como INACTIVO.

---

### Mostrar todos los clientes

Muestra un listado completo de clientes activos e inactivos.

---

# 1.3 Gestión de Proveedores

Funciona igual que la gestión de clientes:

```
--- PROVEEDORES ---
1. Registrar proveedor
2. Buscar proveedor
3. Editar proveedor
4. Activar / Inactivar proveedor
5. Mostrar todos los proveedores
0. Volver al menú principal
```

---

# 1.4 Reglas Importantes para el Usuario Final

- Ingresar datos claros y correctos.  
- No usar letras en el campo de teléfono.  
- No abrir los archivos CSV mientras se ejecuta el sistema.  
- Revisar que los cambios se guarden correctamente.  
- Evitar modificar los CSV desde Excel (puede alterar el formato).

---

# 2. Manual para Usuario Administrador

El usuario administrador se encarga del entorno donde se ejecuta el sistema, así como de la integridad y respaldo de los datos.

---

## 2.1 Responsabilidades del Administrador

### Realizar respaldos periódicos

Copiar los CSV semanalmente:

```
/Backups
 ├── clientes_backup_2025-12-01.csv
 ├── proveedores_backup_2025-12-01.csv
```

---

### Supervisar el estado de los archivos

- `clientes.csv`  
- `proveedores.csv`  

Ambos deben mantenerse en la misma carpeta que el `.jar`.

---

### Evitar bloqueos de archivos

Si se abre un CSV en Excel mientras el sistema está activo:

- El programa no podrá escribir en el archivo.  
- Puede causar pérdida temporal de datos.

Solución: cerrar Excel o cualquier editor externo.

---

### Restaurar el sistema en caso de error

Si un CSV se corrompe o elimina:

- El programa crea uno nuevo automáticamente al iniciar.  
- El administrador puede reemplazarlo con un respaldo.

---

### Control básico de acceso

El administrador debe definir:

- Qué usuarios pueden ejecutar la aplicación  
- En qué computadoras se instalará  
- Cómo proteger los CSV con datos sensibles  

---

## 2.2 Problemas Comunes y Soluciones

| Problema | Causa | Solución |
|----------|--------|----------|
| No se inicia el sistema | Java no instalado | Instalar JDK 17+ |
| No se guardan cambios | CSV abierto en Excel | Cerrar Excel |
| Datos incompletos o dañados | Edición manual incorrecta | Restaurar un respaldo |
| No aparecen registros | Error de búsqueda | Revisar mayúsculas/tildes |

---

# 3. Consideraciones Finales

- El sistema es intuitivo y de bajo requisito técnico.  
- Los usuarios finales pueden operar la agenda sin conocimientos avanzados.  
- Los administradores deben mantener el orden y respaldos de los CSV.  
- No se requiere conexión a internet ni servidores externos.  

---

# 4. Conclusión

Este manual proporciona las instrucciones necesarias para operar correctamente el Sistema de Agenda Empresarial tanto para usuarios finales como para administradores.  
Permite mantener la información organizada, confiable y siempre disponible para la empresa.

