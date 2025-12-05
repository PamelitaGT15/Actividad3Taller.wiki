# Guía de Contribución – Agenda Empresarial

Esta guía describe el proceso oficial para contribuir al desarrollo del Sistema de Agenda Empresarial.  
Incluye instrucciones claras para clonar el repositorio, crear nuevas ramas, enviar Pull Requests y completar el flujo de integración con GitHub.

Todas las contribuciones deben seguir este proceso para asegurar orden, claridad y control de versiones adecuado.

---

# 1. Requisitos Previos

Antes de contribuir al proyecto, asegúrate de contar con:

- **Git** instalado  
- **Java 17+**  
- Un **IDE** compatible (NetBeans, IntelliJ, Eclipse)  
- Una cuenta de GitHub con acceso al repositorio  

---

# 2. Clonar el Repositorio

Para obtener una copia local del proyecto, ejecutar en la terminal:

```bash
git clone https://github.com/PamelitaGT15/AgendaEmpresarial.git
cd AgendaEmpresarial
```

Esto descarga todos los archivos y el historial del proyecto.

---

# 3. Crear un Nuevo Branch (Rama)

Todas las contribuciones deben realizarse en una rama nueva, **nunca en la rama principal**.

El repositorio usa dos ramas principales:

- `master` → Código estable (solo versiones finales).  
- `develop` → Rama donde se integran las nuevas funcionalidades antes del lanzamiento.

---

## 3.1 Cambiar a la rama `develop`

```bash
git checkout develop
git pull origin develop
```

Esto asegura que estás trabajando sobre la versión más reciente.

---

## 3.2 Crear una nueva rama

Usar una convención clara:

- `feature/nueva-funcionalidad`
- `fix/correccion-especifica`
- `docs/actualizacion-documentacion`

Ejemplos:

```bash
git checkout -b feature/editar-clientes
```

o

```bash
git checkout -b fix/error-lectura-csv
```

---

# 4. Realizar Cambios y Crear Commits

Después de modificar el código:

### Agregar los cambios:

```bash
git add .
```

### Crear un commit con descripción clara:

```bash
git commit -m "Agrega funcionalidad para editar clientes"
```

Buenas prácticas:
- Mensajes cortos y precisos  
- Un commit por cambio importante  
- No usar mensajes genéricos como “arreglos varios”  

---

# 5. Subir la Rama al Repositorio Remoto

```bash
git push origin feature/editar-clientes
```

Esto crea la rama en GitHub y permite iniciar un Pull Request.

---

# 6. Crear un Pull Request (PR)

En GitHub:

1. Ir a la pestaña **Pull Requests**  
2. Seleccionar **New Pull Request**  
3. Base branch → `develop`  
4. Compare → la rama creada (ej. `feature/editar-clientes`)  
5. Escribir un título claro  
6. Añadir descripción con los cambios realizados  
7. Enviar el Pull Request  

Ejemplo de descripción:

```
Este PR agrega la funcionalidad para editar clientes.
Incluye:
- Validación de nuevos campos
- Actualización del archivo CSV
- Corrección de errores menores
```

---

# 7. Revisión del Pull Request

Una vez enviado el PR:

- El mantenedor revisará los cambios  
- Puede aprobarlo o solicitar modificaciones  
- El contribuyente debe atender comentarios si los hay  

---

# 8. Merge (Integración)

Cuando el PR es aprobado:

- Se realiza **merge a la rama `develop`**, nunca directo a `master`  
- Se elimina la rama feature para mantener limpio el repositorio  

El flujo correcto es:

```
feature → develop → master (solo en versiones finales)
```

---

# 9. Buenas Prácticas de Contribución

- Mantener ramas pequeñas y específicas  
- Hacer commits con frecuencia  
- Seguir la estructura del proyecto  
- Probar los cambios antes de subirlos  
- Mantener el tono profesional en los mensajes  
- Documentar cualquier cambio relevante  

---

# 10. Flujo Visual del Proceso

```
               ┌──────────────┐
               │    master     │ ← Versión estable
               └───────▲──────┘
                       │
              merge (solo versiones finales)
                       │
               ┌───────┴──────┐
               │    develop    │ ← Rama de integración
               └───────▲──────┘
                       │
             Pull Requests revisados
                       │
     ┌─────────────────┴──────────────────┐
     │ feature/editar-clientes            │
     │ fix/error-lectura-csv              │
     │ docs/actualizacion-readme          │
     └────────────────────────────────────┘
```

---

# 11. Conclusión

Seguir esta guía garantiza que el desarrollo del Sistema de Agenda Empresarial sea ordenado, profesional y fácil de mantener.  
Este flujo permite colaborar de forma segura y eficiente sin comprometer la estabilidad del proyecto.

