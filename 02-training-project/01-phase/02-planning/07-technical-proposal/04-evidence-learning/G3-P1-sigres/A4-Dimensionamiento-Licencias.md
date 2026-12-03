# A4. Dimensionamiento de Licencias e Inventario de Dependencias — SIGRES (Variante C)

**Parametros de calculo (Variante C):** 250 usuarios totales | 60 usuarios concurrentes | 3 sedes | 4 integrantes de desarrollo | TRM = $4.000 COP/USD.

---

## 1. Dimensionamiento de licencias de componentes (7 componentes)

| # | Componente | Tipo de licencia | Modelo de cobro | Formula / calculo de cantidad (Variante C) | Costo unitario | Costo anual (12 m) COP | Costo 36 meses COP | Obligaciones de cumplimiento |
|---|---|---|---|---|---|---|---|---|
| 1 | **Sistema Operativo Servidor (Ubuntu Server 24.04 LTS)** | Software libre / Open Source (GNU GPLv2 / multiples) | Gratuita (sin costo por nucleo o instancia) | `1 servidor App + 1 entorno staging = 2 instancias` | $0 | $0 | $0 | Si se distribuyeran binarios modificados del kernel, debe mantenerse codigo fuente disponible bajo GPLv2 (no aplica por ser uso interno en servidor). |
| 2 | **Base de Datos Relacional (PostgreSQL 16)** | Open Source permisiva (PostgreSQL License) | Gratuita (sin limite de nucleos ni conexiones) | `1 instancia gestionada (60 conexiones concurrentes)` | $0 | $0 | $0 | Conservar el aviso de copyright en distribuciones; sin restricciones comerciales. *(El alojamiento administrado se costea aparte como servicio nube).* |
| 3 | **Backend API (Node.js 20 LTS + Express)** | Open Source permisiva (MIT License) | Gratuita | `1 entorno de ejecucion en servidor` | $0 | $0 | $0 | Incluir aviso de copyright y texto de licencia MIT en la documentacion de terceros del proyecto. |
| 4 | **Frontend Web / Movil (React 18 / React Native)** | Open Source permisiva (MIT License) | Gratuita | `1 cliente web + 1 cliente QR + 1 app movil` | $0 | $0 | $0 | Mantener avisos de licencia MIT en los paquetes compilados. |
| 5 | **Plataforma de Repositorio y CI/CD (GitHub Team)** | Comercial / SaaS | Suscripcion por usuario nominal (desarrollador) | `4 desarrolladores × $4 USD/mes × $4.000 TRM` | $16.000 COP / usuario / mes | $768.000 | $2.304.000 | Cumplir terminos de servicio comerciales y renovar suscripcion mensual/anual para repositorios privados. |
| 6 | **Suite Ofimatica y Correo Corporativo (Google Workspace Starter)** | Comercial / SaaS | Suscripcion por usuario nominal operativo | `3 sedes × 4 puestos administrativos/caja = 12 cuentas × $6 USD/mes × $4.000 TRM` | $24.000 COP / usuario / mes | $3.456.000 | $10.368.000 | Prohibido compartir una misma cuenta nominal entre multiples empleados; pago recurrente para evitar suspension de cuentas. |
| 7 | **Certificados TLS/HTTPS (Let's Encrypt)** | Abierta / Gratuita (ISRG) | Gratuita (emision automatica) | `1 dominio principal + subdominios por sede (renovacion cada 90 dias)` | $0 | $0 | $0 | Configurar renovacion automatica conforme a limites de tasa del emisor. |

**Subtotal licencias de software (sin infraestructura):**
- **Ano 1 (12 meses):** `$768.000 + $3.456.000 = $4.224.000 COP`
- **Horizonte 36 meses:** `$2.304.000 + $10.368.000 = $12.672.000 COP`

---

## 2. Inventario de dependencias del codigo (6 dependencias)

| # | Dependencia | Uso en SIGRES | Licencia | Compatibilidad con licencia propia | Alerta de cumplimiento |
|---|---|---|---|---|---|
| 1 | `express` | Enrutamiento y API REST en backend | MIT | Compatible | Ninguna; requiere solo mantener aviso de copyright. |
| 2 | `pg` | Conector de Node.js hacia PostgreSQL | MIT | Compatible | Ninguna. |
| 3 | `jsonwebtoken` | Generacion y validacion de tokens de sesion JWT | MIT | Compatible | Ninguna. |
| 4 | `bcryptjs` | Encriptacion (hash) de contrasenas de usuario | MIT | Compatible | Ninguna. |
| 5 | `react` | Construccion de interfaces web y vista QR | MIT | Compatible | Ninguna. |
| 6 | `qrcode` | Generacion de codigos QR unicos por mesa | MIT | Compatible | Ninguna. |

*Conclusion del inventario:* No existen dependencias con copyleft fuerte (como AGPLv3 o GPLv3) dentro del codigo de aplicacion, por lo que no hay obligacion de liberar el codigo fuente de SIGRES ni costo de reemplazo de librerias ($0 COP).

---

## 3. Decision y justificacion de la licencia del software propio (SIGRES)

- **Licencia elegida:** **Licencia Propietaria Comercial (EULA SIGRES por sede)** — modalidad SaaS o licenciamiento por establecimiento (3 sedes habilitadas en Variante C).
- **Justificacion:**
  1. **Proteccion patrimonial (Ley 23 de 1982 y Decision Andina 351 de 1993):** Protege la inversion de desarrollo ($43.700.000 COP) e impide que terceros copien, modifiquen o comercialicen el sistema sin autorizacion.
  2. **Modelo de negocio viable:** Permite cobrar por implementacion o suscripcion por sede, manteniendo control sobre actualizaciones y soporte.
  3. **Compatibilidad total:** Todas las librerias del codigo usan licencia MIT, la cual permite integrarlas dentro de un producto comercial propietario.
