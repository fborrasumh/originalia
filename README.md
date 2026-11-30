# OriginalIA

Propiedad Intelectual y moda: una asignatura impulsada por IA. Su nombre viene de la **originalidad**, el requisito para que una creación de moda sea obra protegida. Aplicación web de un solo fichero para la asignatura **Propiedad Intelectual (8527)** del Grado en Gestión, Tecnología y Moda de la Universidad Miguel Hernández de Elche, construida a partir de su Guía Docente 2026-2027.

**Usar la app:** https://fborrasumh.github.io/originalia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24699415.svg)](https://doi.org/10.5281/zenodo.24699415)

**Idiomas:** español (por defecto), inglés y portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL). La interfaz y la IA trabajan en los tres idiomas; el contenido jurídico (Derecho español y de la UE) está en español, como la asignatura.

## Qué hace

- **Mi ruta.** Un modelo de dominio por lección (BKT simplificado con olvido) decide qué toca ahora: estudiar, practicar o resolver un caso. Siempre muestra el motivo y el cálculo de prioridades. La semana del curso da más peso al bloque del examen que se acerca.
- **Diagnóstico inicial.** Ocho preguntas, una por lección, sitúan el punto de partida.
- **Aprender.** Ideas clave de las 8 lecciones de la guía, con su artículo; recuerdo libre (escribir lo que se recuerda y compararlo); tutor socrático con IA que responde con una pregunta y cuyas citas de artículos comprueba el código.
- **Practicar.** 51 preguntas tipo test con repaso espaciado (cajas de Leitner) e intercalado, la penalización real del examen (tres errores restan un acierto) y una pregunta de confianza para entrenar la calibración.
- **Casos.** 8 casos de moda resueltos con método (hechos, cuestión, norma, aplicación y conclusión). El código revisa la estructura y las normas citadas mientras se escribe; la IA da pistas sin dar la solución; la solución modelo y la autoevaluación se abren al final.
- **Laboratorio.** Cuatro instrumentos deterministas, sin IA: ¿obra, diseño, ambas o ninguna?; reloj de duración de derechos (incluida la disposición transitoria 4.ª del TRLPI); taller de cesiones con revisión de los arts. 14, 43, 45, 46 y 48-51; termómetro de fair use para comparar con el Derecho de EE. UU.
- **Examen.** Simulacros con la estructura exacta de la guía (parcial, final del bloque B, global y no continua) y calculadora de nota de la evaluación continua.
- **Glosario** jurídico con equivalentes en inglés y portugués y tarjetas de repaso.
- **Progreso.** Dominio por lección, regularidad de los últimos 28 días, informe en Word y exportación voluntaria y anónima (JSON).
- **Profesorado.** Validación de cada pregunta y caso, cambio de los bloques del examen, analítica agregada de la clase (dificultad, discriminación punto-biserial y distractores), propuesta de preguntas nuevas con IA (que el código valida y entran como pendientes) y exportación a Moodle XML, GIFT y CSV. Incluye el análisis crítico de la Guía Docente.

## Qué comprueba el código y qué hace la IA

La IA conversa, da pistas y propone preguntas. El código:

- exige que cada aspecto que la IA da por cubierto en un caso lleve una **cita literal** de la respuesta del estudiante; si no aparece, lo marca como «sin evidencia»;
- elimina de las pistas las frases que **adelantan artículos o sentencias** que el estudiante aún no ha usado;
- retira cualquier **nota o puntuación** del feedback formativo;
- marca los artículos que el tutor cita **fuera de la lección**;
- valida la estructura de las preguntas que propone la IA (4 opciones, una correcta, referencia normativa, sin duplicados).

La ruta, la corrección del test, los laboratorios y la calculadora no usan IA. La IA nunca pone la nota.

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude. La clave se guarda solo en el navegador y se envía únicamente al proveedor elegido. Sin clave funciona todo salvo el tutor, las pistas de los casos y la generación de preguntas.

## Privacidad

Todo el progreso se guarda en el navegador (IndexedDB). Solo sale hacia el proveedor de IA lo que la persona pide que lea (su pregunta al tutor o su respuesta a un caso), con correos, DNI/NIE y teléfonos enmascarados, y tras ver una muestra y confirmarla. La exportación del progreso es voluntaria, va con seudónimo y no incluye textos libres salvo que se marque.

## Límites

- **Contenido pendiente de validación.** Las preguntas, los casos, las soluciones modelo y las ideas clave se redactaron para esta app a partir de la guía, con su referencia normativa, y salen marcados como «pendiente de validación» hasta que el profesorado los revise en el panel. No sustituyen al manual ni a la explicación en clase.
- **Interpretaciones de la guía.** La guía no define los «dos bloques temáticos» ni el umbral de aprobado de cada parte: la app asume L1-L4 / L5-L8 y la mitad del máximo, lo dice en pantalla y el profesorado puede cambiar los bloques.
- **Simplificaciones.** Los laboratorios son modelos docentes: en un caso real deciden los tribunales con todos los hechos. El borrador de cláusula no es asesoramiento jurídico.
- **El dominio es una estimación** del modelo de la app, no una calificación. El desarrollo y los casos de los simulacros se autoevalúan.
- **Panel del profesorado sin contraseña:** es una herramienta, no un control de acceso; las validaciones se comparten exportando un fichero.
- **Sin servidor:** no hay integración LTI ni inicio de sesión institucional; la analítica de clase requiere que el alumnado entregue su fichero de progreso.
- **Pruebas:** se ha probado con IA simulada (incluidas respuestas que inventan citas, adelantan la solución, ponen notas o devuelven JSON roto), en los tres proveedores e idiomas, con accesibilidad automática (axe-core, WCAG 2.2 AA en todas las pantallas), sin red y con CPU ralentizada ×4. **No se ha probado con una clave real** ni con estudiantes.

## Evidencia e investigación

La app registra eventos de aprendizaje en el propio navegador y permite exportarlos de forma anónima, con un formato estable (`originalia-progreso/1`). Eso produce datos, no evidencia publicable: para investigar con ellos hacen falta la aprobación de la Oficina de Evaluación de Proyectos de la UMH, consentimiento informado, cumplimiento del RGPD e, idealmente, un diseño preregistrado con grupo de comparación.

## Adoptarla en otra asignatura o universidad

Todo el contenido vive en `src/curriculum.js` (lecciones, preguntas, casos, preguntas de desarrollo, glosario y reglas de evaluación). Cambia ese fichero, ejecuta `python3 build.py` y publica el `index.html` resultante: el código no cambia.

## Autoría

Cristina López Sánchez (Universidad Miguel Hernández de Elche), María Cristina Pastor Valcárcel (Universidad Miguel Hernández de Elche) y Fernando Borrás Rocher (Universidad Miguel Hernández de Elche).

A partir de la Guía Docente 2026-2027 de Propiedad Intelectual (8527), Grado en Gestión, Tecnología y Moda, Universidad Miguel Hernández de Elche.

Contribuciones (CRediT): Cristina López Sánchez y María Cristina Pastor Valcárcel — conceptualización de la asignatura y recursos (Guía Docente), y validación del contenido (pendiente, en el panel del profesorado); Fernando Borrás Rocher — conceptualización de la app, metodología y software.

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

López Sánchez, C., Pastor Valcárcel, M. C. y Borrás Rocher, F. (2026). *OriginalIA* (v1.0.0) [Software]. DOI: [10.5281/zenodo.24699415](https://doi.org/10.5281/zenodo.24699415)

## Licencia

MIT. Véase [LICENSE](LICENSE). La licencia MIT es una licencia de software; para reutilizar los contenidos docentes (preguntas, casos) se aplica la misma licencia salvo que las autoras indiquen otra.
