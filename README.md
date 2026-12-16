# ISO/IEC 27001:2022 Suite

Herramienta web para gestionar un Sistema de Gestión de Seguridad de la Información (SGSI) conforme a ISO/IEC 27001:2022. Funciona por completo en el navegador: no requiere instalación ni servidor, y los datos nunca salen del equipo del usuario.

## Módulos

| Módulo | Qué hace | Referencia |
|---|---|---|
| **Panel del SGSI** | Índice de preparación para la certificación, acciones prioritarias, cumplimiento por dominio, riesgos principales y hoja de ruta | — |
| **Análisis de brechas** | Evalúa los 93 controles del Anexo A, registra evidencia y responsable, y calcula el cumplimiento por dominio | Anexo A |
| **Gestión de riesgos** | Registro de riesgos con mapa de calor 5×5, riesgo inherente y residual, apetito de riesgo y vínculo con los controles | Cláusulas 6.1.2 y 6.1.3 · ISO/IEC 27005 |
| **Auditoría interna** | Lista de verificación de las cláusulas 4 a 10, hallazgos con severidad y plan de acciones correctivas | Cláusulas 9.2 y 10.2 |
| **Gestión de evidencias** | Información documentada obligatoria, estados de aprobación y fechas de revisión | Cláusula 7.5 |

## Funciones

- Datos de demostración de una organización ficticia, para explorar la suite en segundos.
- Exportación a CSV y JSON, importación desde JSON y respaldo completo de la suite.
- Informes listos para imprimir o guardar como PDF.
- Los módulos comparten datos: el estado de cada control aparece en los riesgos y en las evidencias que lo mencionan.

## Uso

Abre `index.html` en el navegador, o publícala con GitHub Pages: *Settings → Pages → Deploy from a branch → main / root*.

## Estructura

```
index.html
modules/
  gap-analysis.html
  risk-management.html
  audit.html
  evidence.html
```

Autor: Wilfrido Pérez Romero · ISO/IEC 27001:2022 Lead Auditor
