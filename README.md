# AFMSYSTEM FRP 3.16.5

Planificación de recursos financieros (FRP) para empresas, entidades públicas y bancos, con contabilidad multi-ejercicio, nóminas, impuestos, presupuestos, activos, informes oficiales y copias de seguridad.

- **Escritorio**: Windows (instalador de 64 bits).
- **Móvil**: Android 8 o superior (APK).
- **Idiomas**: español, francés, inglés, portugués y chino.
- **Planes contables**: SYSCOHADA revisado (OHADA), SYCEBNL, PGC español y COBAC, según el país de la entidad.

## Requisitos y verificación

Comprueba la firma del instalador antes de ejecutarlo:

```powershell
Get-FileHash .\AFMSYSTEM-FRP-Setup-3.16.5.exe -Algorithm SHA256
```

| Fichero | Tamaño | SHA-256 |
|---|---|---|
| AFMSYSTEM-FRP-Setup-3.16.5.exe | 850.997.548 bytes | CDE2EC884575A89E8830657D03921C0D74F45284E8C3028BDE5703670FBA33E4 |
| AFMSYSTEM-FRP-Movil-3.16.5.apk | 163.490.863 bytes | D377F7CAD42AC53D6EBF6ED169A476F417CB0B87208D87FFE5DEA161B071A8F3 |

## Instalación

1. Descarga el instalador de este Release y ejecútalo. Los datos ya guardados en el equipo no se modifican.
2. Abre el programa, activa la licencia con tu código e inicia sesión.
3. En el móvil, instala el APK encima de la versión anterior (misma firma: no se pierde la ficha).

## Novedades de la 3.16.5

- **IA únicamente con internet**: razonamiento, visión de documentos, extracción de datos y voz humana se piden a la Nube AFMSYSTEM. El programa ya no incluye ningún modelo local, por eso el instalador pesa una cuarta parte que antes.
- **Tesorería solo del ejercicio en curso**: los ejercicios cerrados no se reflejan en saldos de bancos y caja, previsión de cobros y pagos, plan de cuentas, caja chica ni avisos. Si se reabre un ejercicio, sus datos vuelven a reflejarse.
- **Cuerpo Técnico IA**: siete puestos que trabajan dentro del programa (Contador, Auditor, Analista, Tesorero, Cumplimiento, Documentalista y Estratega). Trabajan por turnos en segundo plano, dejan constancia de su jornada y cada hallazgo se puede aplicar, deshacer o descartar.
- **Consultas de precisión**: preguntas en lenguaje natural sobre lo registrado (diario, mayor, sumas y saldos, caja chica, bancos, nóminas, terceros, activos, presupuesto). Las cifras las calcula siempre el motor contable y cada informe indica el ámbito, las cuentas, el periodo y el criterio aplicados.
- **Informes imprimibles**: vista de impresión, PDF, Word y Excel, con código de verificación y cadena de documentos.
- **Prestadores de servicios**: el alta pregunta si es persona física o jurídica; la física puede pasarse a la nómina general (preguntando si mantiene o cambia el salario) rellenando su ficha de empleado como la de los demás, con constancia del origen y opción de deshacer.
- **Bienvenida al nuevo ejercicio**: pantalla de bienvenida con numeral en 3D, fondo animado en canvas y resumen del año cerrado, más una presentación renovada opcional (panel con visualizaciones de canvas, tarjetas con relieve 3D, menús y formularios rediseñados y hoja de impresión mejorada). Se activa y desactiva desde Ajustes.
- **Copias a la nube silenciosas**: sin widget flotante, sin porcentaje en pantalla y sin sonido; el avance solo se ve si se pide una subida expresamente.
- **Asistente IA oculto sin sesión**: mientras no se inicia sesión no existe botón ni panel de IA en pantalla.

## Funciones del programa

Libros obligatorios (Diario, Mayor, Balance de Sumas y Saldos, arqueo), libro aparte de Caja Chica con numeración propia, estados financieros, presupuesto y anteproyecto con ejecución y modificaciones de crédito, previsiones de tesorería, tesorería con conciliación bancaria, compras y ventas con facturación y cobros, activos fijos con tabla de amortización, nóminas (general e individual, con IRPF y Seguridad Social según el país), personal no contratado, departamentos / unidades / grupos con dirigente, terceros con balance de situación, analítica, ratios e informes de gestión, centro de libros e informes exportables, auditoría interna con opinión, registro de documentos con cadena de verificación, multi-entidad con hasta tres empresas por usuario, datos cifrados en el equipo y funcionamiento sin conexión para todo lo que no sea IA.

## Licencia y datos

AFMSYSTEM FRP es un producto propietario. Los datos del usuario se guardan cifrados en su propio equipo y solo se suben a su nube si tiene activada la copia automática. Este repositorio no contiene el servidor de licencias ni las utilidades internas de activación.

## Soporte

Abre un issue en este repositorio o usa el formulario de ayuda dentro del programa (Menú › Ayuda y soporte).
