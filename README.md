# SOLTIX · Ingeniería Solar

Simulador académico TE1020 «De estudiante de ingeniería a consultor en energía solar».

- **Guía para el cliente** recorre consumo, paneles, inversor, respaldo, catálogo, economía y reporte.
- **Vista de ingeniería** muestra las fórmulas y los valores del escenario activo.
- **Imprimir / Guardar PDF** genera la propuesta desde el navegador. Captura la matrícula en el formulario para que aparezca en tu reporte.

## Escenario inicial

Seis cargas de un [aula de referencia](https://germanvrs20.github.io/photon-labs-solar/#ingenieria) suman 4.462 kWh por día y 0.791 kW conectados. Cuatro módulos de 645 W, con 5.81 HSP y desempeño de 0.80, producen 11.99 kWh por día en el modelo. Los precios publicados y las fichas de los tres equipos están vinculados al catálogo y al reporte. El retorno usa la tarifa de ejemplo, los días de uso y los costos registrados. Completa los costos de instalación para cotizar el proyecto completo.

En el arreglo de referencia, Vmp es 177.84 V, Voc nominal es 215.20 V y Voc estimado a 10 °C es 221.66 V. El modelo calcula 14.51 A Imp y 15.21 A Isc. La [matriz Growatt](https://enersolingenieria.com.ar/wp-content/uploads/2024/12/Webinario-Growatt-2024-01-31-Inversores-Off-Grid.pdf#page=30) documenta la comunicación CAN para los equipos seleccionados. El manual del SPF 3000TL LVM-ES especifica una entrada FV de hasta 18 A. Se usa esa revisión para evaluar el arreglo. El [IMPLAN](https://www.implanculiacan.mx/descargas/planes/PDUCPC_2021/01%20DOCUMENTO/____PDUCPC%202021.pdf#page=40) documenta la irradiación horizontal de Culiacán. El [catálogo CONAGUA 2026](https://www.gob.mx/cms/uploads/attachment/file/1065880/CAT_LOGO_POR_GERENCIA_SGIH_2026.pdf#page=161) aporta el costo de referencia del suministro y montaje de la estructura. La instalación eléctrica se registra por separado con su cotización.

[Aplicación en GitHub Pages](https://cristoramosc1.github.io/LandingPage/)
