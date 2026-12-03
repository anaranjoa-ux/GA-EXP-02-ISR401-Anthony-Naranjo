# GA-EXP-02 — Evaluación individual de pares · ISR-401

- **Evaluador:** Naranjo Alfonzo Anthony Alexander
- **Equipo propio:** CNRV (no se evalúa)
- **Actividad:** GA-SUM-02 (EXP-1, S5)
- **Fecha de la exposición:** 02/12/2026, aproximadamente de 14:30 a 16:40.

Este repositorio contiene un informe por cada uno de los tres equipos que observé. La [plantilla](plantilla.tex) queda como modelo en blanco; no es un cuarto informe.

| Equipo observado | Informe LaTeX | Foto de mis apuntes | Nota calculada con D1–D6 | Mi valoración personal inicial |
| --- | --- | --- | ---: | ---: |
| Grupo #1 APS — Visual Paradigm y Figma Make | [informe_APS.tex](informe_APS.tex) | [apuntes_APS.jpeg](evidencias/apuntes_APS.jpeg) | 6,5/10 | 9/10 |
| Grupo #2 CMR — Claude y Taiga | [informe_CMR.tex](informe_CMR.tex) | [apuntes_CMR.jpeg](evidencias/apuntes_CMR.jpeg) | 7,5/10 | 7/10 |
| Grupo #4 — Gilces y Rivera, ReqView y Gemini | [informe_GR.tex](informe_GR.tex) | [apuntes_grupo4.jpeg](evidencias/apuntes_grupo4.jpeg) | 7,5/10 | 9,5/10 |

Las valoraciones personales son **borradores míos**, corregidos después de revisar mis apuntes. Algunas cifras visibles en las hojas eran preliminares o estaban tachadas; la columna de valoración personal refleja mi aclaración posterior. No son calificaciones del docente. La **nota calculada** de cada informe se obtiene de los niveles D1–D6 con los pesos de la guía, por eso puede ser diferente de mi impresión inicial. Las fotos son páginas de mis anotaciones, no diapositivas de los expositores.

## Lo que observé

- **APS (unos 30 min):** explicaron entrevistas y prototipado; mostraron requisitos candidatos, un caso de uso y un prototipo. Aunque falló el proyector, continuaron explicando y respondieron preguntas.
- **CMR (unos 45 min):** mostraron requisitos con Claude y organizaron una historia, un sprint y un tablero Kanban en Taiga. Hubo una pausa de unos 5 minutos para iniciar sesión y comprobar Taiga; respondieron preguntas.
- **Grupo #4 (unos 40 min):** explicaron entrevista y observación; demostraron una revisión con Gemini y la creación, relación y exportación de requisitos en ReqView. Respondieron varias preguntas.

La sigla del último equipo no quedó clara en mis apuntes; por eso lo identifico por sus expositores. En el segundo grupo, la foto se identifica por el contenido sobre Claude y Taiga, no por el rótulo manuscrito ambiguo.

## Huellas SHA-256 de las fotos

Las tres fotos se copiaron sin editarlas. Sus huellas están en [SHA256SUMS.txt](evidencias/SHA256SUMS.txt). Para comprobar una desde PowerShell en la raíz del repositorio:

    Get-FileHash -Algorithm SHA256 -LiteralPath .\evidencias\apuntes_APS.jpeg

Se puede reemplazar el nombre por apuntes_CMR.jpeg o apuntes_grupo4.jpeg y comparar el resultado con SHA256SUMS.txt.

## Criterios de la guía

| Dimensión | Criterio | Peso |
| --- | --- | ---: |
| D1 | Cumplimiento de la guía | 10 |
| D2 | Fundamentación conceptual | 20 |
| D3 | Desarrollo técnico | 15 |
| D4 | Análisis y recomendación | 20 |
| D5 | Comunicación oral y visual | 25 |
| D6 | Fuentes y créditos | 10 |

**Fórmula:** (10*n1 + 20*n2 + 15*n3 + 20*n4 + 25*n5 + 10*n6) / 40, sobre 10. La escala de cada nivel va de 0 a 4. D6 quedó en 0 porque mis apuntes no permiten verificar fuentes visibles con autor, año y URL o norma en cada dato o captura; esto no demuestra que los equipos no las hayan mostrado.

Cada archivo .tex es independiente y se puede abrir en Overleaf como documento principal. Revisé su estructura y los cálculos, pero no pude compilar los PDF aquí; queda por confirmar que cada uno ocupe 1–2 páginas. El repositorio no sustituye la entrega al docente al finalizar la sesión.
