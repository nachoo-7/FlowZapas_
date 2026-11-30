# Flow Zapas – Sistema Gestor de Stock, Facturación y Pedidos (v8)

**Tecnologías:** C# · .NET 8 · Windows Forms (High-DPI PerMonitorV2) · Clean Architecture · MySQL 8.0+ (MySQL Workbench)  
**Cátedra:** Metodología de Sistemas II (UTN – Facultad Regional Tucumán) · Grupo N.º 6

---

## 1. Base de Datos en MySQL Workbench

- **Si ya tenías la base de la v7 (sin borrar tus datos):** ejecutá `Database/actualizar_bd_existente_v5.sql` (agrega `recargo_porcentaje` a `TIPO_PAGO` y precarga planes de cuotas).
- **Instalación completa desde cero (para compañeros):** ejecutá `Database/flow_zapas_db_COMPLETA.sql` (incluye todo: 16 tablas, `admin` / `Admin123!`, vendedores, 40 productos, 3 proveedores, 3 compras y medios de pago con tasas).

---

## 2. Novedades de esta Versión (v8)

- **Nueva pantalla `Configuración` (Exclusiva Dueño – RF-13):**
  - **Medios de Pago, Intereses y Cuotas:** editá tasas de interés (`+10%`, `+20%`, etc.) para tarjetas/cuotas o descuentos (`-10%`) para efectivo, y agregá nuevos planes de cuotas directamente en `TIPO_PAGO`.
  - **Cálculo automático en caja:** tanto en **VENTA Rápida** como en **Cobrar Pedido** (pagos simples o combinados), el sistema calcula automáticamente el interés/descuento y muestra el total final a cobrar, guardando el importe real en `DETALLE_PAGO` y en el Comprobante PDF.
  - **Datos del Local para PDF y Umbral de Stock Bajo:** personalizá el nombre del local, dirección, contacto, leyenda al pie del PDF y el umbral de stock bajo usado en Dashboard y Toma de Decisiones.
- **Buscador en vivo en `Reportes Rentabilidad`:** filtrá por nombre, marca, SKU o proveedor con actualización instantánea de KPIs y ordenamiento ascendente/descendente.
