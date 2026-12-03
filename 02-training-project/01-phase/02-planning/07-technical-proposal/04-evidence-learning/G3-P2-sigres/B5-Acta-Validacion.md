# B5. Acta de Validacion con la Contraparte — SIGRES

| Campo | Registro |
|---|---|
| **Fecha de la reunion** | 2026-12-02 *(anterior a la entrega del 5 de diciembre)* |
| **Medio** | Sesion virtual sincronica + revision en repositorio |
| **Autor de la propuesta** | `josephchurta2009-arch` |
| **Contraparte (distinta del autor)** | `TheKelex` (Rol: Representante del Restaurante / Cliente) |

---

## 1. Sugerencias u objeciones documentadas (4 sugerencias clasificadas)

| # | Sugerencia u objecion recibida | Requisito verificable derivado | Clasificacion | Justificacion | Prioridad | Efecto en costo y plazo |
|---|---|---|---|---|---|---|
| S1 | Solicitud de respaldo de base de datos con menor ventana de perdida ante fallos en jornada diurna | Reducir la ventana de respaldo (RPO) de 24 horas a **<= 12 horas** mediante snapshots programados | **Aceptada** | Protege las ventas del turno de almuerzo antes del cierre nocturno | Alta | Costo: `+$0 COP` (incluido en plan de snapshots). Plazo: `+0 dias` (ajuste de configuracion en T2). |
| S2 | Solicitud de ampliar la capacitacion presencial de 1 a **2 sesiones por cada una de las 3 sedes** | Realizar 6 sesiones presenciales (2 por sede) cubriendo contingencia operativa en caja | **Negociada** | La alta rotacion en salon requiere reforzar el entrenamiento en sitio | Media | Costo: `+$600.000 COP` (capacitacion pasa de $2,4 M a $3,0 M). Plazo: `+1 dia` en T11 (no altera ruta critica si se solapa con T10 final). |
| S3 | Entregar los codigos QR impresos de mesas antes de salir a produccion | Validar impresion y lectura fisica de codigos QR en las 3 sedes durante la fase de pruebas `T10` | **Aceptada** | Evita errores de asociacion mesa-QR el dia de inauguracion | Media | Costo: `+$0 COP`. Plazo: `+0 dias` (se adelanta a semana 7 dentro de T10). |
| S4 | Incluir integracion directa con pasarela de pago bancaria / datafono dentro de esta misma fase y presupuesto | Conectar API bancaria externa para cobro automatico con tarjeta desde el modulo de caja | **Rechazada** | Excede el alcance aprobado en el SRS (fase futura) y requiere certificacion bancaria PCI-DSS que supera el plazo de 40 dias y el tope de $110 M COP | Baja (Fase 2) | Costo evitado: `+$18.000.000 COP` estimados. Plazo evitado: `+20 dias`. |

---

## 2. Ajustes de parametros tecnicos y economicos aplicados (2 ajustes cuantificados)

| # | Parametro modificado | Antes (v1.0) | Despues (v1.1) | Motivo del ajuste | Impacto en costo | Impacto en plazo | Impacto en riesgo |
|---|---|---|---|---|---|---|---|
| 1 | **RPO (Punto objetivo de recuperacion)** | `<= 24 horas` (1 backup diario) | `<= 12 horas` (snapshots cada 12 h) | Sugerencia `S1` aprobada para proteger datos entre turno de almuerzo y cena | `$0 COP` | `0 dias` | Reduce severidad de perdida de datos en `R3` |
| 2 | **Capacitacion presencial en 3 sedes** | `3 sesiones` ($2.400.000 COP) | `6 sesiones` ($3.000.000 COP) | Sugerencia `S2` negociada para mitigar rotacion de meseros | `+$600.000 COP` (Total base pasa a $84.132.000; con IVA 19 % = **$100.117.080 COP**, aun bajo tope de $110 M) | `+0 dias` netos en ruta critica (ejecucion paralela al cierre de T10) | Reduce probabilidad de `R6` (rotacion en capacitacion) de 20 % a 10 % |

---

## 3. Confirmacion por escrito de la contraparte

> *Confirmo que participe en la revision de la propuesta tecnica v1.0, el comparativo de proveedores y el presupuesto SIGRES (Variante C), y que las sugerencias S1 a S4 y los dos ajustes reflejados en la version v1.1 corresponden a lo acordado el 2026-12-02.*
> — **Contraparte:** `TheKelex` (Representante del Restaurante) · Fecha: `2026-12-02`
