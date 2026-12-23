# Soda Candy — Sistema Web Transaccional de Gestión de Pedidos y Ventas

Aplicación Web con Java y Spring Boot · Migración de proyecto academico
Universidad Fidelitas · 
Link oficial del proyecto https://github.com/Michelle670/SodaCandy

---

## Descripción

Soda Candy es una aplicación web transaccional que digitaliza la operación de una soda familiar en Puriscal, San José. El sistema gestiona el menú, la toma de pedidos, la comunicación con cocina y el registro de ventas.

Este es un rediseño personal de un proyecto académico en equipo (desarrollado en
2026). El objetivo es mejorar la arquitectura, la seguridad y aprender a desplegarlo
en la nube

---

## Tecnologías

| Herramienta          | Uso                        |
|----------------------|----------------------------|
| Java 25              | Lenguaje principal         |
| Spring Boot          | Framework backend          |
| VS Code              | IDE de desarrollo          |
| PostgreSQL (Neon)    | Base de datos              |
| Google Cloud Run     | Despliegue en la nube      |
| Git + GitHub         | Control de versiones       |

---

## Equipo Original

| Integrante          | Rama                       |
|---------------------|----------------------------|
| Fauricio Calderon   | feature/ronald-pedidos     |
| Sheilyn Cordoba     | feature/sheilyn-salon      |
| Michelle Guerrero   | feature/michelle-menu      |
| Sofia Loaiza        | feature/sofia-cocina-cobro |

** A continuación se presentan las partes de desarrolladas por cada uno de los integrantes del equipo.

### Módulo MENÚ — Michelle

- **HU-06** · CRUD de Categorías (crear, editar, eliminar; validación de no borrar si tiene productos asociados).
- **HU-07** · CRUD de Productos (nombre, precio no negativo, categoría, disponibilidad).
- **HU-08** · Marcar producto como *Agotado* (cambio dinámico de etiqueta de disponibilidad). 
- **HU-09** · Vista de consulta del menú para el salonero (agrupado por categoría, con precios y disponibilidad).

### Módulo MESAS + EMPLEADOS — Sheilyn

- **HU-02** · Gestión de empleados (crear, editar, desactivar con rol asignado; sin duplicados).
- **HU-11** · Apertura de mesa (LIBRE → OCUPADA e inicialización del pedido en curso).
- **HU-15** · Panel de estado de las mesas en tiempo real (LIBRE / OCUPADA / POR_COBRAR).

### Módulo PEDIDOS — Ronald

- **HU-12** · Agregar ítems al pedido (producto y cantidad) con recálculo del total en vivo.
- **HU-13** · Pedidos tipo `PARA_LLEVAR` (sin mesa, capturando nombre y teléfono).
- **HU-14** · Modificación de ítems antes de enviar a cocina (cambiar cantidades, eliminar líneas y recalcular).
- **HU-16** · Enviar pedido a cocina (cambio de estado a `EN_PREPARACION`).
- **HU-21** · Notas por ítem (campo de texto por línea, con resaltado visual para alergias).

### Módulo COCINA + COBRO — Sofía

- **HU-17** · Tablero de cocina con actualización automática (polling) de pedidos pendientes y sus notas.
- **HU-18** · Marcar pedido como *Listo* (cambio de estado, salida de la cola y registro de hora).
- **HU-19** · Registrar método de pago, cambiar estado a `PAGADO`, liberar la mesa y generar tiquete PDF.
- **HU-20** · Reporte de ventas del día (total vendido y productos más vendidos).

### Transversales (login e idioma)

- **HU-01** · Inicio de sesión con usuario y contraseña según rol.
- **HU-03** · Restricción por rol (cada rol ve solo sus funciones).
- **HU-04** · Cierre de sesión.
- **HU-05** · Cambio de idioma ES/EN (i18n).
- **HU-10** · Menú digital público para el cliente (vista sin login, responsiva).

---