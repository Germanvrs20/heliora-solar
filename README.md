# Heliora · Simulador y cotizador solar

Página web para diseñar y cotizar un sistema solar fotovoltaico en Culiacán, Sinaloa. El caso de estudio es un **aula escolar**.

**Página en vivo:** https://germanvrs20.github.io/heliora-solar/

| | |
|---|---|
| Autor | Germán Valenzuela Ruy Sánchez |
| Matrícula | A01744520 |
| Grupo | 301 |
| Materia | TE1020 · Análisis de Circuitos Eléctricos |
| Empresa | Consultoría para Photon Labs S.A. de C.V. (situación problema) |

## Qué hace

- Inventario de consumo del aula: equipos, potencia y horas de uso, con energía diaria y mensual.
- Dimensionamiento de paneles (catálogo Syscom) con las horas solares pico de Culiacán y arreglo en serie y paralelo.
- Revisión de compatibilidad con un inversor real (voltaje en frío y en calor, corriente y potencia).
- Banco de baterías con su configuración y la autonomía real para la carga crítica.
- Catálogo de componentes con marca, modelo, especificaciones, precio, proveedor, enlace y fecha de consulta (2-dic-2026).
- Análisis económico con tarifa editable (MXN/kWh): ahorro anual, retorno de inversión, TIR, VPN y LCOE.
- Vista técnica con curva I-V, cálculo de conductores (NOM-001-SEDE-2012), diagrama unifilar y balance de energía de 24 h.
- «Del curso al sistema»: ley de Ohm, leyes de Kirchhoff, Thévenin y Norton del panel y máxima transferencia de potencia, con los números del diseño.
- Botón **Generar reporte PDF**: propuesta técnico-comercial en tamaño carta (9 páginas en el caso del aula), con encabezado, folio y número de página, lista para imprimir o guardar como PDF.

## Cómo usarla

Abre la página en vivo, o descarga `index.html` y ábrelo en el navegador. Necesita internet para las fuentes y para la escena 3D (three.js).
