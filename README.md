# Stock Figuritas 2026 — El León

Panel administrativo interno para registrar ventas y controlar el stock de álbumes y paquetes Panini.

## Configuración inicial
- 20 álbumes a $15.000 cada uno.
- 200 paquetes de figuritas a $2.000 cada uno.
- **El 100% del importe cobrado se considera ganancia**, con costo de mercadería $0.

## Funciones
- Registrar ventas por fecha, cliente/referencia y medio de pago (efectivo, transferencia o mixto).
- Guardar observaciones o referencias de comprobantes.
- Descontar automáticamente las unidades vendidas.
- Consultar recaudación, ganancia, unidades y stock disponible.
- Ajustar existencias y exportar movimientos a CSV.

## Publicación
En GitHub: **Settings → Pages → Deploy from a branch → main → /(root)**.

## Almacenamiento
Esta versión guarda los datos en `localStorage` del navegador. No sincroniza ventas entre distintos dispositivos o usuarios. Para uso simultáneo desde varios teléfonos/PCs será necesario conectar una base de datos compartida.
