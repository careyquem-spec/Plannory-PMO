# Plannory · PMO + Scrum

**Español** · [English below](#english)

**Plannory** es un programa de escritorio para Windows, gratuito, para planificar y controlar proyectos con la
metodología de dirección de proyectos del PMI (PMO / PMBOK) y, cuando el proyecto lo pide, con Scrum. Reúne en un
solo lugar lo que muchas veces queda repartido entre MS Project, planillas Excel y PowerPoint: el plan con su ruta
crítica, el avance, los riesgos, los sprints, el valor ganado y las presentaciones de avance.

Lo creó Carlos Muñoz Eyquem, especialista en mejora continua, para gestionar sus propios proyectos. Partió como un
Excel con macros en VBA; hoy, con apoyo de la inteligencia artificial, es un programa completo que se comparte gratis.

![Portafolio de proyectos](capturas/portafolio.jpg)

## Para quién

- Jefes de proyecto, oficinas de proyectos (PMO), planificadores y equipos de mejora continua.
- Proyectos de construcción, mantención, implementación de sistemas, mejora de procesos o cualquier proyecto con plan, plazos y entregables.
- Equipos que combinan trabajo predictivo (compras, permisos, obra) con trabajo que se va aclarando con el uso (software, reportes, mejoras).

## Qué incluye

**Planificación (PMO)**
- Portafolio de proyectos con semáforos, avance, SPI, riesgos críticos e hitos atrasados.
- Acta de constitución, interesados, supuestos y decisiones.
- Plan maestro (WBS) con fases, actividades, responsables, duraciones y predecesoras fin-comienzo y comienzo-comienzo, con desfases (adelantos y esperas).
- Carta Gantt con ruta crítica y holguras, calculada en días hábiles con los feriados del país (Chile y otros).
- Línea base por versiones: compare el plan actual con el original y vea si va adelantado o atrasado.
- Hitos, entregables y fases con puertas de aprobación (gates).

**Seguimiento y control**
- Curva S de avance planificado contra real.
- Registro y matriz de riesgos, incidencias, control de cambios y lecciones aprendidas.
- Valor ganado (EVM): PV, EV, AC, SPI, CPI, EAC, ETC, VAC y TCPI.

**Scrum (opcional)**
- Backlog de historias, sprints, tablero kanban, puntos y métricas ágiles (velocidad, burndown).
- Valor ganado ágil (AgileEVM): el avance medido en puntos terminados.

**Inteligencia artificial (opcional)**
- Asistente para consultas rápidas sobre sus proyectos, disponible desde cualquier pantalla.
- Arma un plan completo a partir de una descripción (fases, actividades, duraciones, predecesoras, hitos y riesgos) y lo ajusta conversando; usted decide qué se guarda.
- Funciona con su propia clave de Claude, ChatGPT, Gemini u otro servicio compatible, o gratis con un modelo local (Qwen, vía Ollama) en su computador. La clave queda sólo en su usuario de Windows: no se guarda en la base ni se comparte con otros usuarios.

**Presentaciones e informes**
- Presentación PMO y presentación Scrum en PowerPoint editable, con un botón: máximo 15 láminas visibles y detalle en láminas ocultas con zoom.
- Configurador de marca (colores, letras, logo) con vista previa.
- Exporta el plan a Excel y lo vuelve a importar.

**Trabajo en equipo**
- Una base compartida en una carpeta de Teams, SharePoint o la red, cifrada (AES-256-GCM).
- Usuarios de Windows con roles: administrador, gestor, colaborador y lector.
- Panel «En línea» con quién está conectado, y auditoría con el antes y el después de cada cambio.

Scrum y la valorización son opcionales: si un proyecto no los usa, no aparecen y el plan funciona igual.

| Carta Gantt con ruta crítica | Tablero de sprint |
|---|---|
| ![Carta Gantt](capturas/gantt.jpg) | ![Tablero kanban](capturas/kanban.jpg) |
| **Valor ganado (EVM)** | **Asistente de IA** |
| ![Valor ganado](capturas/evm.jpg) | ![Asistente](capturas/asistente.jpg) |

## Cómo conversan PMO y Scrum en Plannory

- El plan PMO es el que se reporta al contrato: Scrum no mueve sus fechas ni su línea base.
- Cada historia de usuario se vincula a una actividad del plan. El avance de esa actividad = puntos de sus historias terminadas ÷ puntos totales. Una historia a medio hacer no suma (Definición de Terminado, Guía Scrum 2020).
- No hay doble registro: el avance de esas actividades se mueve desde el tablero.
- Si un sprint termina después que su actividad, Plannory avisa con una alerta «PMO ↔ Scrum».

Es un enfoque híbrido como el que describen la *Guía del PMBOK* (8.ª ed.) y la *Agile Practice Guide* del PMI.

## Descargar

1. Vaya a **[Releases](../../releases/latest)** y descargue `Plannory-v2.6.1-Portable.zip`.
2. Descomprima la carpeta donde quiera y haga doble clic en `Plannory.exe`.

No se instala, no pide permisos de administrador y funciona sin internet. Windows 10 u 11 de 64 bits.
Las instrucciones completas están en `LEEME.txt`, dentro de la carpeta, y en **Ayuda › Tutorial** del programa.

Windows puede mostrar «Windows protegió su PC» porque el programa no tiene firma comercial: elija
«Más información › Ejecutar de todas formas».

## Ver un ejemplo antes de instalar

La carpeta **[ejemplo](ejemplo)** trae un proyecto de ejemplo (datos ficticios) tal como lo entrega Plannory:

- `Ejemplo - Plan del proyecto (Excel importable).xlsx`: el plan maestro con fases, actividades, predecesoras, hitos y riesgos. Se puede abrir en Excel o importar en Plannory.
- `Ejemplo - Presentacion PMO.pptx` y `Ejemplo - Presentacion Scrum.pptx`: las presentaciones que Plannory genera con un botón (PowerPoint editable).

El mismo proyecto viene dentro del programa: al crear su primera base, marque «Cargar el proyecto de ejemplo SDC-01».

## Importar sus programas

MS Project (Archivo › Guardar como › XML), Primavera P6 (XER o XML) y el Excel que exporta Plannory: como proyecto
nuevo, como actualización del avance o como nueva línea base, siempre con vista previa.

## Privacidad

- Funciona sin internet. Los datos quedan en su computador o en la carpeta compartida que usted elija.
- No envía datos a ningún servicio, salvo que usted configure el asistente de IA: en ese caso sólo viaja al proveedor que usted eligió la información relacionada con cada pregunta, nunca la base completa.

![Presentaciones](capturas/presentaciones.jpg)

## Uso y propiedad intelectual

Plannory es un regalo: su uso es gratuito, en proyectos propios o de su empresa. Es software propietario de
Carlos Muñoz Eyquem, protegido por la Ley N° 17.336 de Propiedad Intelectual de Chile: no se permite vender,
redistribuir, modificar ni descompilar el programa sin autorización escrita.

**Sin garantía.** El programa se entrega gratuitamente «tal cual», sin garantías de ningún tipo, expresas ni
implícitas, incluidas las de funcionamiento, exactitud de los cálculos o idoneidad para un fin determinado. Quien lo
usa lo hace bajo su propio riesgo y es responsable de revisar los planes, cálculos y decisiones que tome con él y de
respaldar sus datos. En la máxima medida que permita la ley, el autor no responde por daños directos o indirectos,
lucro cesante, pérdida de datos ni otros perjuicios derivados del uso o de la imposibilidad de usar el programa.

## Capacitación y servicios

Esta edición gratuita trae las herramientas básicas de PMO y Scrum. Si quiere aprender a construir programas como
éste, contácteme para agendar una capacitación. También puede contratar mis servicios: analizo los procesos de su
empresa y desarrollo herramientas a medida para la mejora continua de la operación.

Aviso legal completo: [AVISO-PROPIEDAD-INTELECTUAL.txt](AVISO-PROPIEDAD-INTELECTUAL.txt).

Componentes de terceros: Electron (MIT), date-holidays (ISC; datos de feriados CC BY-SA 4.0), ExcelJS (MIT),
PptxGenJS (MIT), fflate (MIT), SDK de Anthropic (MIT) y sus dependencias. Las licencias y avisos de copyright
de los 209 componentes están en [Avisos de terceros (licencias).txt](Avisos%20de%20terceros%20(licencias).txt),
que también viene dentro del zip, junto a Plannory.exe.

Contacto: [LinkedIn](https://www.linkedin.com/in/carlosmunozeyquem/)

---

<a id="english"></a>
## English

**Plannory** is a free Windows desktop app to plan and control projects with PMI project management (PMO / PMBOK)
and, when the project needs it, Scrum. It brings together what often lives across MS Project, Excel sheets and
PowerPoint: the plan with its critical path, progress, risks, sprints, earned value and progress presentations.
It was built by Carlos Muñoz Eyquem, a continuous improvement specialist, to manage his own projects. The interface is in Spanish.

**What it includes**
- **Planning:** project portfolio, charter, master plan (WBS), Gantt chart with critical path computed on working days and national holidays, finish-to-start and start-to-start predecessors with lags, versioned baselines, milestones, deliverables and phase gates.
- **Monitoring and control:** S-curve, risk register and matrix, issues, change control, lessons learned and earned value (PV, EV, AC, SPI, CPI, EAC, ETC, VAC, TCPI).
- **Scrum (optional):** backlog, sprints, kanban board, story points, velocity, burndown and agile earned value (AgileEVM).
- **AI (optional):** an assistant for quick questions about your projects that can also draft a whole plan from a description; use your own Claude, ChatGPT or Gemini key, or a free local model (Qwen via Ollama). Your key stays in your own Windows account.
- **Presentations:** editable PowerPoint (PMO and Scrum) in one click, with your own brand; Excel export and import.
- **Teamwork:** one encrypted shared database (AES-256-GCM) in a Teams, SharePoint or network folder; Windows users with roles; who is online; audit trail with before and after values.
- **Import:** MS Project (XML), Primavera P6 (XER or XML) and Plannory's own Excel, as a new project, a progress update or a new baseline, always with a preview.

**How PMO and Scrum work together:** the PMO plan is what gets reported to the contract, and Scrum doesn't move its
dates or baseline. Each user story links to one plan activity; that activity's progress is done points ÷ total
points. If a sprint ends after its activity, Plannory raises a "PMO ↔ Scrum" alert.

**Download:** go to **[Releases](../../releases/latest)**, download `Plannory-v2.6.1-Portable.zip`, unzip it and
double-click `Plannory.exe`. No installation, no admin rights, works offline. Windows 10 or 11, 64-bit. If Windows
shows "Windows protected your PC", choose "More info › Run anyway" (the program has no commercial signature).

**Example:** the [ejemplo](ejemplo) folder has a sample project (fictitious data): the plan as an importable Excel file and the PMO and Scrum presentations Plannory generates.

**Use and intellectual property:** Plannory is a gift: free to use, in your own or your company's projects. It is
proprietary software by Carlos Muñoz Eyquem, protected by Chilean Intellectual Property Law No. 17,336: selling,
redistributing, modifying or decompiling it without written permission is not allowed.

**No warranty:** the program is provided free of charge "as is", without warranty of any kind. You use it at your own
risk and are responsible for reviewing the plans, calculations and decisions you make with it and for backing up your
data. To the maximum extent permitted by law, the author is not liable for any damages arising from its use.

**Training and services:** if you would like to learn how to build programs like this one, or need your company's
processes analyzed and custom tools built for continuous improvement, contact me.

Contact: [LinkedIn](https://www.linkedin.com/in/carlosmunozeyquem/)
