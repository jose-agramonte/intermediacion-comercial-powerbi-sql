# Caso de Estudio: Central Café y Cacao — Intermediación Comercial (SQL Server + Power BI)

## Descripción
Caso de estudio desarrollado sobre una base de datos relacional que simula la operación de intermediación comercial de café y cacao en el Perú. El objetivo es analizar la concentración de proveedores (cooperativas), distribución geográfica, certificaciones de calidad y el comportamiento financiero de los pagos de venta para formular recomendaciones operativas y comerciales basadas en datos.

---

## Herramientas y Tecnologías
* **SQL Server:** Diseño de base de datos relacional (15 tablas), creación de vistas analíticas desnormalizadas, funciones escalares/de tabla y procedimientos almacenados.
* **Power BI Desktop:** Conexión a base de datos, modelado sobre vistas analíticas y diseño de reporte ejecutivo de 2 páginas.

---

## Arquitectura y Modelado de Datos
Para optimizar el rendimiento y mantener la limpieza en Power BI, se resolvieron los cruces directamente en SQL Server mediante 3 vistas analíticas desnormalizadas:
* **v_PedidosCompraCooperativas**: Consolida los pedidos de compra con contratos, cooperativas, regiones y certificaciones.
* **v_PagosVentaEmpresas**: Integra los pagos recibidos con los pedidos de venta y empresas compradoras.
* **v_EnvioConductoresVenta**: Relaciona el estado logístico de los envíos con el transporte y conductores asignados.

![Modelo de Datos](Imagenes/modelo_datos.png)

---

## Dashboard Principal
Visualización interactiva de los principales indicadores de abastecimiento (**170 pedidos de compra**) y recaudación (**S/. 371,75 mil en pagos de venta**), con segmentadores dinámicos por certificación, región y empresa:

![Dashboard Principal](Imagenes/dashboard.png)

---

## Resumen Ejecutivo y Recomendaciones
Síntesis de hallazgos clave y acciones estratégicas propuestas a partir del análisis:

![Resumen Ejecutivo](Imagenes/resumen_ejecutivo.png)

### Principales Hallazgos
* **Concentración de proveedores:** 4 de 20 cooperativas (*Aroma Andino, Monte Verde, Esperanza y Andes del Sol*) concentran el **49,4%** de los pedidos de compra.
* **Certificaciones predominantes:** El **81,2%** de los pedidos corresponden a lotes con certificación **Orgánico** o **Fairtrade**.
* **Estacionalidad marcada:** **Junio** concentra el **26,3% (S/. 97,9 mil)** del monto anual recaudado, mientras que **diciembre** registra la mayor caída (S/. 4,7 mil).
* **Cartera diversificada:** Ninguna empresa compradora concentra más del **3%**, lo que reduce el riesgo comercial ante la pérdida de un cliente.
