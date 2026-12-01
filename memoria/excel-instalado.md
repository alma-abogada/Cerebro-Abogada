---
name: excel-instalado
description: La computadora de Alma tiene Microsoft Excel; usarlo para revisar hojas antes de entregarlas
metadata:
  node_type: memory
  type: feedback
  originSessionId: 8f26590e-a363-45dc-8151-be6dda66ab9f
  modified: 2026-12-01T01:20:09.813Z
---

La computadora de Alma tiene **Microsoft Excel** (Office16, `C:\Program Files\Microsoft Office\root\Office16\EXCEL.EXE`). No hay LibreOffice.
Se puede manejar desde PowerShell con `New-Object -ComObject Excel.Application`: abrir el archivo, recalcular, leer los valores y exportar a PDF para ver cómo queda.

**Por qué:** el 2026-11-30 le dije que no podía abrir su Excel porque solo busqué LibreOffice; ella me corrigió. Al abrirlo en Excel salió un error ("#####" en una columna angosta) que no se veía desde Python.
**Cómo aplicar:** antes de entregarle cualquier Excel, ábrelo con Excel y revisa los resultados de las cuentas y el PDF. Nunca le digas que no se pudo revisar sin intentarlo con Excel.
