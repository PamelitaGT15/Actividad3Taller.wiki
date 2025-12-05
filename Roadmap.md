# Roadmap – Evolución Futura del Sistema de Agenda Empresarial

Este Roadmap presenta las mejoras, funcionalidades y requerimientos que se planean implementar en futuras versiones del Sistema de Agenda Empresarial.  
Su propósito es guiar el desarrollo continuo del proyecto y establecer una visión clara para su crecimiento a mediano y largo plazo.

El Roadmap está organizado por fases y prioridades, permitiendo incorporar características de manera estructurada.

---

# 1. Objetivos Generales del Roadmap

- Ampliar las capacidades del sistema.  
- Mejorar la experiencia del usuario final.  
- Preparar la aplicación para una futura migración web.  
- Aumentar la robustez, escalabilidad y seguridad de los datos.  
- Reducir tareas manuales mediante automatización.  

---

# 2. Funcionalidades Futuras (Requerimientos)

A continuación se listan los requerimientos que se consideran para versiones posteriores del proyecto.

---

## 2.1 Funcionalidades de Alta Prioridad

### ✔ Exportación de reportes
- Generar reportes en formatos:  
  - CSV avanzado  
  - PDF  
  - Excel  
- Reportes por rango de fechas, estatus o tipo de registro.

### ✔ Búsqueda avanzada
- Filtros combinados por: nombre, empresa, estatus, notas.  
- Función de búsqueda insensible a mayúsculas, tildes o espacios.

### ✔ Validación de datos mejorada
- Verificar formato de correo.  
- Asegurar que el teléfono tenga solo números.  
- Validar datos obligatorios.

---

## 2.2 Funcionalidades de Mediana Prioridad

### ✔ Historial de cambios (log)
- Registrar:
  - Altas
  - Ediciones
  - Eliminaciones
- Guardar logs en archivo dedicado (log.txt).

### ✔ Sistema de categorías
- Agrupar clientes y proveedores por tipo, giro o zona.  
- Permitir filtrado por categoría dentro del menú.

### ✔ Notas extendidas por registro
- Permitir múltiples notas por cliente o proveedor.  
- Marcar notas importantes o pendientes.

---

## 2.3 Funcionalidades de Baja Prioridad

### ✔ Interfaz gráfica (GUI)
- Migrar poco a poco hacia una interfaz gráfica con JavaFX o Swing.  
- Menús intuitivos, botones y tablas visibles.

### ✔ Soporte para múltiples usuarios
- Configuración de roles:  
  - Administrador  
  - Usuario operativo  
- Control de acceso básico.

### ✔ Respaldo automático
- Guardado automático cada cierto tiempo.  
- Exportación de copias en carpetas de respaldo.

---

# 3. Evolución Tecnológica Futura

Estas mejoras están pensadas para transformar el sistema en una aplicación más robusta y escalable.

---

## 3.1 Migración a Base de Datos

Para versiones superiores se considera reemplazar los CSV por una base de datos:

- SQLite (local)
- MySQL o PostgreSQL (servidor)
- PostgreSQL administrado en la nube (Heroku / Render)

Esto permitirá:

- Mayor velocidad  
- Mejor integridad de datos  
- Consultas complejas  
- Escalabilidad  

---

## 3.2 Conversión a Aplicación Web

Con el tiempo, se podría transformar el programa en una plataforma web:

- Backend en **Spring Boot (Java)**  
- Frontend con HTML / CSS / JS o framework (Angular, React, Vue)  
- API REST para comunicación  
- Despliegue en la nube (Heroku, Railway, Render, AWS)

Esto permitiría:

- Acceso desde varios dispositivos  
- Multiusuario  
- Seguridad avanzada  
- Disponibilidad 24/7  

---

## 3.3 Automatización y Notificaciones

- Enviar recordatorios o notificaciones al correo.  
- Alertas de clientes inactivos o proveedores con problemas.  
- Mensajes automáticos de seguimiento.

---

# 4. Fases del Roadmap

El desarrollo futuro se plantea en fases progresivas:

```
FASE 1 – Mejoras internas y validaciones
FASE 2 – Nuevos módulos funcionales (categorías, reportes)
FASE 3 – Historial de cambios y seguridad básica
FASE 4 – Migración a base de datos
FASE 5 – Interfaz gráfica (GUI)
FASE 6 – Conversión a plataforma web
FASE 7 – Despliegue en la nube con múltiples usuarios
```

---

# 5. Visión a Largo Plazo

El Sistema de Agenda Empresarial evolucionará hacia:

- Una herramienta completa de gestión empresarial.  
- Un sistema web multiusuario con seguridad y escalabilidad.  
- Un módulo de reportes profesional.  
- Un panel administrativo avanzado.  

Para más información puede dar clic en el siguiente enlace: https://github.com/users/PamelitaGT15/projects/1/views/4

---

# 6. Conclusión

Este Roadmap permite visualizar la evolución futura del sistema, organizando las mejoras de manera estratégica y profesional.  
Brinda una ruta clara para continuar construyendo un producto sólido, práctico y capaz de crecer con las necesidades de la empresa.

