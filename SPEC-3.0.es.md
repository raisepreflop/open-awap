# Open AWAP 3.0 — Borrador de la especificación

**Augmented Writing Audit Protocol** · Rais Busom · Diciembre de 2026 · CC BY 4.0

> **Estado: borrador 2, abierto a comentarios.** Sustituye por completo al borrador 1. Traducción de
> [`SPEC-3.0.md`](SPEC-3.0.md); si hay diferencias, vale el texto en inglés. [`SPEC.md`](SPEC.md) (AWAP 2.0) sigue
> siendo la versión estable. Nada puede presentarse como «conforme con AWAP 3.0» hasta que este
> documento deje de ser un borrador. Los pasajes legales recogen la lectura que hace el autor de
> fuentes públicas y no los ha revisado un abogado ([§18](#18-puntos-abiertos)).

DEBE, NO DEBE, DEBERÍA, NO DEBERÍA y PUEDE, en mayúsculas, equivalen a MUST, MUST NOT, SHOULD, SHOULD NOT y
MAY de la RFC 2119. Las secciones marcadas como *informativas* no imponen requisitos. Los nombres de
campos, valores y errores se dejan en inglés porque son los del protocolo.

**Contenido:** [1 Tesis](#1-tesis-y-principios) · [2 Términos](#2-términos) ·
[3 Pruebas](#3-pruebas) · [4 Atribución](#4-de-quién-es-cada-cosa) ·
[5 Tabla de autoría](#5-la-tabla-de-autoría) · [6 HAS](#6-la-nota-de-autoría-has) ·
[7 Cobertura](#7-cobertura-y-posición) · [8 Informe](#8-el-informe-de-autoría) ·
[9 Registro](#9-registro) · [10 Fecha](#10-prueba-independiente-de-la-fecha) ·
[11 Estados](#11-estados-y-versiones) · [12 Usos](#12-para-qué-sirve-el-informe) ·
[13 Verificación](#13-verificación) · [14 Privacidad](#14-privacidad) ·
[15 Ataques](#15-superficie-de-ataque) · [16 Conformidad](#16-conformidad) ·
[17 Migración](#17-migración-desde-la-20) · [18 Puntos abiertos](#18-puntos-abiertos) ·
[19 Referencias](#19-referencias)

---

## 1. Tesis y principios

**Quien concibe la obra es su autor.** El dueño intelectual de la biblia, es decir, de la premisa, los
personajes, la trama y las escenas, es el autor de la obra híbrida, aunque una IA haya redactado parte de la
prosa.

AWAP existe para defender al *escritor aumentado*: quien trabaja un libro con IA, no quien lo
automatiza. Para eso necesita una política sobre qué cuenta como autoría y cuánto. Esa política es la
tabla de autoría de [§5](#5-la-tabla-de-autoría). Es un estándar propio de AWAP. Las editoriales, las plataformas y
las oficinas de registro pueden usar el informe, pero ninguna fija sus criterios.

La versión 1.0 ya afirmaba que la autoría es concebir la obra, no teclear las palabras. La 2.0 añadió la
disciplina de observar en lugar de suponer. La 3.0 une las dos cosas y añade el análisis del rastro que
deja trabajar con IA: chats, borradores y versiones.

1. **Análisis, no declaración.** El autor entrega el rastro. AWAP averigua quién aportó qué. La sola
   palabra del autor no gana ni un punto.
2. **Cada resultado cita su prueba.** Un resultado que no puede señalar un mensaje o un documento con fecha no
   es un resultado.
3. **AWAP certifica sobre lo que tiene,** y dice cuánto es.
4. **Sin detector de texto de IA.** La autoría se lee en el proceso y nunca se adivina por el estilo del
   texto.
5. **Una nota baja DEBE ser posible.** Es lo que da valor a una alta.
6. **Un hueco NO DEBE ayudar.** Lo que no se puede rastrear no gana nada.
7. **Los pesos son una política,** así que se publican, llevan versión y están abiertos a la crítica.

## 2. Términos

| Término | Significado |
|---|---|
| **Autor** | La persona, o las personas, que figuran en los créditos de la obra |
| **Biblia** | Premisa y tema, personajes y mundo, trama y escaleta, guion de escenas, voz y estilo. Puede ser un documento, varios, o reconstruirse a partir de los chats |
| **Rastro** | Cualquier material fechado del proceso: chat, borrador, nota, versión |
| **Elemento** | Una unidad de la biblia: un personaje, un hecho de la trama, una escena, una regla del mundo |
| **Faceta** | Un dato concreto de un elemento, como «es viuda» o «la carta es falsa» |
| **Primera aparición** | El punto más antiguo del rastro en que puede leerse una faceta |
| **Sin rastro** (`untraced`) | Está en la obra, pero no aparece antes en el rastro |
| **Peritaje** (`audit`) | Análisis del rastro de un libro ya empezado o terminado |
| **Taxímetro** (`meter`) | Registro del proceso desde el primer día |
| **HAS** | Human Authorship Score, nota de autoría de 0 a 100 ([§6](#6-la-nota-de-autoría-has)) |
| **Cobertura** | Cuánto del proceso muestran las pruebas ([§7](#7-cobertura-y-posición)) |

## 3. Pruebas

### 3.1 Dos vías

| | Peritaje | Taxímetro |
|---|---|---|
| `mode` | `audit` | `meter` |
| Empieza | Con el libro empezado o terminado | El primer día |
| Recibe | Chats exportados, todas las versiones del manuscrito, la biblia, notas | La carpeta y el proyecto de chat que conecta el autor |
| Hace | Reconstruye la cronología y busca las primeras apariciones | Anota lo que aparece y enseña la nota en marcha |

Las dos producen el mismo informe con la misma tabla. PUEDEN combinarse: un libro peritado hoy puede llevar
el taxímetro desde ahora (`mode` = `both`).

### 3.2 Qué entrega el autor

Un peritaje DEBERÍA recibir todo lo disponible: exportaciones completas de los chats con cada IA, todos los
ficheros del manuscrito, la biblia en todas sus versiones, notas, escaletas y mensajes fechados con
editores o coaches. La implementación DEBE:

1. guardar el SHA-256 de cada fichero recibido antes de analizarlo;
2. preguntar si faltan chats o versiones y anotar la respuesta;
3. conservar intactos los ficheros originales y trabajar sobre copias;
4. si el autor entrega solo una selección, anotarlo y decirlo en el informe.

### 3.3 Fuerza de las pruebas

| Grado | Prueba | ¿Puede fijar una primera aparición? |
|---|---|---|
| **A** | Anotada por un taxímetro mientras ocurría | Sí |
| **B** | Exportación completa de la plataforma, con sus fechas | Sí |
| **C** | Versiones fechadas de un documento, coherentes entre sí o con un chat | Sí |
| **D** | Texto copiado, capturas, un fichero suelto, documentos sin fecha | Solo con apoyo de A, B o C |

El informe DEBE mostrar cuántos resultados se apoyan en cada grado.

### 3.4 El taxímetro

1. El autor DEBE conectarlo a sabiendas y elegir qué abarca: una carpeta, un proyecto de chat o los dos.
2. DEBE anotar los mensajes del autor, las respuestas de la IA, los ficheros que aparecen o cambian y las
   horas, en un historial que solo admite añadidos y en el que cada entrada lleva la huella de la anterior.
3. DEBE poder verse en todo momento que está en marcha, y pausarse. Una pausa se anota como hueco.
4. **Un conector solo no basta.** Por diseño, un servidor del Model Context Protocol no ve la conversación
   entera [1]. Una implementación basada en MCP DEBE completar el registro vigilando la carpeta e
   importando la exportación del chat, y DEBE cotejar las tres fuentes. Lo que el servidor no recibió NO
   DEBE presentarse como registrado.
5. La nota en marcha es provisional. DEBE recalcularse con todas las pruebas al emitir el informe.

## 4. De quién es cada cosa

### 4.1 Inventario

El análisis empieza con la lista de lo que hay que atribuir:

1. **La biblia.** Cada elemento de la premisa, los personajes, la trama y las escenas, dividido en facetas. Si no
   hay biblia escrita, o si le falta algo que está en la obra, los elementos se sacan de la propia
   obra. Un libro siempre tiene premisa, personajes, trama y escenas, así que esas cuatro listas NO
   DEBEN estar vacías.
2. **La voz y el estilo.** Las instrucciones que definen cómo debe sonar el texto, si las hay.
3. **Las decisiones.** Cambios de trama, personaje, punto de vista, cronología o final hechos después de la
   primera versión de la escaleta.
4. **La prosa.** Cada pasaje del texto final.

### 4.2 La regla de la primera aparición

Para cada faceta, la implementación busca su primera aparición y aplica estas reglas por orden:

| | Primera aparición | Se atribuye a |
|---|---|---|
| 1 | Un mensaje o documento escrito por el autor | Autor |
| 2 | Una propuesta de una IA | IA, aunque el autor la acepte o la celebre |
| 3 | Una pregunta del autor que ya contiene el dato | Autor |
| 4 | Un texto largo que aparece de golpe, en un mensaje o un documento, sin rastro anterior | Sin rastro, hasta encontrar sus borradores o su fuente |
| 5 | En ningún sitio | Sin rastro |

Cuando el autor transforma una propuesta, las facetas que cambian son suyas y las que quedan son de la IA. Para
eso se dividen los elementos en facetas: nadie tiene que juzgar «cuánto» cambió un personaje.

Elegir una de varias propuestas no la convierte en obra del autor. La elección se reconoce en *Selección y
descarte*.

### 4.3 La prosa

Cada pasaje del texto final tiene un origen:

| Origen | Significado |
|---|---|
| `author` | Aparece por primera vez en una versión o un mensaje del autor |
| `generated` | Procede de un texto producido por una IA, lo haya revisado o no el autor |
| `untraced` | Aparece en una versión sin rastro de cómo se hizo |

En cada pasaje generado, las palabras que sobreviven del original se miden con un método publicado. El que se
propone es `lcs-word-1`: los dos textos se normalizan a Unicode NFC y a minúsculas y se dividen en palabras, y las
palabras supervivientes son la longitud de su subsecuencia común más larga. Las palabras que coinciden por
casualidad cuentan como supervivientes, así que el método se inclina en contra del autor.

### 4.4 El analizador

Una IA PUEDE ayudar a dividir los elementos, buscar primeras apariciones y clasificar mensajes. En ese caso:

1. cada atribución DEBE citar el fragmento literal, su fichero, su posición y su fecha;
2. los fragmentos DEBEN comprobarse mecánicamente contra el fichero de origen, y DEBE rechazarse la
   atribución cuyo fragmento no esté allí;
3. el informe DEBE nombrar el analizador y su versión;
4. la lista de atribuciones resultante DEBE guardarse y sellarse. La nota se calcula a partir de
   esa lista con un programa determinista, nunca con un modelo;
5. el autor DEBE poder discutir cualquier atribución **con pruebas**. Se anotan la discusión y su
   resultado.

## 5. La tabla de autoría

Tabla de pesos `3.0-draft.2`:

| Bloque | Variable | Clave | Qué se busca en el rastro | Peso |
|---|---|---|---|---|
| **Biblia: 55** | Premisa y tema | `premise` | Quién plantea la idea y el sentido de la obra | 12 |
| | Personajes y mundo | `characters` | Quién crea rasgos, relaciones y reglas | 12 |
| | Trama y escaleta | `plot` | Quién decide qué pasa y en qué orden | 14 |
| | Guion de escenas | `scenes` | Quién fija qué ocurre en cada escena | 12 |
| | Voz y estilo | `voice` | Quién define cómo debe sonar | 5 |
| **Dirección: 25** | Decisiones narrativas | `decisions` | De quién parten los cambios de trama, personaje, punto de vista, cronología o final | 12 |
| | Instrucciones con contenido | `instructions` | Encargos concretos, frente a «sigue» u «ok» | 5 |
| | Selección y descarte | `selection` | Propuestas rechazadas o devueltas | 5 |
| | Continuidad | `continuity` | Días distintos de trabajo | 3 |
| **Prosa: 20** | Texto propio | `own_text` | Palabras que no salieron de una IA | 12 |
| | Reescritura | `rewriting` | Cuánto cambió el autor del texto generado | 8 |

**Por qué 55.** Con este peso, la biblia decide. Quien es dueño de toda la biblia llega a 55 aunque no haga nada
más. Quien no tiene parte en la biblia no puede pasar de 45, por mucha prosa que escriba. Nadie
llega a la línea de 50 sin haber participado en la concepción de la obra, que es la tesis del
protocolo.

**Por qué la dirección pesa más que la prosa.** Decidir qué hace el libro, y rechazar lo que no debe hacer, se
parece más a concebir que a teclear.

Una implementación DEBE publicar la tabla con cada informe e identificarla con `has_version`. NO DEBE
cambiar los pesos dentro de un proyecto sin recalcular y decirlo. Las notas con distinto
`has_version` no son comparables.

## 6. La nota de autoría (HAS)

### 6.1 Valor de cada variable

Cada variable toma un valor de 0 a 1:

| Variable | Valor |
|---|---|
| `premise`, `characters`, `plot`, `scenes`, `voice` | Media, entre los elementos de la lista, de (facetas del autor / todas las facetas). Todos los elementos pesan lo mismo |
| `decisions` | Decisiones que parten del autor / todas las decisiones |
| `instructions` | Instrucciones con contenido / todas las instrucciones para generar o revisar |
| `selection` | Propuestas rechazadas o devueltas / todas las propuestas decididas |
| `continuity` | mín(1, días distintos de trabajo / 7) |
| `own_text` | Palabras de origen `author` / todas las palabras del texto final |
| `rewriting` | (Palabras generadas − palabras supervivientes) / (palabras generadas + palabras sin rastro) |

Una instrucción tiene contenido si lleva al menos una faceta, una decisión o una corrección de la obra. «Escríbeme
una novela de amor» no lo tiene; «debe encontrar la carta antes del entierro», sí.

### 6.2 Cálculo

```
          Σ pesoᵥ · valorᵥ
HAS =  ────────────────────── · 100        sobre las variables que se aplican
              Σ pesoᵥ
```

La misma fórmula, limitada a sus variables, da una cifra para cada bloque. **La cifra de la biblia DEBE mostrarse
junto al HAS**, porque responde a la pregunta central: quién concibió la obra.

### 6.3 Datos que faltan

1. Lo que no tiene rastro sigue en el denominador y no gana nada.
2. Si la IA participó de cualquier forma, `voice` y las cuatro variables de dirección se aplican siempre. Si no hay
   datos de alguna, su valor es 0.
3. Si no participó ninguna IA, se excluyen las variables que no tienen sentido y se normalizan los pesos de
   las demás. `rewriting` se excluye cuando el rastro atribuye toda la prosa al autor. El informe DEBE
   enumerar lo excluido.
4. Si no se puede rastrear nada, o solo se entregó el fichero terminado, **no hay nota**.

Las reglas 1 y 2 existen para que un hueco visible nunca suba el resultado. No detectan un chat retirado sin dejar
hueco ([§15](#15-superficie-de-ataque)).

### 6.4 Aritmética

1. Los cálculos DEBEN usar fracciones exactas hasta el redondeo final: al entero más cercano, y las mitades hacia
   arriba.
2. 0 y 100 se reservan para los valores exactos. Cualquier otro resultado se limita a 1–99.
3. El HAS DEBE mostrarse como un entero junto con su banda de 10, igual que en la 2.0.

### 6.5 Entrada y errores

La entrada es el recuento que sale de la lista de atribuciones:

```json
{
  "entry_point": "premise",
  "bible": {
    "premise": [{"author": 10, "ai": 0, "untraced": 0}],
    "characters": [{"author": 10, "ai": 0, "untraced": 0}],
    "plot": [{"author": 10, "ai": 0, "untraced": 0}],
    "scenes": [{"author": 9, "ai": 1, "untraced": 0}],
    "voice": [{"author": 10, "ai": 0, "untraced": 0}]
  },
  "direction": {
    "decisions": {"author": 19, "ai": 1, "untraced": 0},
    "instructions": {"substantive": 40, "empty": 10},
    "selection": {"rejected": 5, "accepted": 5},
    "days": 30
  },
  "prose": {
    "author": 10000, "untraced": 0,
    "generated": [{"words": 90000, "kept": 54000}]
  }
}
```

Una entrada no válida DEBE rechazarse, no arreglarse:

| Código | Causa |
|---|---|
| `not_an_object`, `not_a_list` | Estructura equivocada |
| `unknown_key` | Cualquier otra clave, incluidas `detector` o una nota declarada por el autor |
| `missing_key` | Falta un bloque o una de las cuatro listas obligatorias |
| `empty_inventory` | Lista sin elementos o elemento sin facetas |
| `invalid_count` | Negativo, con decimales o mayor que 2⁵³ − 1, o más palabras supervivientes que palabras |
| `invalid_entry_point` | Valor que no está en la tabla de §7.1 |

### 6.6 Casos resueltos

*Informativo.* Casos inventados. La entrada completa está en
[`examples/score-vectors-3.0.json`](examples/score-vectors-3.0.json).

| Caso | Biblia | Dirección | Prosa | HAS |
|---|---|---|---|---|
| Biblia propia, prosa de IA dirigida y reescrita en parte | 98 | 84 | 22 | **79** |
| Biblia propia, prosa de IA casi sin tocar | 94 | 50 | 0 | **64** |
| Biblia de la IA, prosa escrita por la persona | 19 | 70 | 100 | **43** |
| Idea propia, biblia de la IA, prosa de la IA con retoques | 31 | 42 | 11 | **30** |
| Todo automatizado | 2 | 2 | 0 | **2** |

## 7. Cobertura y posición

### 7.1 Cobertura

La cobertura dice cuánto del proceso muestran las pruebas. Parte de la fase más temprana con pruebas de
grado A, B o C:

| `entry_point` | El rastro empieza cuando | Ancla |
|---|---|---|
| `premise` | No existe ni una palabra de la obra | 100 |
| `bible` | Hay una premisa o una sinopsis | 85 |
| `outline` | Hay una estructura y nada de prosa | 75 |
| `partial_draft` | Hay prosa incompleta | 50 |
| `manuscript` | Hay un manuscrito completo | 20 |
| `file` | Solo hay el fichero terminado | 0 |

```
cobertura = ancla · parte rastreada
```

La *parte rastreada* es la media de dos proporciones: las facetas de la biblia que tienen una primera aparición, con
los pesos de §5, y las palabras del texto final cuyo origen se conoce.

**Este es el cambio principal respecto a la 2.0.** Allí, un libro que entraba como manuscrito terminado se quedaba
en 20 para siempre, porque nadie había visto su origen. Pero quien trabaja con IA deja en sus chats un registro
fechado de todo el proceso. Si el rastro muestra cómo nació la premisa, la cobertura empieza en la
premisa, aunque el peritaje se haga dos años después. El informe DEBE decir igualmente si cada
parte se siguió con taxímetro o se peritó.

### 7.2 Posición

| | HAS de 50 o más | HAS por debajo de 50 |
|---|---|---|
| **Cobertura de 50 o más** | **Q1 · Autoría verificada** | **Q4 · Generación documentada** |
| **Cobertura por debajo de 50** | **Q2 · Autoría con pruebas parciales** | **Q3 · Sin acreditar** |

Sin nota, la posición es Q3. La cobertura y el HAS NO DEBEN sumarse ni promediarse: una dice cuánto se sabe y el
otro, qué muestra. Las líneas de 50 no separan categorías naturales, así que el informe DEBE mostrar
las cifras y no solo el cuadrante.

## 8. El informe de autoría

### 8.1 Contenido

1. **Conclusión.** La frase de §8.2, el HAS con su banda, la cifra de la biblia, la cobertura y el cuadrante.
2. **La biblia.** Elemento por elemento: quién lo creó, cuándo y el fragmento que lo muestra.
3. **La dirección.** Las decisiones narrativas que dieron forma al libro, con fragmentos, y las propuestas
   rechazadas.
4. **La prosa.** Texto propio, generado y reescrito, por capítulos, para que se vea si la reescritura se
   concentra al principio.
5. **La tabla.** Cada variable con su valor, su peso y sus datos.
6. **Las pruebas.** Qué se recibió, con sus huellas y grados, y qué sistemas de IA participaron.
7. **Huecos y avisos.** Qué falta, qué no se pudo rastrear y qué resulta extraño.
8. **Qué no acredita este informe.** El texto fijo de §8.3.

El informe completo es del autor. El **certificado** es su resumen público: las secciones 1, 5 y 8, los créditos, las
pruebas de fecha y la huella del informe.

### 8.2 Conclusión

| Posición | Frase |
|---|---|
| **Q1** | «Según la tabla de AWAP 3.0, la autoría intelectual de esta obra es de [nombre]. Las pruebas cubren [cobertura] sobre 100 del proceso y muestran una autoría humana de [HAS]: biblia [b], dirección [d], prosa [p].» |
| **Q2** | «Las pruebas disponibles muestran una autoría de [nombre] de [HAS] según la tabla de AWAP 3.0. Solo cubren [cobertura] sobre 100 del proceso, y no se afirma nada sobre el resto.» |
| **Q4** | «El proceso de esta obra está documentado. Según la tabla de AWAP 3.0 muestra una autoría humana de [HAS], por debajo del nivel en que AWAP reconoce la autoría intelectual.» |
| **Q3** | «Las pruebas recibidas no permiten a AWAP acreditar la autoría de esta obra.» |

La frase de Q1 NO DEBE usarse si la cifra de la biblia es menor de 50. En ese caso se usa la de Q4, con las cifras
reales y sin su última cláusula.

### 8.3 Texto fijo

> Este informe analiza las pruebas que aportó el autor y aplica la tabla de autoría de AWAP 3.0. No
> acredita que las pruebas estén completas, no contiene ningún detector de texto de IA, no concede
> derechos de autor y no sustituye al registro ante una oficina pública.

### 8.4 Prohibiciones

Ni el informe ni su publicidad DEBEN decir «obra humana», «libre de IA» o «derechos de autor garantizados», presentar
el HAS como un porcentaje del texto ni omitir la cobertura donde aparezca el HAS.

## 9. Registro

### 9.1 Dos registros

La biblia y la obra PUEDEN registrarse por separado. Se RECOMIENDA registrar la biblia antes de escribir la
prosa: fija la fecha de la concepción, que es lo que más pesa.

| `type` | Lleva |
|---|---|
| `bible` | Solo la cifra de la biblia |
| `work` | El informe completo y un enlace al registro de la biblia, si lo hay |

Si la biblia se selló después de la primera generación de prosa, los dos certificados DEBEN decirlo. Los créditos
DEBEN nombrar personas, con su parte. Una IA figura como herramienta, nunca como autora. El enlace expresa una
relación y no traslada ninguna nota.

### 9.2 Ficha

| Campo | Contenido |
|---|---|
| `spec` | `awap-3.0-draft.2` |
| `id`, `type`, `version`, `previous` | Identidad y cadena de versiones. `previous` es un `record_hash` o `null` |
| `title` | Privado hasta que se publique |
| `file_hash` | SHA-256 de los **bytes** del fichero sellado |
| `mode`, `entry_point` | §3.1 y §7.1 |
| `credits[]`, `tools[]` | Personas con su parte; sistemas de IA con su uso |
| `evidence[]` | `{hash, kind, grade, from, to}` de cada cosa recibida |
| `attributions_hash` | Huella de la lista sellada de atribuciones (§4.4) |
| `analyser`, `similarity_method` | Nombre y versión de cada uno |
| `result` | HAS, banda, bloques, cobertura, cuadrante, exclusiones, `has_version`. En una biblia, solo su cifra |
| `first_generation` | Fecha de la primera generación de prosa, o `null` |
| `link` | `record_hash` de la biblia, o `null` |
| `sealed_at` | Reloj del emisor. No es una prueba de fecha |
| `nonce` | Al menos 128 bits aleatorios, en hexadecimal |

Las fechas siguen la RFC 3339 en UTC. Las huellas son `sha256:` seguido de 64 cifras hexadecimales en
minúscula.

```
record_hash = "sha256:" + hex( SHA-256( JCS( record ) ) )
```

`JCS` es el esquema de canonicalización de JSON de la RFC 8785 [2]. El estado, las pruebas de fecha y `record_hash` van
fuera de la ficha, en un sobre, porque aparecen o cambian después de sellarla. El `nonce` impide que alguien
confirme una sospecha sobre un título privado.

Ejemplos con datos inventados: [biblia](examples/registration-bible-3.0.json) y
[obra](examples/registration-work-3.0.json).

## 10. Prueba independiente de la fecha

### 10.1 Dos pruebas

El reloj del emisor no prueba nada ante un tercero. La 3.0 usa dos pruebas independientes sobre los mismos
32 bytes, los de `record_hash`:

| `type` | Mecanismo | Qué aporta | Límites |
|---|---|---|---|
| `eidas-qualified` | Sello de tiempo RFC 3161 [3] de un prestador cualificado de la lista de confianza de la UE | En la UE, presunción legal de que la fecha y la hora son exactas y los datos están íntegros (Reglamento 910/2014, art. 41.2) [3] | Depende de certificados que caducan |
| `opentimestamps` | Camino de Merkle desde la huella hasta un bloque de Bitcoin [4] | Prueba de que la huella existía cuando se minó el bloque; no necesita que sobreviva ninguna empresa | Tarda horas; precisión de bloque, no de segundo; por sí solo no da presunción legal |

1. Un registro DEBE tener al menos una prueba externa válida antes de llamarse definitivo. DEBERÍA tener
   las dos.
2. Solo se envía la huella. El fichero, el título y los nombres NO DEBEN enviarse.
3. El autor DEBE recibir los ficheros de las pruebas, no solo la noticia de que existen.
4. El prestador DEBE poder sustituirse sin cambiar la ficha ni su huella.
5. PUEDE añadirse el depósito en un servicio de terceros. NO DEBE ser obligatorio.

### 10.2 Entrada en el sobre

```json
{
  "type": "opentimestamps",
  "target": "record_hash",
  "proof_file": "bible-v1.ots",
  "proof_hash": "sha256:…",
  "status": "confirmed",
  "time": "2026-12-29T00:00:00Z",
  "bitcoin_block": 0
}
```

`status` es `pending` (pendiente) o `confirmed` (confirmada). Una prueba de OpenTimestamps que ha aceptado un
calendario pero que todavía no llega a la cabecera de un bloque está `pending`, y NO DEBE mostrarse como anclada.

### 10.3 Validación

En un **sello de tiempo cualificado** se comprueba que la huella que contiene es igual a `record_hash`, que la
firma es válida y que el prestador estaba cualificado para sellos de tiempo, según la lista de confianza de
la UE, en la fecha del sello.

En **OpenTimestamps** se aplican a `record_hash` las operaciones de la prueba y se comprueba que el resultado
es la raíz de Merkle de la cabecera del bloque de Bitcoin indicado, tomada de un nodo o de al menos dos
fuentes independientes. La fecha es la de ese bloque.

### 10.4 Conservación

Un sello cualificado DEBERÍA renovarse antes de que su certificado o su algoritmo pierdan validez, sellando
el sello anterior junto con sus datos de validación. El sello anterior DEBE conservarse.

### 10.5 Qué prueba una fecha

Prueba que la huella, y por tanto una ficha que nombra ese fichero exacto, existía **como muy tarde** en ese
momento. No prueba cuándo se escribió el fichero, quién lo escribió ni que la ficha sea cierta.

## 11. Estados y versiones

| Estado | Significado |
|---|---|
| `provisional` (provisional) | Sellado por el emisor; sin prueba externa confirmada |
| `sealed` (sellado) | Existe un sello cualificado válido |
| `anchored` (anclado) | Existe una prueba válida en un bloque de Bitcoin |
| `superseded` (sustituido) | Lo reemplaza una versión posterior |
| `withdrawn` (retirado) | Lo ha retirado el autor o el emisor, con una categoría de motivo pública |

Un registro puede estar `sealed` y `anchored` a la vez. `provisional` termina con la primera prueba confirmada. Un
certificado emitido no se modifica: un cambio produce una versión nueva que cita el `record_hash`
anterior. Los registros sustituidos y retirados DEBEN conservar su página y sus pruebas, porque borrarlos
ocultaría que existieron.

## 12. Para qué sirve el informe

### 12.1 Editoriales

*Informativo.* Es el uso principal. El informe permite a una editorial ver quién concibió el libro, cómo se usó la IA
y qué hay que declarar. Una implementación DEBERÍA ofrecer un resumen de una página con la conclusión, la
biblia en cinco líneas, el uso de IA por capítulos y los huecos.

### 12.2 Oficinas de registro y USCO

AWAP y una oficina de derechos de autor responden a preguntas distintas. AWAP pregunta quién es el autor de la obra en
su conjunto. La Oficina del Copyright de Estados Unidos (USCO) atiende a la expresión humana que se percibe en el
resultado y no protege las ideas como tales [6]. **Un HAS alto respalda la posición del autor, pero no
obliga a la Oficina**, y una implementación DEBE decirlo cuando ofrezca esta salida.

1. El HAS, los bloques y el cuadrante NO DEBEN ponerse en una solicitud. La Oficina no usa ningún umbral
   numérico.
2. El informe PUEDE usarse para redactar un borrador que confirme el autor. Los textos van en inglés, porque la
   solicitud se presenta en inglés:

   | Situación del texto | Author Created | Material Excluded |
   |---|---|---|
   | No queda texto de IA apreciable | Text | *(en blanco)* |
   | Texto del autor, con texto de IA | Text; *revisions to AI-generated text*, si las hay | *Some text generated by artificial intelligence* |
   | Prosa generada casi por completo | Solo una selección, coordinación o disposición creativa, si existe | *Text generated by artificial intelligence* |
   | Parte del texto no puede aclararse | Sin texto automático. Decir con verdad que hay material generado por IA que no puede separarse del todo | |

3. «Apreciable» es una valoración según el criterio *de minimis* de la Oficina [5] y NO DEBE decidirse a partir de una nota.
4. La biblia, como texto propio del autor, puede registrarse aparte. Eso protege su texto y no sus
   ideas.
5. Una implementación NO DEBE presentar, firmar ni certificar en nombre del autor.

## 13. Verificación

**La ficha** puede comprobarla cualquiera, sin el emisor:

1. calcular el SHA-256 de los bytes del fichero y compararlo con `file_hash`;
2. canonicalizar la ficha, calcular su huella y compararla con `record_hash`;
3. validar cada prueba de fecha (§10).

**El análisis** puede comprobarlo quien el autor autorice:

4. comparar las huellas de las pruebas con `evidence[]`;
5. comprobar que cada fragmento está en su fichero y en su fecha;
6. recalcular el HAS a partir de la lista de atribuciones con la tabla publicada.

Un segundo perito puede discrepar de una atribución, pero DEBE poder ver exactamente cuál y por qué. Eso es
lo que hace que la nota se pueda discutir, en vez de ser una cuestión de fe.

## 14. Privacidad

Un peritaje necesita los chats del autor, que pueden contener mucho más que un libro.

1. El análisis DEBERÍA hacerse en el ordenador del autor. Si algo se envía a un servicio, la implementación DEBE
   decir antes qué se envía, a quién, cuánto tiempo se guarda y si se usa para entrenar modelos, y DEBE
   obtener su consentimiento.
2. Antes del análisis, el autor DEBE poder dejar fuera los chats ajenos al libro. El informe dice que hubo una
   selección, sin describir lo que se dejó fuera.
3. Las pruebas NO DEBEN conservarse después de entregar el informe, salvo que el autor lo pida.
4. Los datos personales de terceros NO DEBEN aparecer en el certificado público.
5. La página pública muestra, por defecto, solo la huella, las pruebas de fecha, el tipo, la versión y el
   estado. El título, los créditos y los resultados se publican solo con permiso del autor. Si se publica el
   HAS, DEBEN acompañarlo la cifra de la biblia, la cobertura y `has_version`.
6. Los prestadores de sellos y los registros públicos reciben solo una huella.

## 15. Superficie de ataque

*Informativo.* En ningún sistema de este tipo se puede descartar la falsificación. AWAP la hace laboriosa y dice dónde sigue
siendo posible.

| Ataque | Respuesta | ¿Se impide? |
|---|---|---|
| Borrar los chats donde la IA propuso la trama | Si se nota el hueco, esas facetas quedan sin rastro: no ganan nada y la cobertura baja. Si el autor conserva un documento fechado con esas ideas y no se nota el hueco, se le atribuirán | **En parte** |
| Entregar una biblia fabricada como si fuera anterior | Un documento suelto es de grado D y necesita apoyo de chats o versiones | Se atenúa |
| Editar la exportación de un chat | Se coteja con fechas, otros chats y versiones. Una edición cuidadosa puede pasar | **En parte** |
| Preguntar a una IA en otra cuenta y teclear su idea como propia | Parece un mensaje del autor. Se le pregunta por otras cuentas | **No** |
| Pegar texto de IA en un documento como propio | Un texto largo pegado sin rastro queda sin rastro | Se atenúa |
| Teclear a mano un texto generado | Con taxímetro, se avisa del texto que aparece sin borradores ni correcciones | **En parte** |
| Mandar muchas instrucciones vacías | Solo cuenta la proporción con contenido | Sí |
| Rechazarlo todo para subir la selección | Pesa 5, y las propuestas se muestran | Se atenúa |
| Rellenar la biblia con elementos triviales propios | El informe enumera cada elemento; todavía no hay defensa automática | **No** |
| Elegir al perito que dé el mejor resultado | El analizador, la tabla y las atribuciones están a la vista de quien comprueba | En parte |

Una implementación DEBE publicar un aviso cuando encuentre saltos en las fechas, texto que aparece de golpe o
chats y versiones que se contradicen. Un aviso no es una acusación y DEBE redactarse como un hecho.

## 16. Conformidad

Una implementación será **conforme con AWAP 3.0** si:

1. reúne las pruebas como en §3 y anota sus huellas y grados antes de analizarlas;
2. atribuye por primera aparición (§4), con un fragmento comprobado para cada resultado;
3. usa la tabla de §5 y la publica con su identificador;
4. calcula como en §6 y §7 y supera todos los casos de
   [`score-vectors-3.0.json`](examples/score-vectors-3.0.json);
5. emite el informe de §8 con su conclusión, su texto fijo y sus huecos;
6. sella la ficha como en §9 y obtiene una prueba externa de fecha confirmada antes de llamarla definitiva;
7. permite las comprobaciones de §13;
8. respeta §14, y §12.2 si ofrece una salida para oficinas de registro.

Un taxímetro cumple además §3.4. Una implementación PUEDE ofrecer solo el peritaje o solo el taxímetro, y DEBE decir
cuál.

## 17. Migración desde la 2.0

| 2.0 | 3.0 |
|---|---|
| Dos ejes, cobertura y nota, que nunca se combinan | Se mantiene |
| Cuadrantes | Se mantienen. Q2 cambia de nombre |
| Pesos publicados y con versión | Se mantienen, con una tabla nueva |
| Sin detector de texto de IA; una nota baja debe ser posible | Se mantiene |
| HAS y MAS, la misma fórmula con dos nombres | Solo HAS; la cobertura que lo acompaña deja clara la diferencia |
| El texto pesa 5 y los documentos previos 2, sobre 18 | La biblia pesa 55 sobre 100 |
| Los documentos cuentan por existir | Se atribuye cada dato de la biblia |
| Un manuscrito terminado se queda en cobertura 20 | Los chats y las versiones con fecha pueden subirla |
| Sin generaciones no hay nota | Un proceso rastreado sin IA puede tenerla |
| Anclaje en el registro del emisor | Hace falta una prueba externa de fecha |

**Por qué cambia la tabla.** En la 2.0, quien escribe la prosa de una historia concebida por una IA podía sacar más nota que
quien concibe una historia y dirige a una IA para que la escriba. En los casos inventados de §6.6, los pesos de la 2.0 dan
unos 70 al primero y unos 57 al segundo. Eso contradice la tesis del protocolo. La tabla de la 3.0
da 43 y 79.

Los certificados emitidos con la 2.0 siguen siendo válidos como certificados 2.0. NO DEBEN compararse con notas de la
3.0. Una obra puede volver a peritarse con la 3.0 si se conserva su rastro.

## 18. Puntos abiertos

1. **Calibración.** La tabla solo se ha probado con casos inventados. Necesita libros reales, con sus
   chats, antes de dejar de ser un borrador.
2. **Acuerdo entre peritos.** Hay que medir si dos análisis independientes del mismo rastro llegan a
   resultados parecidos y qué margen debería llevar el HAS.
3. **Peso de cada elemento.** Todos pesan lo mismo, así que un personaje menor cuenta tanto como el
   protagonista. Quizá haga falta distinguir entre elementos centrales y secundarios.
4. **Formatos de exportación.** Cada plataforma tiene el suyo, y cambian sin aviso.
5. **Umbral de continuidad.** Siete días es el valor provisional que ya usa la implementación de
   referencia.
6. **Varios autores.** Cómo repartir los créditos cuando la biblia y la prosa son de personas distintas.
7. **Otros géneros.** La tabla se pensó para la novela.
8. **Revisión legal** de §12.2 y del uso de chats que contienen datos de terceros.

## 19. Referencias

1. [Model Context Protocol, *Architecture*](https://modelcontextprotocol.io/specification/2026-07-28/architecture),
   principios de diseño.
2. [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785), *JSON Canonicalization Scheme (JCS)*.
3. [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161), *Time-Stamp Protocol (TSP)*, y [Reglamento (UE) n.º
   910/2014](https://eur-lex.europa.eu/eli/reg/2014/910/oj) (eIDAS), artículos 41 y 42, con sus modificaciones.
4. [OpenTimestamps](https://opentimestamps.org/).
5. U.S. Copyright Office, [*Copyright Registration Guidance: Works Containing Material Generated by
   Artificial
   Intelligence*](https://www.federalregister.gov/documents/2023/03/16/2023-05321/copyright-registration-guidance-works-containing-material-generated-by-artificial-intelligence),
   88 Fed. Reg. 16190 (16 de marzo de 2023).
6. U.S. Copyright Office, [*Copyright and Artificial Intelligence, Part 2:
   Copyrightability*](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-2-Copyrightability-Report.pdf)
   (enero de 2025).

---

© 2026 Rais Busom · CC BY 4.0. Citar como: *Busom, R. — Open AWAP 3.0: Augmented Writing Audit Protocol,
borrador 2 (2026).*
