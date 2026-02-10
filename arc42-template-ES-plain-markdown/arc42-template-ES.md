---
date: Enero 2023
title: Plantilla arc42
---

# Acerca de arc42

arc42 es una plantilla de documentación para la arquitectura de sistemas y software, ampliamente utilizada en contextos académicos y profesionales para estructurar y comunicar decisiones arquitectónicas de manera clara y estandarizada.

Autores: Dr. Gernot Starke, Dr. Peter Hruschka y otros contribuyentes.

Revisión de la plantilla: 7.0 ES (basada en AsciiDoc), enero de 2017.

© Este documento utiliza material de la plantilla de arquitectura arc42  
(https://www.arc42.org), creada por el Dr. Peter Hruschka y el Dr. Gernot Starke.

---

# Introducción y Metas {#section-introduction-and-goals}

## Vista de Requerimientos {#_vista_de_requerimientos}

El sistema corresponde a un **ERP empresarial**, enfocado inicialmente en el **Módulo de Compras**, cuyo objetivo es gestionar de manera eficiente el ciclo de adquisición de bienes y servicios.

Requerimientos principales:
- Registro y gestión de proveedores.
- Creación y aprobación de órdenes de compra.
- Control de inventarios asociados a compras.
- Registro de facturas y estados de pago.
- Generación de reportes financieros y operativos.
- Integración con los módulos de Inventario y Contabilidad.

## Metas de Calidad {#_metas_de_calidad}

Las principales metas de calidad del sistema son:
- **Usabilidad:** Interfaz intuitiva y fácil de aprender.
- **Seguridad:** Protección de datos sensibles y control de accesos.
- **Disponibilidad:** Acceso continuo al sistema con mínima interrupción.
- **Escalabilidad:** Capacidad de crecer según el volumen de transacciones.
- **Mantenibilidad:** Código modular y fácil de actualizar.

## Partes interesadas (Stakeholders) {#_partes_interesadas_stakeholders}

| Rol / Nombre            | Contacto                  | Expectativas                                      |
|------------------------|---------------------------|--------------------------------------------------|
| Gerente de Compras     | gerente@empresa.com       | Control y trazabilidad de compras                |
| Contador               | contabilidad@empresa.com  | Información financiera precisa                   |
| Proveedor              | proveedor@correo.com      | Procesos de compra claros y oportunos            |
| Administrador del ERP  | admin@empresa.com         | Estabilidad y seguridad del sistema              |
| Usuario Operativo      | usuario@empresa.com       | Facilidad de uso y rapidez                       |

---

# Restricciones de la Arquitectura {#section-architecture-constraints}

- Uso obligatorio de tecnologías de código abierto.
- Implementación bajo arquitectura cliente-servidor.
- Base de datos relacional.
- Cumplimiento de normativas de protección de datos.
- Compatibilidad con navegadores web modernos.

---

# Alcance y Contexto del Sistema {#section-context-and-scope}

## Contexto de Negocio {#_contexto_de_negocio}

El sistema ERP interactúa con:
- Proveedores externos.
- Área de contabilidad.
- Área de inventarios.
- Gerencia administrativa.

Estas interacciones permiten el flujo completo de información desde la solicitud de compra hasta el pago final.

## Contexto Técnico {#_contexto_técnico}

El sistema se comunica mediante:
- Navegador web (frontend).
- Servidor de aplicaciones.
- Base de datos central.
- Servicios REST para integración con otros sistemas.

---

# Estrategia de solución {#section-solution-strategy}

La solución se basa en una arquitectura modular, utilizando capas bien definidas:
- Presentación.
- Lógica de negocio.
- Persistencia de datos.

Se prioriza la reutilización de componentes y la separación de responsabilidades.

---

# Vista de Bloques {#section-building-block-view}

## Sistema General de Caja Blanca {#_sistema_general_de_caja_blanca}

El sistema ERP se compone de varios módulos interconectados.

**Motivación:**  
Facilitar la gestión empresarial mediante una solución integrada.

**Bloques de construcción contenidos:**  
- Módulo de Compras  
- Módulo de Inventarios  
- Módulo de Contabilidad  
- Módulo de Usuarios  

**Interfases importantes:**  
- API REST interna.
- Interfaz web de usuario.

### Caja Negra: Módulo de Compras {#_caja_negra_1}

Propósito: Gestionar el ciclo completo de compras.  
Interfases: API REST, interfaz web.  
Características de calidad: Alta disponibilidad y seguridad.  
Requerimientos satisfechos: Gestión de proveedores y órdenes.  
Riesgos: Errores en integraciones externas.

### Caja Negra: Módulo de Inventarios {#_caja_negra_2}

Propósito: Controlar entradas y salidas de productos.  
Interfases: API interna.

---

## Nivel 2 {#_nivel_2}

### Caja Blanca: Gestión de Órdenes

Responsable de crear, editar y aprobar órdenes de compra.

### Caja Blanca: Gestión de Proveedores

Encargada del registro y validación de proveedores.

---

## Nivel 3 {#_nivel_3}

### Caja Blanca: Validación de Proveedores

Verifica datos legales y financieros del proveedor.

---

# Vista de Ejecución {#section-runtime-view}

## Escenario de ejecución 1 {#_escenario_de_ejecución_1}

Un usuario crea una orden de compra, el sistema valida los datos, registra la orden y notifica al proveedor.

## Escenario de ejecución 2 {#_escenario_de_ejecución_2}

Se recibe una factura y se actualiza el estado de pago.

---

# Vista de Despliegue {#section-deployment-view}

## Nivel de infraestructura 1 {#_nivel_de_infraestructura_1}

El sistema se despliega en un servidor web con base de datos centralizada.

Motivación: Centralizar la información.  
Características de calidad: Alta disponibilidad.

## Nivel de Infraestructura 2 {#_nivel_de_infraestructura_2}

### Servidor Web

Hospeda la aplicación frontend.

### Servidor de Base de Datos

Almacena la información empresarial.

---

# Conceptos Transversales (Cross-cutting) {#section-concepts}

## Seguridad

Autenticación y autorización por roles.

## Persistencia

Uso de ORM para acceso a datos.

---

# Decisiones de Diseño {#section-design-decisions}

- Uso de arquitectura en capas.
- Separación de lógica de negocio.
- Implementación de API REST.

---

# Requerimientos de Calidad {#section-quality-scenarios}

## Árbol de Calidad {#_árbol_de_calidad}

Calidad → Seguridad, Usabilidad, Rendimiento.

## Escenarios de calidad {#_escenarios_de_calidad}

- El sistema debe responder en menos de 2 segundos.
- Los accesos deben estar protegidos por autenticación.

---

# Riesgos y deuda técnica {#section-technical-risks}

- Dependencia de servicios externos.
- Posible crecimiento de la base de datos sin optimización.

---

# Glosario {#section-glossary}

| Término        | Definición                                           |
|---------------|------------------------------------------------------|
| ERP           | Sistema de planificación de recursos empresariales   |
| API           | Interfaz de programación de aplicaciones             |
| ORM           | Mapeo objeto-relacional                              |
