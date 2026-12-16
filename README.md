# ISO/IEC 27001:2022 Suite

**Suite web para implementar y dar seguimiento a un Sistema de Gestión de Seguridad de la Información (SGSI) conforme a ISO/IEC 27001:2022.**

Funciona por completo en el navegador: no requiere instalación ni servidor, y los datos nunca salen del equipo del usuario.

### 👉 [Ver la demostración en vivo](https://echo506.github.io/ISO-27001-Suite/)

Abre el panel y haz clic en **"Cargar demostración"** para explorar la suite con los datos de una organización ficticia.

![Panel del SGSI con índice de preparación para la certificación](docs/screenshots/dashboard.png)

---

## Módulos

| Módulo | Qué hace | Referencia |
|---|---|---|
| **Panel del SGSI** | Índice de preparación para la certificación, acciones prioritarias, cumplimiento por dominio, riesgos principales y hoja de ruta | — |
| **Análisis de brechas** | Evalúa los 93 controles del Anexo A, registra evidencia y responsable, y calcula el cumplimiento por dominio | Anexo A |
| **Gestión de riesgos** | Registro de riesgos con mapa de calor 5×5, riesgo inherente y residual, apetito de riesgo y vínculo con los controles | Cláusulas 6.1.2 y 6.1.3 · ISO/IEC 27005 |
| **Auditoría interna** | Lista de verificación de las cláusulas 4 a 10, hallazgos con severidad y plan de acciones correctivas | Cláusulas 9.2 y 10.2 |
| **Gestión de evidencias** | Información documentada obligatoria, estados de aprobación y fechas de revisión | Cláusula 7.5 |

### Análisis de brechas — Anexo A
Nivel de cumplimiento ponderado, madurez, distribución de estados y avance de cada uno de los 4 dominios.

![Análisis de brechas del Anexo A](docs/screenshots/gap-analysis.png)

### Gestión de riesgos — ISO/IEC 27005
Mapa de calor inherente y residual, apetito de riesgo configurable y controles del Anexo A vinculados a su estado en el análisis de brechas.

![Registro de riesgos y mapa de calor](docs/screenshots/risk-management.png)

### Auditoría interna — Cláusula 9.2
Lista de verificación por subcláusula, con evidencia objetiva y severidad de cada no conformidad.

![Lista de verificación de la auditoría interna](docs/screenshots/audit.png)

Plan de acción con código de hallazgo, responsable, fecha compromiso y control de vencimientos (cláusula 10.2).

![Hallazgos y plan de acciones correctivas](docs/screenshots/audit-findings.png)

### Gestión de evidencias — Información documentada
Estado de aprobación por tipo de documento, próximas revisiones y vínculo con los controles.

![Gestión de evidencias](docs/screenshots/evidence.png)

---

## Funciones

- **Datos de demostración** de una organización ficticia, para explorar la suite en segundos.
- **Módulos conectados:** el estado de cada control aparece en los riesgos y en las evidencias que lo mencionan.
- **Exportación** a CSV y JSON, **importación** desde JSON y **respaldo completo** de la suite.
- **Informes** listos para imprimir o guardar como PDF.
- **Privacidad:** todo se guarda en el `localStorage` del navegador; nada se envía a ningún servidor.

## Uso

Abre `index.html` en el navegador, o publícala con GitHub Pages: *Settings → Pages → Deploy from a branch → main / root*.

## Estructura

```
index.html                  Panel del SGSI
modules/
  gap-analysis.html         Análisis de brechas (Anexo A)
  risk-management.html      Gestión de riesgos
  audit.html                Auditoría interna
  evidence.html             Gestión de evidencias
docs/
  screenshots/              Capturas de pantalla del README
```

---

**Autor:** Wilfrido Pérez Romero · ISO/IEC 27001:2022 Lead Auditor · [LinkedIn](https://www.linkedin.com/in/wilfridoperezromero/)
