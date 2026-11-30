# Flow Zapas — Sistema Gestor de Stock, Facturación y Pedidos

Aplicación de escritorio desarrollada en **C# (.NET 8 – Windows Forms)** con **MySQL 8.0+**, diseñada bajo **Clean Architecture** para la gestión interna de comercios polirrubro (zapatillas, bicicletas, perfumes y accesorios).

* **Cátedra:** Metodología de Sistemas II (UTN – Facultad Regional Tucumán)
* **Grupo N.º 6:** Paliza Lautaro, Monteros Ignacio y Peralta Máximo

## Tabla de Contenidos

1. [Requisitos previos](#1-requisitos-previos)
2. [Configuración de la Base de Datos (MySQL)](#2-configuración-de-la-base-de-datos-mysql)
3. [Cómo ejecutar el programa](#3-cómo-ejecutar-el-programa)
4. [Cuentas y Modos de Acceso](#4-cuentas-y-modos-de-acceso)
5. [Guía Rápida de Uso](#5-guía-rápida-de-uso)
6. [Estructura de la Solución (Clean Architecture)](#6-estructura-de-la-solución-clean-architecture)
7. [Solución de problemas frecuentes](#7-solución-de-problemas-frecuentes)

## 1. Requisitos previos

Para compilar y ejecutar el sistema necesitás tener instalado en tu PC:

1. **Visual Studio 2022** con la carga de trabajo *Desarrollo de escritorio de .NET* (SDK .NET 8.0).
2. **MySQL Server 8.0+** (corriendo como servicio de Windows).
3. **MySQL Workbench** (o cualquier cliente MySQL para importar el script `.sql`).

## 2. Configuración de la Base de Datos (MySQL)

Dentro de la carpeta `Database/` vas a encontrar los scripts listos para ejecutar en MySQL Workbench:

### Opción A — Instalación completa con datos de prueba *(Recomendada para empezar)*

1. Abrí **MySQL Workbench** y conectate a tu servidor local.
2. Abrí el archivo `Database/flow_zapas_db_COMPLETA.sql` (o `flow_zapas_db_COMPLETA_v4.sql`).
3. Ejecutalo completo (`Ctrl + Shift + Enter` o ícono del rayo).

**¿Qué carga este script automáticamente?**

* Crea la base `flow_zapas_db` con las **16 tablas del DER**.
* Carga los roles (`DUENO` y `VENDEDOR`), los **12 permisos RBAC** y los medios de pago con tasas/cuotas configurables.
* Crea el cliente genérico **Consumidor Final** (`DNI: 00000000`) + 3 clientes de ejemplo.
* Crea la cuenta inicial de **Administrador (Dueño)** y 2 vendedores de prueba (*Lucas Gómez* y *Sofía Martínez*).
* Carga 3 proveedores, **40 productos de ejemplo** (zapatillas con y sin talle, bicicletas y perfumes árabes), su historial inicial de precios y 3 compras formales con costos reales para probar al instante el cálculo de rentabilidad (CPP).

### Opción B — Instalación limpia *(solo estructura, sin productos de prueba)*

* Ejecutá `Database/flow_zapas_db.sql` en MySQL Workbench.

### Opción C — Actualizar una base de datos existente *(sin perder tus datos)*

* Si ya tenías cargada una versión anterior (`v4`–`v7`), ejecutá únicamente `Database/actualizar_bd_existente_v5.sql` para sumar las tasas de interés/cuotas en `TIPO_PAGO` sin borrar tus productos ni ventas.

## 3. Cómo ejecutar el programa

1. Descomprimí el proyecto y abrí `FlowZapas.sln` en **Visual Studio 2022**.
2. En el **Explorador de soluciones**, verificá que `FlowZapas.WinForms` figure como proyecto de inicio (en negrita). Si no lo está, hacé clic derecho sobre él → **Establecer como proyecto de inicio**.
3. Presioná **F5** (Visual Studio descargará automáticamente el paquete NuGet `MySqlConnector` la primera vez).
4. En la pantalla de inicio de sesión, si tu contraseña o puerto de MySQL local difiere del configurado por defecto, hacé clic en **"Configurar BD"**, ingresá tus datos (`Servidor: localhost`, `Puerto: 3306`, `Base: flow_zapas_db`, `Usuario: root` y tu contraseña), tocá **Probar Conexión** y luego **Guardar**.

## 4. Cuentas y Modos de Acceso

El sistema funciona con una modalidad dual adaptada al trabajo en mostrador compartido:

### A. Dueño / Administrador *(Acceso protegido con contraseña)*

* **Usuario:** `admin`
* **Contraseña:** `Admin123!`

> *Nota: La contraseña se almacena cifrada mediante `PBKDF2-HMAC-SHA256` con sal.*

* **Módulos habilitados:** Acceso total al sistema — *Dashboard*, *VENTA Rápida*, *Pedidos y Ventas*, *Catálogo de Productos* (alta, edición, precios y borrado sin historial), *Clientes*, *Proveedores*, *Compras a Proveedores*, *Reportes Rentabilidad (CPP)*, *Toma de Decisiones*, *Configuración* y *Vendedores y Usuarios*. Además, es el único rol autorizado a cancelar pedidos pagados con devolución y borrar pedidos cancelados sin devolución.

### B. Empleado / Vendedor *(Modo Mostrador sin contraseña)*

* En la pantalla de Login, hacé clic directamente en el botón verde **"Entrar como Vendedor"**.
* **Módulos habilitados:** *Dashboard*, *VENTA Rápida*, *Pedidos y Ventas*, *Catálogo de Productos* (solo consulta) y *Clientes*.
* **Trazabilidad:** En cada venta o pedido, el vendedor debe seleccionarse obligatoriamente en el desplegable **Vendedor responsable**.
* Para agregar nuevos vendedores, entrá como `admin`, abrí **Vendedores y Usuarios**, elegí el rol `VENDEDOR` y cargá únicamente su **Nombre** (no requiere correo ni contraseña).

## 5. Guía Rápida de Uso

### 1. Catálogo de Productos

* Permite cargar zapatillas (con talle y color) o cualquier otro rubro como perfumes o bicicletas dejando `SKU`, `Talle` y `Color` vacíos (son opcionales).
* **Actualización de precios:** Al editar el precio de un producto y presionar *Guardar Producto*, el sistema cierra automáticamente la vigencia anterior y guarda el nuevo precio en `PRODUCTO_H` (podés auditarlo desde *Ver Historial de Precios*).
* **Borrar Producto:** Disponible solo para el Dueño y únicamente si el producto nunca fue usado en una compra ni en una venta.

### 2. Ingreso de Stock (Compras a Proveedores)

* Para mantener la trazabilidad de costos y calcular el **CPP (Costo Promedio Ponderado)**, el stock ingresa desde **Compras a Proveedores → + Nueva Compra**.
* Usá el botón **Buscar en Catálogo...** para elegir productos por nombre, marca o SKU, cargá la cantidad y el costo unitario, y registrá la compra.
* **Stock negativo:** Si vendés un producto antes de cargar su compra, el sistema permite stock negativo para no frenar la caja y regulariza el saldo automáticamente cuando ingreses la compra.

### 3. VENTA Rápida (Mostrador)

1. Seleccioná el **Vendedor responsable**.
2. Dejá tildado **Consumidor Final** (o destildalo para buscar/asignar un cliente registrado).
3. Buscá los productos con el buscador de catálogo y agregalos a la venta.
4. Elegí el **Medio de Pago** (simple en un clic o combinando varios medios). Si el medio tiene recargo (interés de tarjeta/cuotas) o descuento (ej. efectivo), el sistema calcula automáticamente el **Total Final**.
5. Confirmá la venta: se descuenta el stock de forma atómica (`FOR UPDATE`), se registra el cobro y podés generar/abrir el **Comprobante PDF** al instante.

### 4. Pedidos y Ventas

* Permite gestionar pedidos por etapas: `BORRADOR` (no descuenta stock) → `CONFIRMADO` (descuenta stock) → `PAGADO` (cobro total simple o combinado) → emisión de **Comprobante PDF** único.
* Incluye filtro por rango de fechas (*Desde / Hasta*), estado, cliente y vendedor.
* Los pedidos `CANCELADO` que no tengan devolución de dinero pueden eliminarse del historial con el botón **Borrar Cancelado** (solo Dueño).

### 5. Configuración *(Solo Dueño)*

* **Medios de Pago, Intereses y Cuotas:** Agregá o editá medios de pago definiendo su `Recargo %` (positivo para intereses de crédito/débito, negativo para descuentos, `0%` sin recargo).
* **Datos del Local (PDF):** Personalizá el nombre del comercio, dirección, teléfono/Instagram y pie de página que aparecen en los comprobantes PDF.
* **Umbral de Stock Bajo:** Definí a partir de cuántas unidades el sistema dispara alertas en el *Dashboard* y en *Toma de Decisiones*.

### 6. Reportes Rentabilidad (CPP) y Toma de Decisiones *(Solo Dueño)*

* **Reportes Rentabilidad:** Buscador en vivo por nombre/marca/SKU/proveedor, cálculo de CPP y ganancia bruta, ordenamiento ascendente/descendente haciendo clic en cualquier encabezado de columna y exportación a **CSV**.
* **Toma de Decisiones:** Panel gerencial con filtro por fechas y exportación a **CSV** que incluye:
  1. **Ranking de Vendedores:** Ventas, unidades, facturación, ticket promedio y participación.
  2. **Cierre de Caja por Medio de Pago:** Cobros, devoluciones y neto real en caja/banco.
  3. **Alertas de Reposición y Capital Inmovilizado:** Semáforo de stock negativo/bajo y productos sin rotación.
  4. **Comparativa de Proveedores por Producto:** Mejor costo histórico e inflación de costos.

## 6. Estructura de la Solución (Clean Architecture)

```text
FlowZapas/
├── Database/                       # Scripts SQL (instalación completa, limpia y actualizaciones)
├── src/
│   ├── FlowZapas.Domain/           # Entidades, enums, permisos y excepciones de negocio
│   ├── FlowZapas.Application/      # Servicios, casos de uso, interfaces y DTOs
│   ├── FlowZapas.Infrastructure/   # Repositorios MySQL, hash PBKDF2, generador PDF y settings
│   └── FlowZapas.WinForms/         # Interfaz gráfica (Formularios, temas y CompositionRoot)
└── FlowZapas.sln
```

## 7. Solución de problemas frecuentes

* **"No se puede conectar al servidor MySQL":** Verificá en Servicios de Windows (`services.msc`) que el servicio `MySQL80` (o equivalente) esté en ejecución, y revisá el usuario/contraseña desde el botón **Configurar BD** en el Login.
* **Error de columna o tabla desconocida tras actualizar:** Asegurate de haber ejecutado `Database/actualizar_bd_existente_v5.sql` (o haber reinstalado desde `flow_zapas_db_COMPLETA.sql`) en MySQL Workbench.
* **Cierres inesperados:** Las operaciones de stock y dinero corren bajo transacciones **ACID** en MySQL InnoDB (se revierten automáticamente si algo falla). Cualquier error no controlado queda registrado en el archivo `error_log.txt` en la misma carpeta del ejecutable