# Diagrama general inicial

![Modelo académico ficticio](diagrama_entorno_inicial.png)

El diagrama representa una arquitectura hipotética y no corresponde a ninguna red real. Líneas continuas: conexiones modeladas. Líneas discontinuas: controles propuestos (no implementados).

- Gerencia, Ventas, Soporte y Servidores utilizan la LAN; los móviles usan Wi-Fi.
- El portal recibe solicitudes de Internet y accede al servidor de aplicaciones y base de datos.
- El respaldo único conectado es la vulnerabilidad del riesgo R-01.
- El firewall básico constituye una medida existente en el escenario; MFA, segmentación, EDR y respaldo externo aislado son mejoras propuestas.

## Versión editable

El [archivo Graphviz](diagrama_entorno_inicial.dot) contiene el modelo original.

```mermaid
flowchart LR
    internet["Internet / clientes"] --> fw["Router + firewall básico (ACT-10)"]
    internet --> cloud["Correo y nube (ACT-11 / ACT-12)"]
    fw --> web["Portal web / pedidos (ACT-05)"]
    fw --> lan["Switch / LAN (ACT-10)"]
    lan --> wifi["Wi-Fi compartida (ACT-08)"]
    wifi --> mobile["Móviles (ACT-09)"]
    lan --> g["Gerencia (4)"]
    lan --> v["Ventas (15)"]
    lan --> s["Soporte (3)"]
    lan --> o["Servidores (2)"]
    lan --> app["Servidor aplicaciones (ACT-02)"]
    web --> app
    app --> db["BD clientes y stock (ACT-03)"]
    app --> auth["Cuentas y roles (ACT-06)"]
    db --> bk["Respaldo conectado (ACT-04)"]
    propuesta["Controles propuestos: MFA, segmentación, EDR, respaldo externo aislado"] -.-> bk
    propuesta -.-> auth
    propuesta -.-> lan
```
