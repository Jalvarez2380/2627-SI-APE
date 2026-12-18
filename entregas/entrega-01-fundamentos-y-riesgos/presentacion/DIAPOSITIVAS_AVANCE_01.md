---
marp: true
theme: default
paginate: true
size: 16:9
---

# Fundamentos, entorno organizacional y gestión de riesgos

**Universidad Estatal Amazónica · Seguridad Informática (B)**

TecnoSoluciones Ecuador — Caso ficticio

APE · Semana 4 · Entrega 01 · Periodo 2026-2027

---

# Contexto de la organización

- 24 usuarios modelados en cuatro áreas.
- Comercialización de equipos tecnológicos; Guayaquil como ubicación hipotética.
- Tres grupos de servicios: portal de pedidos, base de datos y correo/nube.
- Datos generados para fines académicos.

---

# Método: activos, CID y riesgo

- Análisis documental, sin pruebas.
- CID: confidencialidad, integridad y disponibilidad de 1 a 3.
- Riesgo: probabilidad × impacto (cada dimensión de 1 a 5).
- Tratamiento, responsables y plazos de revisión.

---

# Inventario de activos

- 15 activos de nueve categorías.
- 11 críticos y cuatro altos.
- ACT-03 (base de datos) y ACT-04 (respaldo): C=3, I=3, D=3, total 9.

---

# Arquitectura tecnológica inicial

![w:1050](../evidencias/diagrama_entorno_inicial.png)

---

# Fundamentos y estándares

- **ISO/IEC 27001:2022:** gestión del riesgo y mejora.
- **ISO/IEC 27002:2022:** acceso, respaldos, cifrado y monitoreo.
- **NIST CSF 2.0:** Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar.
- **CIS IG1:** higiene esencial.

---

# Matriz de riesgos 5 × 5

| Nivel | Cantidad | Rango |
|---|---:|---:|
| Crítico | 3 | 16–25 |
| Alto | 11 | 10–15 |
| Moderado | 2 | 5–9 |
| Bajo | 0 | 1–4 |

R-01 = 20; R-02 = 16; R-03 = 16.

---

# R-01: ransomware, prioridad inmediata

- ACT-04: copias de seguridad.
- Respaldo conectado sin restauración verificada.
- P = 4; I = 5; NR = 20 (crítico).
- Riesgo de pérdida de datos y capacidad de recuperación.

---

# Tratamiento y hoja de ruta

| Horizonte | Acciones |
|---|---|
| 0–30 días | Respaldo 3-2-1, copia aislada, MFA, parches, EDR. |
| 1–3 meses | Roles, cifrado, segmentación, UPS y controles financieros. |
| 3–6 meses | Registros, control físico y reevaluación. |

---

# Conclusiones parciales

- Priorizar activos y servicios críticos.
- Mitigar primero el ransomware y el acceso no autorizado.
- Verificar posteriormente la eficacia de los controles en un entorno autorizado.
- El avance se limita al análisis documental.
