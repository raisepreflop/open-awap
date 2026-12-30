# Open AWAP 3.0 — Borrador de la especificación

**Augmented Writing Audit Protocol** · Rais Busom · Diciembre de 2026 · CC BY 4.0

> **Estado: borrador 1, abierto a comentarios.** Traducción de [`SPEC-3.0.md`](SPEC-3.0.md). Si hay
> diferencias, vale el texto en inglés. [`SPEC.md`](SPEC.md) (AWAP 2.0) sigue siendo la versión estable.
> Nada puede presentarse como «conforme con AWAP 3.0» hasta que este documento deje de ser un borrador.
> Los pasajes legales recogen la lectura que hace el autor de fuentes públicas y no los ha revisado
> un abogado ([§17](#17-puntos-abiertos)).

DEBE, NO DEBE, DEBERÍA, NO DEBERÍA y PUEDE, en mayúsculas, equivalen a MUST, MUST NOT, SHOULD, SHOULD NOT y
MAY de la RFC 2119. Las secciones marcadas como *informativas* no imponen requisitos. Los nombres de
campos, valores y errores se dejan en inglés porque son los del protocolo.

**Contenido:** [1 Propósito](#1-propósito-y-principios) · [2 Términos](#2-términos) ·
[3 Momentos y registros](#3-tres-momentos-dos-registros) · [4 Eventos](#4-eventos-y-pruebas) ·
[5 Origen](#5-origen-de-cada-unidad) · [6 Notas](#6-las-tres-notas) ·
[7 Ficha del registro](#7-la-ficha-del-registro) · [8 Fecha](#8-prueba-independiente-de-la-fecha) ·
[9 Estados](#9-estados-y-versiones) · [10 Certificado](#10-el-certificado) ·
[11 Textos para la USCO](#11-textos-para-la-usco) · [12 Verificación](#12-verificación-sin-conexión-con-el-emisor) ·
[13 Privacidad](#13-privacidad) · [14 Ataques](#14-superficie-de-ataque) ·
[15 Conformidad](#15-conformidad) · [16 Migración](#16-migración-desde-la-20) ·
[17 Puntos abiertos](#17-puntos-abiertos) · [18 Referencias](#18-referencias)

---

## 1. Propósito y principios

AWAP 3.0 documenta obras escritas por una persona con ayuda de la IA: obras que ni son generadas por
completo ni están libres de la intervención de una máquina. Registra quién aportó qué, en qué fase y
desde cuándo puede confirmar un tercero que el fichero existía.

La versión 2.0 medía una obra con una sola nota. Eso oculta una distinción que la edición y el cine han
hecho siempre: concebir una historia, planificarla y escribir su prosa son aportaciones distintas, muchas
veces de personas distintas. Alguien puede inventar cada personaje y cada escena y dejar que un modelo
redacte; otra persona puede escribir cada palabra de una trama que propuso un modelo. Una sola
cifra no los distingue.

1. **Tres aportaciones, tres notas.** Concepción, dirección y redacción se puntúan por separado y nunca
   se combinan.
2. **Dos registros.** La biblia de la historia y la obra se registran por separado y se enlazan.
3. **Observar, no deducir.** Lo que el registro no vio se muestra como sin registrar; no se adivina. Ningún
   detector de texto de IA participa en los cálculos.
4. **La incertidumbre se muestra como un intervalo,** sin resolverla a favor de nadie.
5. **Declarado no es observado.** El autor puede afirmar lo que quiera; el certificado dice que lo afirmó
   el autor.
6. **La fecha no depende del emisor.** Cualquiera puede comprobarla si el emisor desaparece.
7. **El texto se queda con el autor.** Por defecto, solo salen de su ordenador las huellas.

AWAP es la prueba de un proceso. No concede derechos ni sustituye al registro ante una oficina pública.

## 2. Términos

| Término | Significado |
|---|---|
| **Momento** | Una de las tres fases de la aportación: *concepción*, *dirección*, *redacción* |
| **Biblia** | El documento que contiene la concepción y la dirección de una obra, con la escaleta completa y el guion de escenas |
| **Obra** | El texto final |
| **Guion de escenas** | La parte de la biblia con una ficha por escena |
| **Ficha** | Entrada estructurada sobre un personaje, lugar, trama, tema o escena, formada por campos con nombre |
| **Unidad** | Lo que se cuenta: una ficha en concepción y dirección, una palabra en redacción |
| **Registro** | Constancia sellada de una versión de una biblia o de una obra |
| **Observado** | Anotado mientras ocurría |
| **Reconstruido** | Obtenido después a partir de versiones o historiales conservados |
| **Recibido ya hecho** | Llegó completo; no se registró cómo se hizo |
| **Sin registrar** | Está presente, pero el registro no muestra de dónde salió |
| **Declarado** | Lo afirma el autor, sin una prueba que el registro pueda mostrar |
| **Implementación** | Programa que registra, puntúa, sella o emite según esta especificación |

## 3. Tres momentos, dos registros

### 3.1 Los momentos

| Momento | Qué abarca | Se registra en | Unidad |
|---|---|---|---|
| Concepción (`conception`) | Personajes, mundo, trama, tema | Biblia | Ficha |
| Dirección (`direction`) | Escaleta completa y guion de escenas, con una ficha por escena | Biblia | Ficha |
| Redacción (`writing`) | La prosa final | Obra | Palabra |

Los momentos son conceptuales, no cronológicos. Se puede volver a un personaje mientras se escribe; ese
cambio pertenece a la concepción y se anota allí.

### 3.2 Los registros

1. Un registro DEBE tener como `type` `bible` (biblia) o `work` (obra). Cada uno DEBE tener su
   identificador, huella del fichero, huella de la ficha, pruebas de fecha y declaración de uso de IA.
2. Los créditos DEBEN nombrar personas, incluidos coautores y escritores contratados, con los momentos en
   que participó cada una. La IA DEBE figurar como herramienta y NO DEBE figurar como autora.
3. La biblia DEBERÍA sellarse antes de escribir la prosa. Si cambia después, el nuevo estado DEBE sellarse
   como versión nueva y conservarse la anterior.
4. Si la biblia se selló después de la primera generación de prosa con IA que conste, los certificados de
   los dos registros DEBEN decirlo.
5. La obra DEBERÍA sellarse cuando el texto sea definitivo.
6. Una obra PUEDE registrarse sin biblia. Su certificado dirá entonces que la concepción y la dirección no se
   registraron.

Lo que se registra es el texto de la biblia, no las ideas que contiene.

### 3.3 El enlace

Una obra con biblia registrada DEBE citar su `record_hash` y declarar una relación:

| `relation` | Cuándo se usa |
|---|---|
| `derives_from` (deriva de) | La obra desarrolla personajes, escenas o frases ya escritos en la biblia |
| `related_to` (relacionada con) | La obra solo comparte ideas o tema con la biblia |

La relación la declara el autor. La implementación DEBE mostrar, ficha a ficha, lo que encuentra de la
biblia en la obra, para que la declaración pueda comprobarse. Esa comparación es privada salvo que
el autor la publique.

**El enlace no traslada la autoría.** Una implementación NO DEBE afirmar ni dar a entender que la obra
hereda las notas de la biblia, su autoría humana o su protección. En el derecho de Estados Unidos, los derechos
sobre una obra derivada alcanzan solo al material que aporta su autor y no afectan al material
preexistente (17 U.S.C. § 103(b)) [1]. La Oficina del Copyright atiende a la expresión humana que se
percibe en el resultado [7]. Una biblia enteramente humana muestra quién concibió la historia. No convierte
en humana una prosa generada.

## 4. Eventos y pruebas

### 4.1 El historial

Sigue vigente el historial de eventos de la [2.0, §2](SPEC.md): solo admite añadidos, anota la intención antes
de la ejecución e indica el método de cada decisión. La 3.0 añade:

| Evento | Se anota cuando | Contenido mínimo |
|---|---|---|
| `card.proposed` | Una persona o una IA propone contenido para una ficha | identificador de la ficha, campos, quién propone, huella del contenido, herramienta si la hay, huella de la instrucción si la hay |
| `card.decided` | El autor acepta, edita o descarta una propuesta | identificador de la ficha, campos, decisión, método, huella del contenido resultante |
| `registration.sealed` | Se sella un registro | identificador del registro, versión, `record_hash` |
| `proof.received` | Llega o se completa una prueba de fecha | identificador del registro, tipo de prueba, huella de la prueba |

1. Un evento NO DEBE editarse ni borrarse. Una corrección es un evento nuevo que remite al anterior.
2. Un cambio de trama hecho al escribir DEBE actualizar la ficha de la escena afectada, conservando la
   versión anterior. Si no, el guion de escenas deja de describir el libro.
3. Las propuestas descartadas DEBEN contarse y mostrarse. NO DEBEN cambiar ninguna nota.

### 4.2 Estado del registro de cada momento

Cada momento tiene un `record_state`:

| Valor | Significado | ¿Tiene nota? |
|---|---|---|
| `observed` | Anotado mientras ocurría | Sí |
| `reconstructed` | Rehecho a partir de versiones, borradores o historiales conservados | Sí, con la etiqueta de reconstruido |
| `received_finished` | Llegó completo | No |
| `none` | No hay registro | No |

Si un momento mezcla unidades observadas y reconstruidas, su `record_state` DEBE ser `reconstructed`.

### 4.3 Material anterior al registro

Lo escrito antes de empezar el registro queda fuera de la nota y se cuenta en `prior`. El certificado DEBE
mostrar qué parte se observó (`observed_percent`). Una nota de 90 sobre el 10 % de un libro habla de ese 10 %.

Si la obra entra como `partial_draft`, `manuscript` o `file`, siguen vigentes los deberes de la 2.0, §3.3: sellar los
bytes del fichero de partida, guardar entero el análisis de procedencia y obtener una declaración de
origen firmada, que el protocolo no verifica.

## 5. Origen de cada unidad

### 5.1 Campos de una ficha

Cada campo relleno de una ficha tiene un solo origen:

| `origin` | Cuándo se usa | Grupo |
|---|---|---|
| `author` | Lo escribió una persona que figura en los créditos | H |
| `dictated` | La IA solo redactó lo que ya decía la instrucción del autor **y** la instrucción se conserva | H |
| `ai` | El contenido lo propuso la IA, aunque el autor lo aceptara | A |
| `unrecorded` | El registro no muestra de dónde salió | U |
| `declared` | Solo lo respalda la afirmación del autor | U |

1. Aceptar una propuesta no cambia su origen. Reescribirla sí, en los campos reescritos.
2. Para `dictated`, la implementación DEBE conservar la instrucción en el ordenador del autor y anotar su
   SHA-256 como `evidence`. Sin ella, el campo cuenta en el grupo U.
3. La prueba de `dictated` es de contenido: ¿podía leerse en la instrucción el dato que figura en el campo?
   «Que sea viuda y desconfíe de los médicos» respalda esos dos rasgos y nada más.
4. Un campo vacío no cuenta. Una ficha sin campos rellenos tampoco.

### 5.2 Palabras

Cada palabra del texto observado pertenece a un grupo:

| Grupo | Palabras |
|---|---|
| **H** | Escritas por una persona que figura en los créditos |
| **A** | Generadas por una IA y conservadas sin cambios |
| **R** | En párrafos que mezclan texto generado y revisión del autor |
| **U** | De origen sin registrar (por ejemplo, texto pegado) o solo declarado |

Dentro del grupo R, una fracción **s** de las palabras es lo que sobrevive del texto generado. Esas palabras cuentan
como de la IA y las demás como del autor.

### 5.3 Cómo se mide lo que sobrevive

Una implementación DEBE publicar el método con el que obtiene *s*, con un identificador de versión, e
imprimir ese identificador en el certificado. El método base que se propone es `lcs-word-1`:

1. Normalizar el párrafo generado y el final a Unicode NFC y a minúsculas.
2. Dividir los dos en palabras. Una palabra es una secuencia máxima de letras, marcas y cifras; un
   apóstrofo o un guion entre dos de ellas forma parte de la palabra.
3. Calcular la subsecuencia común más larga *L* de las dos secuencias de palabras.
4. Las palabras de la IA en el párrafo son |L|. Las del autor son las demás del párrafo final. Por tanto,
   *s* = |L| / palabras del párrafo final.

El método se inclina en contra del autor: las palabras corrientes que coinciden por casualidad cuentan como
de la IA. No ve la paráfrasis: una frase rehecha con otras palabras y el mismo contenido cuenta como
reescrita. Los dos límites DEBEN constar donde se publique el método.

### 5.4 Aclarar un origen

Una unidad del grupo U pasa a otro grupo solo si hay una prueba que lo respalde, como un borrador anterior,
un mensaje con fecha o el historial de una conversación. La prueba DEBE citarse por su huella. La sola palabra del
autor cambia la etiqueta a `declared` y deja la unidad en el grupo U.

## 6. Las tres notas

### 6.1 Fórmula

Cada nota responde a una pregunta: de lo que se observó en este momento, ¿cuánto vino del autor?

```
                 H + R · (1 − s)
nota  = 100 ·  ───────────────────
                   H + A + R
```

Si hay unidades de origen sin registrar, la nota es un intervalo. El mínimo las cuenta todas como de la IA y el
máximo las cuenta todas como del autor:

```
                 H + R · (1 − s)                      H + R · (1 − s) + U
mín   = 100 ·  ───────────────────      máx = 100 ·  ─────────────────────
                 H + A + R + U                          H + A + R + U
```

Cuando U = 0, los dos coinciden. La parte de la IA es el complemento: `[100 − máx, 100 − mín]`.

### 6.2 Concepción y dirección

Para una ficha *i* con *hᵢ*, *aᵢ* y *uᵢ* campos rellenos en los grupos H, A y U, y *n* fichas contadas:

```
mín = 100 · (1/n) · Σ  hᵢ / (hᵢ + aᵢ + uᵢ)
máx = 100 · (1/n) · Σ (hᵢ + uᵢ) / (hᵢ + aᵢ + uᵢ)
```

**Todas las fichas pesan lo mismo, tengan los campos que tengan.** Si no, una ficha larga sobre un personaje
menor pesaría más que una corta sobre el final. Una ficha generada en parte ya es en sí un caso mixto,
así que aquí no se usa *s*.

### 6.3 Redacción

La redacción se cuenta en palabras sobre todo el texto observado, de modo que los párrafos largos pesan
más que los cortos. Antes se reparten las palabras de cada párrafo mixto entre el autor y la IA (§5.3).

### 6.4 Aritmética

1. Los cálculos DEBEN usar números racionales exactos o enteros hasta el redondeo final. Las sumas en coma
   flotante dan resultados distintos en máquinas distintas.
2. El resultado se redondea al entero más cercano, y las mitades hacia arriba.
3. **0 y 100 se reservan para los valores exactos.** Cualquier otro resultado se limita al intervalo 1–99. Una
   palabra generada entre cien mil da 99, no 100.
4. El cálculo se identifica como `awap3-1`. Cualquier cambio, incluido el del redondeo, DEBE cambiar el
   identificador.

### 6.5 Entrada y salida

| Entrada, por momento | Tipo | Notas |
|---|---|---|
| `record_state` | §4.2 | Obligatorio |
| `cards[]` | `{fields: [{origin, evidence?}]}` | Concepción y dirección |
| `paragraphs[]` | `{author, ai, unrecorded, declared}` | Redacción. Número de palabras; 0 si falta |
| `prior` | entero | Unidades que existían antes del registro |
| `discarded` | entero | Propuestas descartadas |
| `declared_figure` | `{figure, reason?}` | Cifra del propio autor, 0–100 |

| Salida, por momento | Notas |
|---|---|
| `status` | `scored` (calculada), `declared` (declarada) o `unscored` (sin nota) |
| `label` | `observed`, `reconstructed`, `declared` o `no_evidence` |
| `score` | `{min, max}` o `null` |
| `ai` | `{min, max}` o `null` |
| `declared_figure` | Tal como se introdujo; nunca se mezcla con `score` |
| `units` | Recuentos que sostienen la nota (§6.7). No figuran en los casos de prueba |
| `observed_percent`, `discarded`, `method` | Se muestran siempre |

Algoritmo para un momento:

```
validar(entrada)                                 # §6.6
si record_state es received_finished o none:
    score = null
si no, si no hay unidades contadas:
    score = null
si no:
    (min, max) = fracciones exactas de §6.2 o §6.3
    score = {redondear(min), redondear(max)}     # §6.4

status = scored    si hay score
         declared  si no hay score y hay declared_figure
         unscored  en los demás casos
```

### 6.6 Errores

Una entrada no válida DEBE rechazarse, no arreglarse. En particular, una clave desconocida es un error. Así se evita
que el resultado de un detector o una nota global entren en el cálculo por la puerta de atrás.

| Código | Causa |
|---|---|
| `not_an_object`, `not_a_list` | Estructura equivocada |
| `unknown_key` | Cualquier clave que no esté en §6.5, incluidas `detector` y `global` |
| `invalid_record_state`, `invalid_origin` | Valor que no está en su tabla |
| `invalid_evidence` | No es `sha256:` seguido de 64 cifras hexadecimales en minúscula |
| `invalid_count` | Negativo, con decimales, no numérico o mayor que 2⁵³ − 1 |
| `units_without_record` | Fichas o párrafos en un momento que no se registró |
| `invalid_figure`, `invalid_reason` | Cifra declarada fuera de 0–100, o motivo que no es texto |
| `missing_reason` | Cifra declarada junto a una nota calculada, sin motivo |

### 6.7 Presentación

1. Junto a cada nota DEBEN mostrarse las unidades que la sostienen: cuántas fichas o palabras y cuántas en
   cada grupo.
2. Un intervalo DEBE mostrarse como intervalo, nunca como su punto medio.
3. El autor PUEDE añadir una cifra distinta con un motivo. DEBEN mostrarse las dos, cada una con su etiqueta.
4. **No hay nota global.** Una implementación NO DEBE calcularla, imprimirla ni sugerirla, ya sea como suma,
   media, puesto, insignia o color.
5. El resultado de un detector de texto de IA NO DEBE aparecer en un certificado ni alterar una nota.
6. Una nota NO DEBE describirse como un porcentaje de humanidad ni como un umbral para tener derechos de autor.

### 6.8 Ejemplos

*Informativo.* Los casos en formato legible por máquina están en
[`examples/score-vectors-3.0.json`](examples/score-vectors-3.0.json).

| Caso | Cálculo | Resultado |
|---|---|---|
| 60.000 palabras del autor, 25.000 de la IA y 15.000 mixtas con *s* = 0,4 | (60.000 + 15.000 × 0,6) / 100.000 | Redacción 69, IA 31 |
| 90.000 palabras del autor y 10.000 pegadas, de origen desconocido | 90.000 / 100.000 a 100.000 / 100.000 | Redacción 90–100 |
| Prosa generada por completo; todas las fichas de la biblia son del autor | Se puntúan aparte | Redacción 0, Concepción 100 |
| Una ficha de escena con 5 campos del autor y 3 de la IA | 5 / 8 = 62,5 | Dirección 63 |
| Biblia recibida ya hecha; el autor afirma 95 | No se calcula | Sin nota. Declarado: 95 |
| 99.999 palabras del autor y 1 de la IA | 99,999, limitado a 99 | Redacción 99 |

## 7. La ficha del registro

### 7.1 Campos

| Campo | Tipo | Obl. | Contenido |
|---|---|---|---|
| `spec` | texto | ✓ | `awap-3.0-draft.1` |
| `id` | texto | ✓ | Identificador estable del registro |
| `type` | texto | ✓ | `bible` o `work` |
| `version` | entero | ✓ | Desde 1, creciente |
| `previous` | huella o null | ✓ | `record_hash` de la versión sustituida |
| `title` | texto | ✓ | Privado hasta que se publique (§13) |
| `file_hash` | huella | ✓ | SHA-256 de los **bytes** del fichero sellado |
| `record_started` | fecha y hora | ✓ | Cuándo empezó el registro |
| `entry_point` | texto | ✓ | Como en la 2.0, §3.1, sin la cifra de cobertura |
| `sealed_at` | fecha y hora | ✓ | Reloj del emisor. No es una prueba de fecha |
| `credits[]` | objeto | ✓ | `{name, moments[], role}`; solo personas |
| `tools[]` | objeto | ✓ | Sistemas de IA usados: `{name, moments[], use}`; vacío si no hay |
| `scores` | objeto | ✓ | Salida de §6.5 para los momentos de este tipo |
| `similarity_method` | texto o null | ✓ | §5.3; `null` en una biblia |
| `first_generation` | fecha y hora o null | ✓ | Primera generación de prosa con IA que consta |
| `link` | objeto o null | ✓ | `{relation, record_hash}`; `null` en una biblia |
| `log_hash` | huella | ✓ | Último eslabón del historial al sellar |
| `nonce` | texto | ✓ | Al menos 128 bits aleatorios, en hexadecimal |

Las fechas siguen la RFC 3339 en UTC. Las huellas son `sha256:` seguido de 64 cifras hexadecimales en
minúscula. Una biblia lleva `conception` y `direction`; una obra lleva `writing`.

### 7.2 Huella de la ficha

```
record_hash = "sha256:" + hex( SHA-256( JCS( record ) ) )
```

`JCS` es el esquema de canonicalización de JSON de la RFC 8785 [2], codificado en UTF-8. Fija el orden de las claves y
la forma de los números y los textos, de modo que cualquier lenguaje obtiene los mismos bytes. La
credencial de la 2.0 dependía del orden de claves de una función de JavaScript.

La huella cubre todos los campos de §7.1. El estado, las pruebas de fecha y la propia huella van **fuera**
de la ficha, en un sobre, porque aparecen o cambian después de sellarla:

```json
{ "record": { }, "record_hash": "sha256:…", "state": [ ], "date_proofs": [ ] }
```

El `nonce` impide que alguien confirme una sospecha sobre un título o un crédito privados recalculando la
huella.

Hay ejemplos completos con datos inventados: [biblia](examples/registration-bible-3.0.json) y
[obra](examples/registration-work-3.0.json).

## 8. Prueba independiente de la fecha

### 8.1 Dos pruebas

El reloj del emisor no prueba nada ante un tercero. La 3.0 usa dos pruebas independientes sobre los mismos
32 bytes, los de `record_hash`:

| `type` | Mecanismo | Qué aporta | Límites |
|---|---|---|---|
| `eidas-qualified` | Sello de tiempo RFC 3161 [3] de un prestador cualificado de la lista de confianza de la UE | En la UE, presunción legal de que la fecha y la hora son exactas y los datos están íntegros (Reglamento 910/2014, art. 41.2) [4] | Depende de certificados que caducan |
| `opentimestamps` | Camino de Merkle desde la huella hasta un bloque de Bitcoin [5] | Prueba de que la huella existía cuando se minó el bloque; no necesita que sobreviva ninguna empresa | Tarda horas; precisión de bloque, no de segundo; por sí solo no da presunción legal |

1. Un registro DEBE tener al menos una prueba externa válida antes de llamarse definitivo. DEBERÍA tener
   las dos.
2. Solo se envía la huella. El fichero, el título y los nombres NO DEBEN enviarse.
3. El autor DEBE recibir los ficheros de las pruebas, no solo la noticia de que existen.
4. El prestador DEBE poder sustituirse sin cambiar la ficha ni su huella.
5. PUEDE añadirse el depósito en un servicio de terceros. NO DEBE ser obligatorio.

### 8.2 Entrada en el sobre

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

### 8.3 Validación

En un **sello de tiempo cualificado** se comprueba que la huella que contiene es igual a `record_hash`, que la
firma es válida y que el prestador estaba cualificado para sellos de tiempo, según la lista de confianza de
la UE, en la fecha del sello.

En **OpenTimestamps** se aplican a `record_hash` las operaciones de la prueba y se comprueba que el resultado
es la raíz de Merkle de la cabecera del bloque de Bitcoin indicado, tomada de un nodo o de al menos dos
fuentes independientes. La fecha es la de ese bloque.

### 8.4 Conservación

Un sello cualificado DEBERÍA renovarse antes de que su certificado o su algoritmo pierdan validez, sellando
el sello anterior junto con sus datos de validación. El sello anterior DEBE conservarse.

### 8.5 Qué prueba una fecha

Prueba que la huella, y por tanto una ficha que nombra ese fichero exacto, existía **como muy tarde** en ese
momento. No prueba cuándo se escribió el fichero, quién lo escribió ni que la ficha sea cierta.

## 9. Estados y versiones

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

## 10. El certificado

Un certificado cubre un registro y tiene estas secciones, en este orden:

1. **Identificación.** Título, tipo, versión, huellas, estado.
2. **Créditos y herramientas.** Personas, con los momentos de cada una, y sistemas de IA con su uso.
3. **Registro.** Fecha de inicio, punto de entrada y qué se observó, se reconstruyó o se recibió ya hecho.
4. **Notas.** Concepción y dirección, o redacción, cada una con unidades, intervalo, etiqueta y método.
5. **Declaraciones del autor.** Cifras, motivos y declaraciones de origen, con la etiqueta *Declarado*.
6. **Enlace.** La biblia o la obra citada, la relación y el aviso de §3.2(4) cuando corresponda.
7. **Pruebas de fecha.** Tipo, estado, fecha y dónde están los ficheros de prueba.
8. **Qué no acredita este certificado.** El texto fijo siguiente.

La sección 8 DEBE llevar este texto en los certificados en español:

> Este certificado acredita qué se registró, qué declaró el autor y en qué fecha existía el fichero. No
> acredita que las declaraciones sean ciertas, no concede derechos de autor y no sustituye al registro
> ante una oficina pública.

Una sección sin datos DEBE seguir en su sitio y decirlo. Mientras el estado sea `provisional`, la sección 7 DEBE
decir que todavía no hay ninguna prueba externa de la fecha, y al texto fijo DEBE precederle: *La fecha es la
del emisor y no la ha confirmado un tercero.*

Siguen vigentes las prohibiciones de la 2.0, §7.5. En particular, ni el certificado ni su publicidad DEBEN decir
«obra humana», «libre de IA» o «derechos de autor garantizados».

## 11. Textos para la USCO

Una implementación PUEDE preparar textos que ayuden al autor a rellenar una solicitud ante la Oficina del
Copyright de Estados Unidos (USCO). La presenta el solicitante y responde de ella.

### 11.1 Reglas

1. **Ninguna nota en la solicitud.** La Oficina no usa un umbral numérico. Las notas NO DEBEN aparecer en el texto
   propuesto para ningún campo.
2. Una implementación NO DEBE presentar, firmar ni certificar en nombre del autor.
3. Propone un caso con sus motivos. El autor lo confirma o lo cambia antes de que se genere ningún texto.
4. Cada dato que se muestra al autor DEBE llevar una etiqueta: *Observado*, *Reconstruido*, *Declarado* o *Sin
   prueba*. Lo marcado *Sin prueba* NO DEBE presentarse como de autoría humana.
5. La biblia y la obra necesitan decisiones separadas, y solicitudes separadas si se presentan las dos.

### 11.2 Elegir el caso

Las preguntas se hacen en este orden. La primera que decide cierra el proceso.

| | Pregunta | Respuesta | Caso |
|---|---|---|---|
| a | ¿Queda una cantidad apreciable de texto generado por IA? | No | **E1.** Sin texto de IA apreciable |
| b | ¿Hay partes cuyo origen el autor no puede aclarar? | Sí | **E2.** El autor no puede separarlas |
| c | ¿Hay texto del autor, o cambios apreciables en el texto generado? | Sí | **E3.** Texto del autor con texto de IA, revisado o no |
| | | No | **E4.** Prosa generada casi por completo |

«Apreciable» sigue el criterio *de minimis* de la Oficina [6]. Es una valoración y no un porcentaje, así que una
implementación NO DEBE decidirlo a partir de una nota.

### 11.3 Texto propuesto

*Informativo.* Los nombres de los campos varían entre formularios. Los textos se dan en inglés porque la
solicitud se presenta en inglés.

| Caso | Author Created | Material Excluded | New Material Included |
|---|---|---|---|
| **E1** | Text | *(en blanco)* | *(en blanco)* |
| **E2** | Sin texto automático. Decir con verdad que la obra contiene material generado por IA que el autor no puede separar del todo, y contar con que la Oficina escriba | | |
| **E3** | Text; *revisions to AI-generated text*, si las hay | *Some text generated by artificial intelligence* | Lo mismo que en *Author Created* |
| **E4** | Solo una selección, coordinación o disposición creativa, si existe | *Text generated by artificial intelligence* | Lo mismo que en *Author Created* |

Si la biblia se registró antes en la Oficina y una parte apreciable reaparece en la obra, la solicitud de la
obra también excluye el material ya registrado y cita su número. Esto se apoya en las reglas de la Oficina
para limitar una solicitud. Aplicarlo a una biblia y su novela es la lectura de esta especificación y está pendiente de
revisión legal.

### 11.4 Declaración de apoyo

DEBERÍA incluirse una declaración de una página, para que el autor la guarde y la envíe solo si la Oficina
pregunta. Explica, momento a momento, qué hizo el autor, qué hizo la IA, qué se conservó y qué
pruebas hay, con su etiqueta y su fecha. NO DEBE incluir instrucciones ni texto inédito salvo que el autor los añada.

## 12. Verificación sin conexión con el emisor

Hacen falta el sobre, el fichero sellado y los ficheros de prueba. No se necesita ninguna cuenta ni contacto con
el emisor.

1. Calcular el SHA-256 de los bytes del fichero y compararlo con `record.file_hash`.
2. Canonicalizar `record` (§7.2), calcular el SHA-256 y compararlo con `record_hash`.
3. Validar cada prueba de fecha contra `record_hash` (§8.3).
4. Si hay `link`, repetir el paso 2 con el sobre de la biblia enlazada y comparar las huellas.
5. Si hay `previous`, repetir el paso 2 con esa versión.
6. Si se entregan los recuentos de unidades, recalcular las notas con el método indicado.

| Resultado | Significado |
|---|---|
| Los pasos 1 a 3 se cumplen | Este fichero y esta ficha exactos existían en la fecha probada |
| Falla el paso 1 | Es otro fichero, u otra versión. No prueba un fraude |
| Falla el paso 2 | La ficha se alteró después de sellarla |
| El paso 3 no tiene ninguna prueba confirmada | El registro es provisional |

Comprobar una prueba de OpenTimestamps requiere las cabeceras de los bloques de Bitcoin, y comprobar un sello
cualificado requiere la lista de confianza. Las dos cosas se obtienen sin el emisor y pueden guardarse para más
adelante.

## 13. Privacidad

1. El manuscrito, la biblia, las fichas, las instrucciones y el historial DEBEN quedarse en el ordenador del
   autor salvo que el autor los exporte.
2. Una página pública muestra, por defecto, solo la huella de la ficha, las pruebas de fecha, el tipo, la
   versión y el estado.
3. El título, los créditos y cada nota se publican solo con permiso del autor, dado campo a campo.
4. Si se publica una nota de un registro, DEBEN publicarse con ella su intervalo, sus unidades y su
   etiqueta.
5. El autor PUEDE mantener reservado el título hasta la publicación sin que afecte a la fecha.
6. Los prestadores de sellos y los registros públicos reciben solo una huella. Una huella en Bitcoin no puede
   borrarse, así que NO DEBE calcularse directamente a partir de datos personales; para eso está el `nonce` de
   §7.1.

## 14. Superficie de ataque

*Informativo.* Un sistema que no publica sus límites no puede auditarse.

| Ataque | Respuesta | ¿Se impide? |
|---|---|---|
| Pegar texto generado como propio | El texto pegado queda sin registrar y ensancha el intervalo; el mínimo no sube | Se ve, no se impide |
| Teclear a mano un texto generado | No se distingue de escribir. El ritmo de tecleo no se usa como prueba | **No** |
| Generar la biblia fuera y traerla | `received_finished`: sin nota, solo una declaración | Sí, en cuanto a la nota |
| Sellar la biblia después de generar la novela | Aviso en los dos certificados, según los eventos anotados | Si la generación se registró |
| Marcar como `dictated` contenido de la IA | Exige la huella de la instrucción conservada, que puede pedirse en una disputa | Se atenúa |
| Partir o rellenar fichas para subir la media | Se muestra el número de fichas; todas pesan lo mismo, así que rellenar sigue siendo posible | **En parte** |
| Cambiar sinónimos para bajar *s* | `lcs-word-1` los cuenta como cambios. El límite se publica | **No** |
| Enseñar solo la mejor nota | §13(4) exige su intervalo, unidades y etiqueta | En parte |
| Antedatar un registro | Las pruebas externas acotan la fecha | Sí, desde la prueba en adelante |
| Reescribir el historial local antes de sellar | Solo se detecta frente a copias o huellas anteriores; sellar pronto reduce el margen | En parte |
| El emisor desaparece o actúa mal | Las pruebas se verifican sin el emisor | Sí, en cuanto a fecha e integridad |

## 15. Conformidad

Una implementación será **conforme con AWAP 3.0** si:

1. cumple AWAP 2.0 salvo en lo que este documento sustituye ([§16](#16-migración-desde-la-20));
2. registra la biblia y la obra por separado y las enlaza como en §3.3;
3. anota los eventos de §4 sin permitir cambios y muestra las propuestas descartadas;
4. asigna los orígenes como en §5 y publica su método de similitud;
5. calcula las tres notas como en §6, supera todos los casos de
   [`score-vectors-3.0.json`](examples/score-vectors-3.0.json) y no produce ninguna cifra global;
6. sella las fichas como en §7 y obtiene al menos una prueba externa confirmada antes de llamar definitivo
   a un registro;
7. entrega al autor los ficheros de prueba y permite la verificación de §12;
8. emite las secciones de §10 con el texto fijo;
9. sigue §11 si ofrece textos para la USCO;
10. sigue §13.

Comportamientos que hay que probar además de los casos de las notas:

| Prueba | Resultado esperado |
|---|---|
| Biblia sellada después de la primera generación de prosa con IA | Aviso en los dos certificados |
| Cambiar un byte del fichero sellado | La verificación falla en el paso 1 |
| Cambiar un campo de la ficha | La verificación falla en el paso 2 |
| Los servidores del emisor están caídos | La fecha y la integridad se verifican igual |
| Solo hay una prueba de OpenTimestamps pendiente | El estado sigue en `provisional` |
| Se sella una versión nueva | La anterior pasa a `superseded` y se sigue verificando |

## 16. Migración desde la 2.0

| 2.0 | 3.0 |
|---|---|
| Historial, sellado, cadena de versiones, declaración de origen, verificación sin conexión | Se mantienen |
| Prohibición de un porcentaje único de humanidad | Se mantiene |
| Un registro por obra | Biblia y obra, enlazadas |
| HAS y MAS | Los sustituyen tres notas |
| Cifra de cobertura (0–100) | La sustituyen la fecha de inicio y el punto de entrada |
| Cuadrantes Q1–Q4 | Desaparecen |
| Bandas de 10 | Las sustituyen intervalos que salen de los datos |
| `JSON.stringify` como forma canónica | RFC 8785 |
| Anclaje en el registro público del emisor | Ya no basta; hace falta una prueba externa |
| Texto fijo de la sección 7 | Lo sustituye el texto de §10 |

**Por qué cambian las notas.** El HAS sumaba siete señales con pesos fijados por criterio y mezclaba la planificación
con la prosa. Con la prosa generada por completo, las demás señales todavía podían reunir 10 de los 18
puntos, una nota de 56. En la 3.0 cada nota mide una sola cosa y no hay pesos que discutir.

Los certificados emitidos con la 2.0 siguen siendo válidos como certificados 2.0. NO DEBEN recalcularse,
cambiar de etiqueta ni compararse con notas de la 3.0.

## 17. Puntos abiertos

Los comentarios son bienvenidos en las incidencias del repositorio.

1. **Revisión legal.** La relación entre una biblia registrada y su novela, y los textos de §11, necesitan la
   revisión de un abogado estadounidense de derechos de autor. No se han estudiado otras jurisdicciones.
2. **Método de similitud.** `lcs-word-1` es una propuesta. Hay que probarlo con revisiones reales y en lenguas que no
   separan las palabras con espacios.
3. **Campos de las fichas.** Todavía no hay una lista común de campos por ficha. Hasta que la haya, las notas de
   implementaciones distintas no son comparables en concepción y dirección.
4. **Formato de la credencial.** La credencial JSON-LD de la 2.0, §8.4, debe adaptarse al sobre de §7.2.
5. **Traducciones oficiales** del texto fijo, empezando por el español.
6. **Otros géneros.** El modelo se pensó para la novela. La no ficción no tiene guion de escenas y necesita su
   propia definición de dirección.

## 18. Referencias

1. [17 U.S.C. § 103](https://www.law.cornell.edu/uscode/text/17/103), *Subject matter of copyright:
   Compilations and derivative works*.
2. [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785), *JSON Canonicalization Scheme (JCS)*.
3. [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161), *Internet X.509 Public Key Infrastructure Time-Stamp
   Protocol (TSP)*.
4. [Reglamento (UE) n.º 910/2014](https://eur-lex.europa.eu/eli/reg/2014/910/oj) (eIDAS), artículos 41 y 42, con
   sus modificaciones.
5. [OpenTimestamps](https://opentimestamps.org/).
6. U.S. Copyright Office, [*Copyright Registration Guidance: Works Containing Material Generated by
   Artificial
   Intelligence*](https://www.federalregister.gov/documents/2023/03/16/2023-05321/copyright-registration-guidance-works-containing-material-generated-by-artificial-intelligence),
   88 Fed. Reg. 16190 (16 de marzo de 2023).
7. U.S. Copyright Office, [*Copyright and Artificial Intelligence, Part 2:
   Copyrightability*](https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-2-Copyrightability-Report.pdf)
   (enero de 2025).

---

© 2026 Rais Busom · CC BY 4.0. Citar como: *Busom, R. — Open AWAP 3.0: Augmented Writing Audit Protocol,
borrador 1 (2026).*
