# B4. Presentacion de la Propuesta Tecnica a la Contraparte — SIGRES

**Formato:** Guion estructurado de **10 diapositivas** (duracion estimada: 10 minutos).

---

## Proposito de negociacion declarado

- **Objetivo:** Lograr la aprobacion tecnica y economica de la propuesta SIGRES para las 3 sedes dentro del presupuesto del primer ano.
- **Posicion ideal:** Aprobacion integral de alcance, plazo de 40 dias habiles y presupuesto Ano 1 de `$99.403.080 COP` (IVA incluido).
- **Posicion minima aceptable:** Aprobacion del core de software + nube ajustando alcance de capacitacion o hardware en etapas, sin bajar de cobertura critica (pedidos, cocina, caja) ni superar el tope de `$110.000.000 COP`.
- **Mejor alternativa a un acuerdo (BATNA):** Implementar inicialmente una fase piloto en 1 sede bajo modalidad SaaS mensual reduciendo la inversion inicial de hardware.

---

## Guion de diapositivas (10 diapositivas)

1. **Diapositiva 1 · Portada y Proposito:** Presentacion de SIGRES para las 3 sedes del restaurante (250 usuarios, 60 concurrentes).
2. **Diapositiva 2 · El Problema del Negocio:** Perdida de comandas en papel, demoras entre salon y cocina, descontrol de inventario y falta de consolidacion de ventas entre sedes.
3. **Diapositiva 3 · Beneficios Clave para el Negocio:** Reduccion de errores en pedidos, comandas en cocina en <= 5 s, control de stock minimo y menu digital QR sin descargar apps.
4. **Diapositiva 4 · Solucion Integral y Arquitectura:** Plataforma web + app movil + QR centralizados en nube DigitalOcean con SLA del 99,5 % mensual.
5. **Diapositiva 5 · Equipamiento por Sede:** 1 Kit POS Caja + Impresora termica 80 mm + 2 Tabletas operativas por cada una de las 3 sedes.
6. **Diapositiva 6 · Cronograma y Hitos (40 dias habiles):** Plan de ejecucion en 11 tareas con ruta critica y entrega gradual por modulos.
7. **Diapositiva 7 · Inversion y Comparativo de Costos:** Costo total Ano 1 de `$99.403.080 COP` (con contingencia del 8,30 % e IVA 19 %), por debajo del tope de `$110.000.000 COP`.
8. **Diapositiva 8 · Gestion de Riesgos y Garantias:** Matriz de riesgos cubierta con reserva y garantia de 12 meses en software / 24 meses en POS.
9. **Diapositiva 9 · Niveles de Servicio (ANS) y Cumplimiento Legal:** Disponibilidad 99,5 %, proteccion de datos Ley 1581 de 2012 y propiedad intelectual.
10. **Diapositiva 10 · Siguientes Pasos:** Firma de acta de validacion, aprobacion de hitos de pago e inicio de la tarea T1.

---

## Objeciones anticipadas y respuestas (4 objeciones)

| # | Objecion esperada de la contraparte | Respuesta preparada con datos de la propuesta |
|---|---|---|
| 1 | *"El costo inicial de hardware mas software parece alto para arrancar de una vez."* | El total del Ano 1 (`$99.403.080 COP` con IVA) incluye ya los 12 equipos para las 3 sedes y esta `$10,59 M` por debajo del presupuesto tope (`$110 M`). Ademas, la nube y licencias se optimizan eligiendo DigitalOcean en lugar de AWS, ahorrando `$7,48 M` a 36 meses. |
| 2 | *"Que pasa si se cae el internet en una sede durante el almuerzo?"* | Esta contemplado en el riesgo `R3` con reserva de contingencia; ademas, el servidor nube mantiene disponibilidad del 99,5 % y proponemos reforzar la capacitacion en protocolos de contingencia operativa para caja. |
| 3 | *"Podemos incluir integracion directa con datafonos bancarios en este mismo precio?"* | No en esta primera entrega, porque la integracion bancaria exige certificaciones PCI-DSS que superan el plazo de 40 dias y el tope presupuestal. Queda documentado como ampliacion de fase futura segun el SRS. |
| 4 | *"Que garantia tenemos de que la informacion de ventas no se pierda?"* | La base de datos gestionada realiza respaldos automaticos diarios cifrados (ajustables a cada 12 horas segun validacion), con un RTO maximo de 2 horas para restauracion completa. |
