# B7. Propuesta Tecnica Ajustada (Version 1.1) y Control de Cambios — SIGRES

**Documento base:** [B3-Propuesta-Tecnica-v1.0.md](./B3-Propuesta-Tecnica-v1.0.md)
**Acta de origen de cambios:** [B5-Acta-Validacion.md](./B5-Acta-Validacion.md)
**Fecha de emision v1.1:** 2026-12-02

---

## 1. Control de cambios

| Version | Fecha | Autor (GitHub) | Descripcion resumida de cambios |
|---|---|---|---|
| `v1.0` | 2026-12-02 | `josephchurta2009-arch` | Emision inicial de propuesta tecnica (12 secciones), comparativo `B1`, presupuesto `B2` y ANS `B6`. |
| `v1.1` | 2026-12-02 | `josephchurta2009-arch` | Incorporacion de ajustes acordados en el acta `B5`: (1) reduccion de RPO de 24 h a 12 h, (2) ampliacion de capacitacion presencial de 3 a 6 sesiones (+$600.000 COP), (3) adelanto de validacion fisica de QR a la tarea T10, y (4) registro de rechazo tecnico de pasarela bancaria (`S4`). |

---

## 2. Impacto consolidado de la version 1.1 en propuesta, presupuesto y ANS

### A. Ajuste en Especificaciones y ANS (`B6`)
- **RPO:** pasa de `<= 24 horas` (v1.0) a **`<= 12 horas`** mediante dos snapshots diarios (03:00 a. m. y 03:00 p. m.) en PostgreSQL gestionado.

### B. Ajuste en Presupuesto (`B2` -> Resumen v1.1)
- **Capacitacion presencial (3 sedes):** pasa de `$2.400.000 COP` (3 sesiones) a **`$3.000.000 COP`** (6 sesiones: 2 por sede).
- **Subtotal v1.1 (sin contingencia ni IVA):** `$77.732.000 COP`
- **Reserva de contingencia (sin cambio, R1-R4):** `$6.400.000 COP` (8,23 % del subtotal, dentro del rango 5 % a 15 %).
- **Nueva Base Gravable v1.1:** `$84.132.000 COP`
- **IVA (19 %):** `$15.985.080 COP`
- **Nuevo Total Ano 1 v1.1 (con IVA):** **`$100.117.080 COP`** (se mantiene **$9.882.920 COP por debajo** del tope presupuestal de `$110.000.000 COP` de la Variante C).

### C. Ajuste en Cronograma / Alcance (`B3`)
- La validacion fisica de codigos QR impresos se ubica dentro de la tarea **T10** (Pruebas integrales) sin alterar la ruta critica de **40 dias habiles**.
- La solicitud de pasarela bancaria externa (`S4`) queda formalmente rechazada para esta fase y mantenida en la seccion de exclusiones (Fase 2).
