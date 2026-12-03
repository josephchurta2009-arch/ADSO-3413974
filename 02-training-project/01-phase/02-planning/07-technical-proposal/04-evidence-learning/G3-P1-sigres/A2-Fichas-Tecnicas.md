# A2. Fichas Tecnicas Diligenciadas — SIGRES (Variante C)

Todas las fichas utilizan el formato definido en [A1-Formato-Ficha-Tecnica.md](./A1-Formato-Ficha-Tecnica.md) y estan ajustadas a la **Variante C** (250 usuarios totales, 60 usuarios concurrentes en pico, 3 sedes, disponibilidad objetivo 99,5 % mensual). Ninguna ficha exige marcas comerciales como requisito.

---

## Ficha 1 · Software Propio (`FT-SW-01`)

| Campo | Contenido |
|---|---|
| **Codigo de ficha** | FT-SW-01 |
| **Nombre del componente** | Sistema Integral de Gestion para Restaurantes (SIGRES) — Plataforma Web, Movil y Menu QR |
| **Categoria** | Software propio (aplicacion multiplataforma) |
| **Descripcion funcional** | Solucion centralizada para toma de pedidos en mesa, envio de comandas en tiempo real a cocina, control de inventario, facturacion, cierre de caja, reportes y menu digital QR sin autenticacion para clientes. |
| **Cantidad y unidad de medida** | 1 sistema multiplataforma desplegado para 3 sedes (250 usuarios registrados). |
| **Compatibilidad e integracion** | Navegadores modernos (Chrome, Firefox, Edge), dispositivos Android/iOS para meseros y clientes QR, impresoras termicas de 80 mm mediante protocolo ESC/POS y API REST sobre HTTPS. |
| **Requisitos de seguridad** | Cifrado de trafico HTTPS (TLS 1.2+), contrasenas con hash seguro (bcrypt), autenticacion por tokens (JWT), control de acceso basado en 5 roles y cumplimiento de Ley 1581 de 2012. |
| **Normas y estandares** | ISO/IEC 25010:2011, Ley 1581 de 2012, Decreto 1074 de 2015, Ley 23 de 1982, Decision Andina 351 de 1993. |
| **Garantia y soporte** | Garantia de correccion de defectos por 12 meses y soporte tecnico en horario operativo (8x7). |
| **Condiciones de operacion** | Conexion a internet estable en cada sede (minimo 20 Mbps simetricos) y acceso a navegador o app movil. |
| **Entregables** | Codigo fuente documentado, manual de usuario por rol, manual tecnico y script de base de datos. |
| **Observaciones** | Disenado bajo arquitectura cliente-servidor de tres capas con base de datos relacional centralizada. |

**Caracteristicas tecnicas medibles (7 caracteristicas):**

| # | Parametro | Valor objetivo | Unidad | Metodo de verificacion |
|---|---|---|---|---|
| 1 | Usuarios totales soportados | >= 250 | Usuarios registrados | Consulta de capacidad en base de datos y prueba de registro masivo |
| 2 | Usuarios concurrentes en pico | >= 60 | Sesiones simultaneas | Prueba de carga con herramienta JMeter o k6 simulando 60 hilos |
| 3 | Tiempo de envio de comanda a cocina | <= 5 | Segundos | Cronometraje desde confirmacion en app movil hasta visualizacion en cocina |
| 4 | Tiempo de respuesta de API REST (p95) | <= 500 | Milisegundos | Medicion de latencia p95 en pruebas de carga sobre endpoints principales |
| 5 | Disponibilidad mensual del servicio | >= 99,5 | Porcentaje (%) | Reporte mensual de monitorizacion de uptime (maximo 3,6 h de caida/mes) |
| 6 | Cobertura de requisitos funcionales | 100 (17 de 17) | Porcentaje (%) | Lista de chequeo y pruebas funcionales contra matriz de trazabilidad |
| 7 | Tiempo de recuperacion ante fallo (RTO) | <= 2 | Horas | Simulacro de restauracion de respaldo en ambiente de pruebas |

---

## Ficha 2 · Servicio en la Nube e Infraestructura Gestionada (`FT-SW-02`)

| Campo | Contenido |
|---|---|
| **Codigo de ficha** | FT-SW-02 |
| **Nombre del componente** | Servicio de Alojamiento en la Nube (Servidor de Aplicaciones + Base de Datos Relacional Gestionada) |
| **Categoria** | Servicio de infraestructura en la nube (IaaS / DBaaS) |
| **Descripcion funcional** | Aloja el backend API REST, el frontend web, el menu QR y la base de datos relacional centralizada para las 3 sedes del restaurante. |
| **Cantidad y unidad de medida** | 1 servidor virtual de aplicaciones + 1 instancia de base de datos relacional gestionada (36 meses de servicio). |
| **Compatibilidad e integracion** | Compatible con contenedores Linux (Ubuntu LTS), motor relacional PostgreSQL 16+ y certificados TLS automaticos. |
| **Requisitos de seguridad** | Firewall de red perimetral, aislamiento privado entre servidor y base de datos, respaldos automaticos diarios cifrados y acceso administrativo por llave SSH. |
| **Normas y estandares** | ISO/IEC 27001:2022 (controles de seguridad en nube) y Ley 1581 de 2012. |
| **Garantia y soporte** | Acuerdo de nivel de servicio (SLA) de disponibilidad >= 99,5 % mensual y soporte tecnico 24/7 del proveedor. |
| **Condiciones de operacion** | Acceso permanente por internet desde las 3 sedes y monitoreo continuo de consumo de CPU, RAM y disco. |
| **Entregables** | Credenciales administrativas, configuracion de backups automaticos y panel de monitoreo de metricas. |
| **Observaciones** | Se evita exigir un proveedor especifico; las especificaciones aplican a cualquier proveedor cloud equivalente. |

**Caracteristicas tecnicas medibles (6 caracteristicas):**

| # | Parametro | Valor objetivo | Unidad | Metodo de verificacion |
|---|---|---|---|---|
| 1 | Capacidad de procesamiento (vCPU) | >= 4 | vCPU dedicados/compartidos | Inspeccion de panel del proveedor y comando `nproc` en servidor |
| 2 | Memoria RAM asignada (App + BD) | >= 8 (App) + 2 (BD) | GB | Verificacion en consola del servicio y comando `free -h` |
| 3 | Almacenamiento SSD NVMe | >= 160 | GB | Verificacion de volumen montado con `df -h` |
| 4 | Transferencia mensual de datos | >= 4 | TB/mes | Reporte de consumo de red en consola del proveedor |
| 5 | Frecuencia de copias de seguridad (RPO) | <= 24 | Horas (respaldo diario) | Verificacion de politica de snapshots automaticos y prueba de restauracion |
| 6 | Disponibilidad garantizada por SLA | >= 99,5 | Porcentaje (%) mensual | Contrato de SLA publicado por el proveedor de nube |

---

## Ficha 3 · Hardware Estacion de Caja e Impresion (`FT-HW-01`)

| Campo | Contenido |
|---|---|
| **Codigo de ficha** | FT-HW-01 |
| **Nombre del componente** | Terminal Punto de Venta (All-in-One) + Impresora Termica de Comandas y Facturas |
| **Categoria** | Hardware e infraestructura en sitio (POS) |
| **Descripcion funcional** | Estacion fija ubicada en el area de caja de cada una de las 3 sedes para operar el modulo web de facturacion, cierre de caja e impresion de tirillas. |
| **Cantidad y unidad de medida** | 3 kits completos (1 terminal POS + 1 impresora termica de 80 mm por cada sede). |
| **Compatibilidad e integracion** | Compatible con navegadores web modernos, conexion USB/Ethernet para impresora termica (estandar ESC/POS) y red Wi-Fi/LAN local. |
| **Requisitos de seguridad** | Sesion de sistema operativo con usuario estandar sin privilegios de instalacion y respaldo electrico mediante UPS en sede. |
| **Normas y estandares** | Estandar de impresion ESC/POS y certificacion electrica RETIE/UL vigente del adaptador. |
| **Garantia y soporte** | Garantia minima de 24 meses en sitio o reposicion por defectos de fabrica. |
| **Condiciones ambientales / de operacion** | Alimentacion 110V AC regulada, temperatura operativa de 10 C a 35 C y conexion LAN/Wi-Fi estable. |
| **Entregables** | Equipos ensamblados, cables de conexion, adaptadores de corriente y certificado de garantia. |
| **Observaciones** | Se dimensiona 1 estacion principal por sede (3 en total para Variante C). |

**Caracteristicas tecnicas medibles (6 caracteristicas):**

| # | Parametro | Valor objetivo | Unidad | Metodo de verificacion |
|---|---|---|---|---|
| 1 | Memoria RAM del terminal | >= 8 | GB | Inspeccion de especificaciones del sistema operativo |
| 2 | Almacenamiento interno | >= 256 | GB SSD | Verificacion de capacidad y tipo de disco en el equipo |
| 3 | Tamano de pantalla tactil/monitor | >= 15 | Pulgadas | Medicion fisica de diagonal de pantalla y ficha del fabricante |
| 4 | Ancho de papel de impresora termica | 80 | Milimetros (mm) | Medicion de bandeja de rollo termico y prueba de impresion |
| 5 | Velocidad de impresion termica | >= 200 | mm/segundo | Prueba de impresion de factura de muestra y ficha tecnica |
| 6 | Conectividad de red | Ethernet 1000 Mbps + Wi-Fi 5/6 | Mbps / estandar | Prueba de enlace en red local de la sede |

---

## Ficha 4 · Hardware Dispositivo Movil para Meseros (`FT-HW-02`)

| Campo | Contenido |
|---|---|
| **Codigo de ficha** | FT-HW-02 |
| **Nombre del componente** | Tableta Movil Operativa para Toma de Pedidos en Salon |
| **Categoria** | Hardware movil |
| **Descripcion funcional** | Dispositivo portatil utilizado por los meseros en las 3 sedes para registrar pedidos en mesa, consultar disponibilidad de platos y recibir notificaciones de cocina. |
| **Cantidad y unidad de medida** | 6 tabletas (2 unidades asignadas por cada una de las 3 sedes). |
| **Compatibilidad e integracion** | Sistema operativo Android 12 o superior (o equivalente) compatible con la aplicacion movil SIGRES y navegadores modernos. |
| **Requisitos de seguridad** | Bloqueo de pantalla por PIN, cifrado de almacenamiento del dispositivo y sesion cerrada automaticamente por inactividad. |
| **Normas y estandares** | Wi-Fi IEEE 802.11ac (Wi-Fi 5) o superior y certificacion de seguridad electrica del cargador. |
| **Garantia y soporte** | Garantia minima de 12 meses por defectos de fabrica y funda protectora antigolpes incluida. |
| **Condiciones ambientales / de operacion** | Operacion continua en salon durante turnos de 8 a 10 horas con cobertura Wi-Fi interna. |
| **Entregables** | 6 tabletas con cargadores, fundas de proteccion y certificado de garantia. |
| **Observaciones** | Cantidad calculada para cubrir 2 meseros simultaneos por sede en horas pico. |

**Caracteristicas tecnicas medibles (6 caracteristicas):**

| # | Parametro | Valor objetivo | Unidad | Metodo de verificacion |
|---|---|---|---|---|
| 1 | Tamano de pantalla | 8 a 10,5 | Pulgadas | Verificacion en ficha tecnica del equipo |
| 2 | Memoria RAM | >= 4 | GB | Inspeccion en ajustes del sistema del dispositivo |
| 3 | Almacenamiento interno | >= 64 | GB | Inspeccion en ajustes de almacenamiento |
| 4 | Capacidad de bateria | >= 6000 | mAh | Ficha del fabricante y prueba de autonomia en turno de 8 horas |
| 5 | Conectividad inalambrica | Wi-Fi doble banda (2.4 / 5 GHz) | GHz | Prueba de conexion a red Wi-Fi de 5 GHz de la sede |
| 6 | Peso maximo operativo | <= 500 | Gramos | Pesaje del dispositivo con funda protectora |
