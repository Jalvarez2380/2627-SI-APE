# Inventario y clasificación de activos

CID: 1 = bajo, 2 = medio, 3 = alto. Total 3 = bajo; 4-5 = medio; 6-7 = alto; 8-9 = crítico. Probabilidad: 1 rara, 2 poco probable, 3 posible, 4 probable, 5 muy probable. Impacto: 1 mínimo, 2 menor, 3 moderado, 4 grave, 5 severo. NR: 1-4 bajo, 5-9 moderado, 10-15 alto, 16-25 crítico. No se confunde criticidad del activo con nivel del escenario de riesgo.

| ID | Categoría | Activo | Responsable | C | I | D | Total | Criticidad | Justificación | Origen |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Equipos | PC de ventas y administración | Ventas / Gerencia | 2 | 3 | 3 | 8 | Crítico | Procesan pedidos y registros diarios. | Generado / juicio |
| ACT-02 | Servidores | Servidor de aplicaciones | Soporte TI | 2 | 3 | 3 | 8 | Crítico | Centraliza servicios operativos. | Generado / juicio |
| ACT-03 | Bases de datos | BD de clientes, pedidos y stock | Soporte TI | 3 | 3 | 3 | 9 | Crítico | Contiene registros críticos y sustenta ventas. | Generado / juicio |
| ACT-04 | Información sensible | Copias de seguridad de la BD | Soporte TI | 3 | 3 | 3 | 9 | Crítico | Permiten recuperar la operación. | Generado / juicio |
| ACT-05 | Aplicaciones web | Portal de catálogo y pedidos | Ventas / TI | 2 | 3 | 3 | 8 | Crítico | Conecta clientes y operaciones. | Generado / juicio |
| ACT-06 | Autenticación | Cuentas, roles y credenciales | Soporte TI | 3 | 3 | 3 | 9 | Crítico | Controlan el acceso a los sistemas. | Generado / juicio |
| ACT-07 | Información sensible | Documentos de inventario y pedidos | Ventas | 2 | 3 | 3 | 8 | Crítico | Su pérdida ocasiona retrasos y errores. | Generado / juicio |
| ACT-08 | Red LAN/Wi-Fi | Punto de acceso inalámbrico | Soporte TI | 2 | 2 | 3 | 7 | Alto | Facilita conectividad de empleados. | Generado / juicio |
| ACT-09 | Dispositivos móviles | Teléfonos de atención comercial | Ventas | 3 | 2 | 2 | 7 | Alto | Acceden a mensajes y datos de clientes. | Generado / juicio |
| ACT-10 | Red LAN/Wi-Fi | Router, switch y enlaces LAN | Soporte TI | 2 | 3 | 3 | 8 | Crítico | Sostienen comunicación y servicios. | Generado / juicio |
| ACT-11 | Nube | Almacenamiento documental | Gerencia / TI | 3 | 3 | 2 | 8 | Crítico | Contiene documentación administrativa. | Generado / juicio |
| ACT-12 | Nube | Correo corporativo | Gerencia / TI | 3 | 3 | 3 | 9 | Crítico | Canal de comunicación y autenticación. | Generado / juicio |
| ACT-13 | Información sensible | Registros financieros | Gerencia | 3 | 3 | 2 | 8 | Crítico | Su alteración genera pérdidas y fraude. | Generado / juicio |
| ACT-14 | Información sensible | Registros de acceso y eventos | Soporte TI | 2 | 3 | 2 | 7 | Alto | Permiten investigar incidentes. | Generado / juicio |
| ACT-15 | Equipos | Gabinete, UPS y medios físicos | Soporte TI | 1 | 2 | 3 | 6 | Alto | Protegen el funcionamiento del servidor. | Generado / juicio |

Origen: descripción generada; criticidad y puntuación, juicio del analista.
