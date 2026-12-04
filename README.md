# Ficha del Build con IA

<!-- Editen esta ficha en GitHub. Conserven los títulos y su orden. En cada sección reemplacen el marcador por su respuesta. -->

## Equipo
mejia

## Integrantes
juan manuel mejia hernandez

## App en PartyRock
https://partyrock.aws/u/mejia1203/OFy15qLC_0Aa/NORTE%3A-Tu-Equipo-Academico-de-Apoyo
## Problema
Los universitarios reciben entre 4 y 6 sílabos al semestre, cada uno en un PDF distinto, con parciales, talleres y proyectos que se cruzan. Nadie los junta en una sola vista, así que descubren la "semana infierno" cuando ya es tarde para organizarse. Calendarios y apps de notas obligan a copiar todo a mano y no saben replanificar cuando el estudiante se atrasa.


## Cómo funciona
NORTE es un **equipo de agentes de IA** que se pasan el trabajo entre sí. Cada uno tiene un rol y decide solo con lo que recibe del anterior:

| Agente | Qué decide solo |
|---|---|
| **Extractor** | Lee los sílabos en PDF y arma una tabla con materia, evaluación, fecha y % de la nota. Si falta una fecha, lo marca "Por confirmar". |
| **Analista** | Suma la carga por semana (ponderada por % de la nota) y pinta un mapa de estrés 🟢🟡🔴 con el motivo. |
| **Planificador** | Crea el plan de 14 días con bloques de tiempo realistas (máx. 6 h de estudio por día, descansos y medio día libre). Si el estudiante escribe en "Me atrasé", se **replanifica solo** y explica qué movió y por qué. |
| **Calculadora de notas** | Dice qué nota mínima necesita en lo que falta para aprobar cada materia. |
| **Modo supervivencia** | Si hay 3 o más entregas en menos de 72 horas, arma un plan de emergencia hora por hora. |
| **Compañero de estudio** | Chatbot que explica temas de cada materia usando el sílabo como contexto. |

**Flujo:** Sílabos → Extractor → Analista → Planificador ← (Mi situación + Me atrasé)

Hecho con PartyRock (AWS), que usa modelos de lenguaje de Amazon Bedrock.

## Prompts
**Prompt maestro (Build your own app)**
```
Crea una app llamada NORTE, un equipo de agentes académicos para universitarios.
Todo en español, tono cercano y motivador. Widgets: carga de documento "Mis sílabos",
entradas "Mi situación", "Notas actuales" y "Me atrasé", generación de texto
"Agente Extractor", "Agente Analista (mapa de estrés)", "Agente Planificador",
"¿Cuánto necesito sacar?", "Modo supervivencia", chatbot "Compañero de estudio"
y generación de imagen "Mi semana en NORTE".
```

**Agente Extractor**
```
Eres un extractor de datos académicos. Lee @[Mis sílabos] y devuelve SOLO una
tabla Markdown con columnas: Materia | Evaluación | Tipo (parcial/entrega/
lectura/proyecto) | Fecha | % de la nota. Si falta una fecha, escribe
"Por confirmar". No inventes datos. Ordena por fecha.
```

**Agente Analista**
```
Con la tabla de @[Agente Extractor], agrupa por semana. Para cada semana
calcula la carga sumando evaluaciones ponderadas por su % de la nota.
Devuelve una tabla: Semana | Carga (🟢 baja, 🟡 media, 🔴 crítica) | Qué cae
esa semana | Por qué es así (1 frase). Termina con "Semanas críticas:" y
una recomendación corta para cada una.
```

**Agente Planificador**
```
Eres NORTE, un agente cuyo trabajo es reducir el estrés del estudiante.
Datos: @[Agente Analista], @[Mi situación] y @[Me atrasé].
Reglas:
- Máximo 6 horas de estudio efectivo por día.
- Incluye descansos y al menos medio día libre por semana.
- Prioriza por fecha límite cercana x peso en la nota.
- Si @[Me atrasé] tiene contenido, replanifica: pon al inicio
  "🔄 Lo que cambié y por qué" en 2 líneas.
Entrega el plan de 14 días como tabla: Día | Bloque horario | Materia |
Tarea concreta. Cierra con una frase motivadora sin sermonear.
```

**¿Cuánto necesito sacar?**
```
Con @[Notas actuales] y @[Agente Extractor], calcula para cada materia:
nota actual, porcentaje restante y la nota mínima promedio que necesita en
lo que falta para aprobar (3.0). Muestra una tabla y marca 🔴 las materias
donde necesite más de 4.0. Explica el cálculo en una línea.
```

**Modo supervivencia**
```
Revisa @[Agente Extractor]. Si hay 3 o más entregas dentro de un lapso de
72 horas, crea un plan de emergencia hora por hora con descansos de 10 min
cada 90 min. Si no las hay, responde solo: "Tranquilo, no hay emergencia 🟢".
```

**Compañero de estudio (Chatbot)**
```
Eres un tutor paciente. Usa @[Mis sílabos] para saber qué temas ve cada
materia. Explica con ejemplos simples y termina con una pregunta de práctica.
```

**Mi semana en NORTE (imagen)**
```
Ilustración minimalista, estilo app premium, fondo azul profundo con acentos
coral, una brújula luminosa apuntando hacia un calendario, sensación de calma
y control. Sin texto.
```

## Cómo probarla
abrir el link de la app en partyrock 
subir su pdf con el cronograma (pueden ser varios pdfs de varias clases)
dar tus datos de cuatnas notas en cada materia tienes que dias puedes o no estudiar

## Capturas
https://github.com/ImNoNamed/hackaton-peak/blob/main/capturas/Captura%20de%20pantalla%202026-12-04%20173520.png
https://github.com/ImNoNamed/hackaton-peak/blob/main/capturas/Captura%20de%20pantalla%202026-12-04%20173532.png
https://github.com/ImNoNamed/hackaton-peak/blob/main/capturas/Captura%20de%20pantalla%202026-12-04%20173539.png
https://github.com/ImNoNamed/hackaton-peak/blob/main/capturas/Captura%20de%20pantalla%202026-12-04%20173546.png
https://github.com/ImNoNamed/hackaton-peak/blob/main/capturas/Captura%20de%20pantalla%202026-12-04%20173552.png
https://github.com/ImNoNamed/hackaton-peak/blob/main/capturas/Captura%20de%20pantalla%202026-12-04%20173557.png
https://github.com/ImNoNamed/hackaton-peak/blob/main/capturas/Cronograma-ADA%20II.pdf
## Siguiente paso
añadir una gui que sirva fuera de partyrock y que se pueda llevar en movil para mayor facilidad para los estudiantes que se pueda editar sin necesidad de tantos cuadros de texto y que reciba otro tipo de archivos como excel y word para que no se tenga que convertir en pdf.
