# Controles y matriz de riesgos

CID: 1 = bajo, 2 = medio, 3 = alto. Total 3 = bajo; 4-5 = medio; 6-7 = alto; 8-9 = crítico. Probabilidad: 1 rara, 2 poco probable, 3 posible, 4 probable, 5 muy probable. Impacto: 1 mínimo, 2 menor, 3 moderado, 4 grave, 5 severo. NR: 1-4 bajo, 5-9 moderado, 10-15 alto, 16-25 crítico. No se confunde criticidad del activo con nivel del escenario de riesgo.

## Medidas de protección

| ID | Medida | Acción propuesta | ISO 27002 | NIST CSF | Riesgos |
| --- | --- | --- | --- | --- | --- |
| C01 | Acceso físico | Cerradura, visitas y control ambiental | 7.2; 7.5 | PR.AA-06 | R-13, R-16 |
| C02 | Protección de equipos | UPS mantenida e inventario | 7.11; 8.14 | PR.IR-03 | R-08 |
| C03 | Copias de seguridad | 3-2-1 cifrado; prueba mensual | 8.13 | PR.DS-11 | R-01, R-07, R-13 |
| C04 | Antivirus / EDR | Protección centralizada y alertas | 8.7 | PR.PS-05 | R-03 |
| C05 | Actualización | Inventario y parches según criticidad | 8.8 | PR.PS-02 | R-03, R-04 |
| C06 | Contraseñas y MFA | Cuentas únicas y MFA en sistemas críticos | 8.5 | PR.AA-03 | R-02 |
| C07 | Políticas y roles | Menor privilegio, capacitación y doble aprobación | 5.3; 5.18; 6.3 | PR.AA-05; PR.AT-01 | R-02, R-05, R-11, R-12, R-14 |
| C08 | Registro de eventos | Centralizar y revisar alertas | 8.15; 8.16 | PR.PS-04 | R-10, R-15 |
| C09 | Segmentación | Separar invitados, usuarios y servidores | 8.22 | PR.IR-01 | R-09 |
| C10 | Cifrado | Cifrado de móviles, discos y comunicaciones TLS | 8.24 | PR.DS-01; PR.DS-02 | R-04, R-06, R-09 |

## Matriz de riesgo inherente

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Tratamiento | Plazo | Origen |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-01 | ACT-04 | Ransomware | Respaldo único conectado y sin prueba de restauración | 4 | 5 | 20 | Crítico | Mitigar: 3-2-1, copia aislada y pruebas mensuales | 0-30 días | Generado / juicio |
| R-02 | ACT-06 | Phishing y robo de credenciales | Cuentas sin MFA y capacitación irregular | 4 | 4 | 16 | Crítico | Mitigar: MFA, cuentas individuales, verificación de solicitudes | 0-30 días | Generado / juicio |
| R-03 | ACT-01 | Malware / botnet | Parches atrasados y antivirus no centralizado | 4 | 4 | 16 | Crítico | Mitigar: actualización mensual, EDR y bloqueo de software no autorizado | 0-30 días | Generado / juicio |
| R-04 | ACT-05 | Ataques web / inyección | Validación insuficiente de entradas en el modelo | 3 | 5 | 15 | Alto | Mitigar: validación, consultas parametrizadas, HTTPS y revisión en laboratorio | 1-3 meses | Generado / juicio |
| R-05 | ACT-03 | Acceso no autorizado a BD | Privilegios amplios, sin revisión periódica | 3 | 5 | 15 | Alto | Mitigar: roles mínimos, cuentas individuales y auditoría de permisos | 1-3 meses | Generado / juicio |
| R-06 | ACT-09 | Robo o pérdida de móvil | Sin cifrado ni bloqueo administrado | 3 | 4 | 12 | Alto | Mitigar: cifrado, bloqueo y procedimiento de baja | 1-3 meses | Generado / juicio |
| R-07 | ACT-07 | Error humano / borrado | Sin versiones ni recuperación documentada | 3 | 4 | 12 | Alto | Mitigar: historial de versiones, permisos y recuperación de archivos | 1-3 meses | Generado / juicio |
| R-08 | ACT-10 | Falla eléctrica o de red | UPS de autonomía limitada y un enlace principal | 3 | 4 | 12 | Alto | Mitigar: mantenimiento UPS, enlace alternativo y respaldo de configuración | 1-3 meses | Generado / juicio |
| R-09 | ACT-08 | Interceptación Wi-Fi | Invitados y personal sin separación lógica | 3 | 4 | 12 | Alto | Mitigar: WPA2/3, red de invitados aislada y ACL | 1-3 meses | Generado / juicio |
| R-10 | ACT-05 | Bot automatizado / DDoS | Sin límites ni alertas de disponibilidad | 3 | 4 | 12 | Alto | Mitigar: limitación de solicitudes, protección del proveedor y alertas | 1-3 meses | Generado / juicio |
| R-11 | ACT-11 | Mala configuración de nube | Permisos de compartición no revisados | 3 | 4 | 12 | Alto | Mitigar: acceso restringido, revisión de enlaces y permisos | 1-3 meses | Generado / juicio |
| R-12 | ACT-12 | Fraude / ingeniería social / deepfake | Solicitudes de pago sin confirmación independiente | 3 | 4 | 12 | Alto | Mitigar: doble aprobación y confirmar por canal conocido | 1-3 meses | Generado / juicio |
| R-13 | ACT-02 | Incendio o daño físico | Sala sin detector ni protección adicional | 2 | 5 | 10 | Alto | Mitigar: detector, control ambiental y copia externa | 1-3 meses | Generado / juicio |
| R-14 | ACT-13 | Manipulación interna intencional | Sin separación de funciones en registros | 2 | 5 | 10 | Alto | Mitigar: segregación de funciones, aprobaciones y revisión | 1-3 meses | Generado / juicio |
| R-15 | ACT-14 | Incidente no detectado | Registros dispersos sin alertas ni revisión | 3 | 3 | 9 | Moderado | Mitigar: centralizar eventos, retención y revisión semanal | 3-6 meses | Generado / juicio |
| R-16 | ACT-15 | Acceso físico oportunista | Gabinete sin registro de entradas | 2 | 4 | 8 | Moderado | Mitigar: cerradura, registro de visitas e inventario | 3-6 meses | Generado / juicio |

## Justificación individual y correspondencia con estándares

| ID | Justificación P | Justificación I | ISO 27002:2022 | NIST CSF 2.0 |
| --- | --- | --- | --- | --- |
| R-01 | El respaldo permanece expuesto a la misma red. | Pérdida simultánea de datos y recuperación; ventas detenidas. | 8.13; 8.7 | PR.DS-11 |
| R-02 | Correo frecuente y autenticación de un solo factor. | Acceso a cuentas y pedidos; posible fraude. | 8.5; 6.3 | PR.AA-03; PR.AT-01 |
| R-03 | Estaciones conectadas a Internet y parches pendientes. | Interrupción de puestos y posible propagación. | 8.7; 8.8 | PR.PS-02; PR.PS-05 |
| R-04 | El portal es accesible desde Internet. | Alteración o exposición masiva de datos. | 8.26; 8.28 | PR.PS-06 |
| R-05 | Operadores usan permisos superiores a su función. | Afectación de pedidos, clientes e inventario. | 5.18; 8.15 | PR.AA-05 |
| R-06 | Movilidad durante visitas comerciales. | Exposición de mensajes y contactos. | 8.24; 8.1 | PR.DS-01 |
| R-07 | Archivos compartidos se editan a diario. | Retrasos y pérdida de pedidos. | 8.13; 5.18 | PR.DS-11; PR.AA-05 |
| R-08 | Dependencia de servicios sin redundancia. | Caída de conectividad en todas las áreas. | 7.11; 8.14 | PR.IR-03 |
| R-09 | Acceso inalámbrico compartido. | Exposición de tráfico y acceso lateral. | 8.22; 8.24 | PR.IR-01; PR.DS-02 |
| R-10 | Portal público sujeto a tráfico automatizado. | Indisponibilidad temporal para clientes. | 8.6; 8.16 | PR.IR-04; DE.CM-01 |
| R-11 | Colaboración con documentos externos. | Divulgación o modificación de archivos. | 5.23; 5.18 | PR.AA-05 |
| R-12 | Mensajes urgentes llegan al equipo comercial. | Transferencia errónea o pérdida económica. | 6.3; 5.3 | PR.AT-01; PR.AA-05 |
| R-13 | Evento menos frecuente, pero posible. | Destrucción de infraestructura y paro operativo. | 7.5; 8.13 | PR.IR-02; PR.DS-11 |
| R-14 | Acceso limitado a funciones financieras. | Fraude y pérdida de integridad contable. | 5.3; 5.18 | PR.AA-05 |
| R-15 | Varios servicios generan registros locales. | Demora de investigación y contención. | 8.15; 8.16 | PR.PS-04; DE.CM-09 |
| R-16 | Zona interior con acceso ocasional. | Manipulación o daño de equipos. | 7.2 | PR.AA-06 |

## Mapa de calor (P × I)

| P / I | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 5 | — | — | — | — | — |
| 4 | — | — | — | R-02, R-03 | R-01 |
| 3 | — | — | R-15 | R-06, R-07, R-08, R-09, R-10, R-11, R-12 | R-04, R-05 |
| 2 | — | — | — | R-16 | R-13, R-14 |
| 1 | — | — | — | — | — |

## Priorización y tratamiento

Se priorizan R-01 (20), R-02 (16) y R-03 (16) por el nivel crítico y el potencial de propagación o pérdida de operación. R-01 es el primero: el respaldo conectado no es una barrera frente a ransomware que afecta el mismo entorno. Una copia aislada y otra externa, cifradas y con recuperación comprobada, reducen el impacto; EDR y parches reducen la probabilidad. R-02 y R-03 se ejecutan en paralelo con MFA, capacitación y mantenimiento de estaciones por su bajo esfuerzo relativo y capacidad preventiva. Los 11 riesgos altos se programan entre uno y tres meses; los dos moderados reciben seguimiento y tratamiento entre tres y seis meses. Si la evaluación posterior detecta una amenaza activa, cualquier plazo debe adelantarse. La gerencia acepta el tratamiento y Soporte TI ejecuta; se revalora el riesgo residual tras verificar controles.

## Perfiles de atacantes

| Perfil | Conducta posible | Riesgos |
| --- | --- | --- |
| Interno negligente | Borra archivo, abre correo fraudulento o comparte datos sin verificar. | R-02, R-07, R-11 |
| Interno malintencionado | Usa privilegios para alterar registros. | R-05, R-14 |
| Atacante externo | Busca debilidades del portal o servicios expuestos. | R-04, R-09 |
| Ciberdelincuente | Genera fraude o extorsión mediante malware. | R-01, R-12 |
| Bot automatizado | Realiza solicitudes masivas o explota software desactualizado. | R-03, R-10 |
| Competidor desleal | Busca información comercial por engaño o acceso indebido. | R-06, R-11 |
| Actor oportunista | Aprovecha un equipo desatendido o acceso físico. | R-06, R-16 |
