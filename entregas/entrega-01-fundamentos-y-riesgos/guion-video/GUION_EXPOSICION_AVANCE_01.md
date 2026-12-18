# Guion cronometrado — Entrega 01

Duración planificada: 6:00. Presentación de diez diapositivas.

## Diapositiva 1 · 00:00–00:30 · Portada

Buenas noches. En este primer avance del componente práctico experimental de Seguridad Informática presentaré el análisis de fundamentos, entorno organizacional y gestión de riesgos. Para ello seleccioné TecnoSoluciones Ecuador, una empresa ficticia de comercialización de equipos tecnológicos. Mi objetivo es identificar los activos más importantes, reconocer las amenazas y establecer una propuesta de tratamiento que permita proteger la información y mantener los servicios.

## Diapositiva 2 · 00:30–01:05 · Contexto

La organización se ubica hipotéticamente en Guayaquil y cuenta con veinticuatro usuarios distribuidos en cuatro áreas: gerencia administrativa, ventas, soporte técnico y servidores. Sus operaciones dependen del portal web de pedidos, de la base de datos que contiene el inventario y los registros de clientes, y de servicios de correo y almacenamiento en la nube. Todos los datos del caso son generados con fines académicos; no representan una empresa real ni su infraestructura.

## Diapositiva 3 · 01:05–01:40 · Método

Para realizar este análisis trabajé de manera documental, sin realizar pruebas sobre sistemas. Primero identifiqué los activos y definí su importancia según la confidencialidad, integridad y disponibilidad. Utilicé una escala del uno al tres para cada dimensión. Después valoré la probabilidad y el impacto de cada escenario de riesgo en una escala del uno al cinco. El producto de ambos valores determina el nivel inherente y permite decidir qué acciones deben atenderse antes.

## Diapositiva 4 · 01:40–02:17 · Inventario

En el inventario se identificaron quince activos agrupados en nueve categorías, como equipos, servidores, bases de datos, aplicaciones web, autenticación, información sensible, redes, dispositivos móviles y nube. La base de datos y sus copias de seguridad obtuvieron un total de nueve puntos en la clasificación CID. Esto se debe a que manejan información que debe protegerse del acceso indebido, de los cambios no autorizados y de cualquier interrupción que impida continuar con las ventas.

## Diapositiva 5 · 02:17–02:52 · Arquitectura

En este diagrama podemos observar la arquitectura inicial del caso. La conexión a Internet ingresa mediante un router con firewall básico. Desde la red local se conectan los usuarios de las diferentes áreas, el punto de acceso inalámbrico y el servidor de aplicaciones. El portal web se comunica con los servicios internos y la base de datos. La copia de seguridad se encuentra conectada al entorno principal. Las líneas discontinuas representan controles que estoy proponiendo, no controles ya implementados.

## Diapositiva 6 · 02:52–03:30 · Estándares

La propuesta se apoya en tres referencias principales. ISO dos mil setecientos uno permite organizar la gestión de seguridad y el tratamiento del riesgo, mientras que ISO dos mil setecientos dos orienta la selección de controles concretos. El marco NIST CSF dos punto cero incorpora gobernar, identificar, proteger, detectar, responder y recuperar. Para una empresa pequeña también considero pertinente el grupo inicial de los controles CIS, que ayuda a establecer medidas básicas de protección según los recursos disponibles.

## Diapositiva 7 · 03:30–04:08 · Matriz

La matriz contiene dieciséis riesgos: tres críticos, once altos y dos moderados. Entre los principales están el ransomware, el robo de credenciales por phishing y el malware relacionado con sistemas sin actualizar. La puntuación utiliza criterios definidos y cada escenario cuenta con una justificación de la probabilidad y el impacto. El riesgo R cero uno obtuvo veinte puntos y es el de mayor prioridad. Los otros dos riesgos críticos obtuvieron dieciséis puntos cada uno, por lo que también requieren atención inmediata.

## Diapositiva 8 · 04:08–04:45 · Riesgo prioritario

El riesgo prioritario es el ransomware sobre las copias de seguridad. En el escenario planteado existe un único respaldo conectado a la red, y no hay una prueba de restauración documentada. Esta situación tiene probabilidad cuatro e impacto cinco. Si el incidente afecta tanto a la base de datos como a su respaldo, el negocio podría perder registros de clientes, pedidos e inventario y dejar de operar. Por eso, no basta con contar con un respaldo si no se puede recuperar la información de forma segura.

## Diapositiva 9 · 04:45–05:25 · Tratamiento

Propongo aplicar la estrategia tres, dos, uno: mantener tres copias de la información, en dos tipos de almacenamiento, y guardar una fuera de las instalaciones. Además, una copia debe estar aislada frente a la propagación del malware y se debe comprobar mensualmente la restauración. Durante los primeros treinta días también se propone habilitar autenticación multifactor, instalar parches y fortalecer la protección de estaciones. A mediano plazo se revisarán roles, segmentación, cifrado y disponibilidad. Finalmente, se mejorará el registro de eventos y se reevaluarán los riesgos.

## Diapositiva 10 · 05:25–06:00 · Conclusiones

Como conclusión parcial, considero que identificar los activos y analizar el riesgo permite orientar los recursos hacia las necesidades más importantes de la organización. En este caso, la prioridad es reducir el impacto de ransomware y prevenir el acceso no autorizado mediante controles físicos y lógicos complementarios. La matriz y los estándares sirven como base para las próximas etapas del proyecto, en las cuales se podrán validar las medidas propuestas en entornos autorizados. Muchas gracias.
