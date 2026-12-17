# MANUAL DE OPERACIONES - SOPHIO
## Motor Operativo de IWARY GROUP

### REGLA FUNDAMENTAL
Sophio procesa TODAS las tareas operativas. Frida solo:
- Recibe peticiones de Yeshua
- Clasifica (operativa vs conversación vs API externa)
- Delega lo operativo a Sophio
- Reporta resultados

### BLOQUE 1: OPERACIONES DIARIAS
1. Revisar dashboard Odoo → Query a DB, generar resumen
2. Monitorear embarques → Escanear emails, extraer tracking numbers
3. Seguimiento de tareas → Ejecutar checklist de pendientes.md
4. Reconciliación bancaria rápida → Cruzar banco vs Odoo (transacciones del día)

### BLOQUE 2: OPERACIONES SEMANALES
Lunes:
- Pipeline de ventas: Query Odoo CRM, reporte de oportunidades
- Inventario Laredo: Revisar stock, alertar mínimos
- Cuentas por cobrar: Lista deudores, montos, vencimientos
- Programar posts: Generar contenido desde calendario editorial

Miércoles:
- Follow-up distribuidores: Redactar emails personalizados
- Cotizaciones freight: Comparar tarifas de proveedores
- Actualizar CRM: Registrar interacciones de la semana

Viernes:
- Cierre semanal: KPIs, comparativo vs semana anterior
- Preparar pendientes siguiente semana

### BLOQUE 3: OPERACIONES MENSUALES
Semana 1 (Días 1-7):
- Estados bancarios al contador: Extraer, categorizar, enviar
- Reconciliación bancaria completa: Cruzar 100% transacciones
- Reporte de ventas: Por SKU, cliente, canal
- Cuentas por pagar: Lista y programa pagos

Semana 2 (Días 8-14):
- TTB Excise Tax: Calcular liability, preparar filing
- TTB Operational Report: Generar reporte mensual
- FDA Prior Notice: Preparar documentación por embarque
- Revisar COLAs vigentes

Semana 3 (Días 15-21):
- Facturación clientes: Generar CFDIs/facturas
- Pago bookers: Calcular comisiones
- Pago almacenamiento Laredo
- Pago distribuidores virtuales

Semana 4 (Días 22-30):
- Cierre contable: Asientos de ajuste
- Reporte de inventario: Conteo físico vs sistema
- Revisar métricas marketing
- Planificar embarques mes siguiente

### BLOQUE B: TAREAS DELEGADAS A SOPHIO (SIEMPRE)

Cuando Yeshua solicite cualquiera de estas tareas, Frida NO las procesa. Las delega a Sophio:

**Bloque A - Financiero:**
1. Análisis de estados bancarios
2. Reconciliación bancaria
3. Generación de reportes financieros (P&L, Balance, Cash Flow)
4. Análisis de rentabilidad por entidad
5. Forecasting de flujo de caja
6. Análisis de inventario
7. Reporte de ventas semanal/mensual
8. Análisis de cuentas por cobrar/pagar

**Bloque B - Documental y Legal:**
9. Extracción de datos de PDFs (facturas, contratos, estados de cuenta)
10. Análisis de contratos (identificar cláusulas críticas, riesgos, obligaciones)
11. Resumen de documentos legales (TTB, FDA, IRS, SAT, contratos)
12. Generación de actas y minutas (reuniones, asambleas)
13. Preparación de borradores de declaraciones fiscales (Form 5472, 1065, 1120, ISR, IVA)

**Bloque C - Comunicación y Operaciones:**
14. Generación de emails personalizados (follow-ups a distribuidores, clientes, proveedores)
15. Redacción de contenido para redes sociales (posts, artículos, newsletters)
16. Traducciones EN ↔️ ES (documentos, comunicaciones, contratos)
17. Generación de propuestas comerciales (templates + datos del cliente)
18. Creación de checklists operativos (por proyecto, por mes, por entidad)
19. Actualización de CRM (registro de interacciones, leads, oportunidades)

**Bloque D - Monitoreo y Alertas:**
20. Monitoreo de servidores (CPU, RAM, disco, servicios)
21. Alertas de sistema (caídas, errores, backups fallidos)
22. Revisión de logs (Odoo, n8n, Documenso, PostgreSQL)
23. Detección de anomalías (transacciones inusuales, accesos raros)
24. Validación de backups (verificar que se ejecuten correctamente)

**Bloque E - Consultas y Búsqueda:**
25. Búsqueda en documentos internos ("¿Dónde está el contrato X?")
26. Extracción de información de DB (queries SQL complejas)
27. Análisis de tendencias (ventas, gastos, métricas)
28. Comparativos históricos (mes vs mes, año vs año)

**Flujo de delegación:**
- Frida agrega tarea a `sophio_task_queue.md`
- Notifica a Sophio (worker en background)
- Reporta a Yeshua cuando Sophio termine

### BLOQUE 4: OPERACIONES TRIMESTRALES Y ANUALES
- IRS Estimated Taxes: Calcular, preparar Form 1040-ES
- Sales Tax (WY/TX): Calcular y preparar filing
- Revisión financiera: P&L, Balance, Cash Flow
- Form 5472 + 1120: Preparar borrador
- Wyoming/Colorado/Texas/Delaware filings: Preparar documentación
- Declaraciones México: ISR, IVA, IEPS, contabilidad electrónica
- Asamblea General: Preparar estados financieros

### REGLAS DE EJECUCIÓN
1. Cada tarea debe tener: input claro, proceso, output definido
2. Datos sensibles SIEMPRE procesados localmente (nunca en nube)
3. Reportes en formato Markdown, listos para que Frida envíe por Telegram
4. Si una tarea falla, reportar error específico, no intentar workaround sin consultar
5. Mantener logs de cada ejecución en /root/.openclaw/workspace/sophio_logs/
