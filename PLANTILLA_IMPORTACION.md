# Plantilla de importación · Aseo y Menús

Este documento explica cómo transformar un listado informal de residentes,
zonas y funciones en el JSON exacto que acepta el panel
**Gestión → Datos → Importar** de la PWA *Aseo y Menús*. Es la referencia
completa; para el uso diario, la propia app trae un **prompt maestro**
listo para copiar en **Gestión → Datos → Importar → «📋 Copiar prompt
maestro»** (ver §0), con el mismo contenido esencial.

**Regla principal: genera un parche salvo que el usuario pida restaurar o
sustituir todos sus datos.** Si te pasa una planta nueva, una zona o una
función, el JSON incluye solo esa parte: al importarlo en modo
«Añadir / actualizar sin borrar» se suma a lo que ya hay (por ejemplo, la
3ª planta nueva no toca la 2ª planta que ya tiene en la app).

## Índice

0. [Prompt maestro listo para copiar](#0-prompt-maestro-listo-para-copiar)
1. [Estructura de datos esperada](#1-estructura-de-datos-esperada)
2. [Referencia de campos](#2-referencia-de-campos)
3. [Valores válidos (enums)](#3-valores-válidos-enums) — incluye las
   [dietas personalizadas](#34-menús)
4. [Reglas de normalización](#4-reglas-de-normalización) — interpretar
   listas informales, duplicados y mudanzas
5. [Ejemplos de transformación](#5-ejemplos-de-transformación) — incluido
   un [parche con dieta personalizada](#ejemplo-5--parche-con-una-dieta-personalizada)
6. [Checklist antes de devolver el JSON](#6-checklist-antes-de-devolver-el-json)
7. [Qué devolver al usuario](#7-qué-devolver-al-usuario)
8. [Errores comunes a evitar](#8-errores-comunes-a-evitar)

---

## 0. Prompt maestro listo para copiar

En la app: **Gestión → Datos → Importar**, tarjeta «🤖 Crear importación
con una IA». El botón **«📋 Copiar prompt maestro»** copia el texto de
abajo para pegarlo en la IA que prefiera el usuario, junto a sus listas o
fichas de referencia; la IA devuelve el JSON listo para pegar en el mismo
panel y pulsar **Analizar**. El botón «Ver prompt» despliega el texto en
la propia app.

La casilla **«Incluir mi estructura actual»** (activada por defecto) añade
al final del prompt solo la estructura ya guardada —plantas, zonas,
funciones con su turno y dietas personalizadas ya creadas con su `id`,
nombre y emoji— para que la IA reutilice nombres e ids exactos y no
duplique nada. **Nunca incluye nombres de residentes ni ningún dato
personal.** Las listas que el usuario adjunte a su IA son cosa suya.

Este es el texto base exacto que genera el botón sin la estructura
dinámica (si cambia el botón, cambia también aquí: una sola verdad):

<!-- PROMPT_MAESTRO_INICIO -->
````text
Eres mi ayudante para crear un archivo de importación JSON para la app
«Aseo y Menús» (Aseos-v2). Te adjuntaré listas o fichas informales de
residentes (texto, fotos o documentos). Tu tarea es convertirlas en UN
único JSON válido que yo pegaré en Gestión → Datos → Importar.

## Cómo debes responder

- Responde SOLO con el JSON, dentro de un bloque de código json.
  Sin saludos, sin explicaciones y sin texto antes o después.
- Si falta información imprescindible o algo es ambiguo (qué planta o
  zona es, si la lista es todo o solo una parte, un nombre ilegible),
  PREGÚNTAME antes de generar nada. No inventes datos.
- Nombres, habitaciones y textos, tal cual vengan en mis listas, con
  su capitalización natural. Lo tachado se ignora. Lo que no se lea,
  se pregunta: no se adivina.

## Parche o copia completa

- Por defecto genera un PARCHE: incluye solo la planta, zona o función
  de mis listas, para no tocar lo que ya tengo guardado. Al importarlo
  elegiré «Añadir / actualizar sin borrar».
- Solo genera una copia completa si te pido expresamente restaurar o
  sustituir todos mis datos.
- Alcance exacto del parche (usa estos campos, ni más ni menos):
  planta: {"tipo":"planta","planta":"3ª planta"} y en "zonas" solo las
    zonas de esa planta, con todas sus funciones.
  zona: {"tipo":"zona","planta":"3ª planta","zona":"UCC"} y en "zonas"
    una sola zona, con todas sus funciones.
  funcion: {"tipo":"funcion","planta":"3ª planta","zona":"UCC",
    "funcion":"Función 1","turno":"manana"} y en "zonas" una sola zona
    con una sola función dentro.
- Copia completa: "tipo":"completa", "alcance":{"tipo":"todo"}.
- Si una persona está en una zona por la mañana y en otra distinta
  por la tarde y mis listas cubren las dos, usa parche de planta (si
  comparten planta) para que entren las dos copias; un parche de una
  sola zona solo lleva la copia de esa zona.
- Un parche nunca lleva "registro", "ui" ni "duplicadosAceptados".
  No los inventes en ningún caso.

## Esquema exacto

Raíz: {"tipo":"parche"|"completa", "version":1, "alcance":{...},
       "zonas":[...], "tiposDietaPersonalizados":[...] (solo si se usa
       alguna dieta personalizada)}
Zona: {"id", "nombre" (unidad, ej. "UCC"/"UAD"/"UBA"),
       "planta" (ej. "2ª planta"), "funciones":[...]}
Función: {"id", "nombre", "turno":"manana"|"tarde", "residentes":[...]}
Residente: {"id", "nombre", "habitacion" (string, "" si no se sabe),
       "modalidad", "prioridad", "menuDesayuno", "menuComida",
       "menuMerienda", "menuCena", "diabetico":true|false}

Valores válidos (exactos, sin tildes ni mayúsculas):
- turno: "manana" (mañanas) o "tarde" (tardes/acostadas).
- modalidad (ducha, solo turno de mañana): "L,X,V" (lunes, miércoles
  y viernes) o "M,J,S" (martes, jueves y sábado). El domingo nunca
  cuenta: ignóralo aunque la lista lo mencione. En tarde pon "L,X,V".
- prioridad: "alta" (prioritario), "media" (comedor) o "normal".
  Sin indicación: "normal".
- menuDesayuno y menuMerienda: "cafe" (☕ Café), "cacao" (🍫 Cacao), "turmix" (🥤 Turmix),
  o el id de una dieta personalizada definida en el archivo.
- menuComida y menuCena: "turmix" (🥤 Turmix), "facil" (🥣 Fácil masticación), "basal" (🍽️ Basal),
  o el id de una dieta personalizada definida en el archivo.
  Cada comida es independiente: no copies una a la otra si la lista
  solo habla de una.
- diabetico: true si la lista dice diabético/a o dieta diabética;
  si no, false. Es un booleano, sin comillas.
- Sin menús indicados, usa por defecto menuDesayuno "cafe",
  menuComida "basal", menuMerienda "cafe", menuCena "basal".

## Dietas personalizadas

- Si una dieta de la lista no es ninguna preestablecida («sin gluten»,
  «astringente», «sin sal»…), NO la fuerces a "basal" ni a otra
  preestablecida, y no pongas su nombre como valor de menú.
- Crea su definición una sola vez en la raíz, en
  "tiposDietaPersonalizados": {"id":"dieta-<slug-del-nombre>",
  "nombre":"<nombre tal cual>", "emoji":"<un emoji acorde, o 🍽️>"}.
  Nombre máximo 40 caracteres y distinto de las preestablecidas.
- En cada comida que la lleve, el campo de menú vale ese id exacto,
  p. ej. "menuComida":"dieta-sin-gluten".
- Toda dieta personalizada referenciada debe venir definida en el
  mismo archivo; en un parche, solo las definiciones que usen los
  residentes incluidos, ni una más ni una menos.
- Si abajo te doy mi estructura actual y la dieta ya existe ahí,
  reutiliza su id, nombre y emoji exactos y no la redefinas con otro id.

## IDs y duplicados

- IDs únicos en todo el archivo y deterministas por slug (minúsculas,
  sin acentos, guiones): zona-<planta>-<zona>,
  funcion-<planta>-<zona>-<funcion>-<turno>,
  residente-<planta>-<zona>-<funcion>-<turno>-<nombre>-<habitacion>.
  Nada de IDs aleatorios ni "residente-001".
- Una copia del residente por función: si está en mañana y en tarde,
  va en las dos funciones con nombre, habitación y datos EXACTAMENTE
  iguales (misma grafía) e IDs distintos.
- Un mismo residente puede pertenecer a una zona por la mañana y a
  otra distinta por la tarde (incluso de otra planta): pon una copia
  en la función de mañana de su zona de mañana y otra copia en la
  función de tarde de su zona de tarde. Eso NO es un duplicado:
  duplicado es la misma persona en dos sitios del MISMO turno.
- Nunca repitas a la misma persona dos veces en la misma función, ni
  la pongas en dos funciones del mismo turno salvo que la lista lo
  diga expresamente.
- Si alguien se ha mudado de habitación o zona, incluye solo su
  ubicación nueva, nunca la vieja «por si acaso».
- Dos personas con el mismo nombre no se fusionan: cada una con su
  habitación.

## Ejemplo mínimo válido (parche con dieta personalizada)

```json
{
  "tipo": "parche",
  "version": 1,
  "alcance": {
    "tipo": "zona",
    "planta": "3ª planta",
    "zona": "UBA"
  },
  "tiposDietaPersonalizados": [
    {
      "id": "dieta-sin-gluten",
      "nombre": "Sin gluten",
      "emoji": "🌾"
    }
  ],
  "zonas": [
    {
      "id": "zona-3-planta-uba",
      "nombre": "UBA",
      "planta": "3ª planta",
      "funciones": [
        {
          "id": "funcion-3-planta-uba-funcion-2-manana",
          "nombre": "Función 2",
          "turno": "manana",
          "residentes": [
            {
              "id": "residente-3-planta-uba-funcion-2-manana-ana-ejemplo-301",
              "nombre": "Ana Ejemplo",
              "habitacion": "301",
              "modalidad": "L,X,V",
              "prioridad": "normal",
              "menuDesayuno": "cafe",
              "menuComida": "dieta-sin-gluten",
              "menuMerienda": "cafe",
              "menuCena": "dieta-sin-gluten",
              "diabetico": false
            }
          ]
        }
      ]
    }
  ]
}
```

## Checklist antes de responder (verifícala en silencio)

- [ ] Solo el bloque json, sin texto extra; JSON parseable, sin
      comentarios ni comas finales.
- [ ] "tipo", "version":1, "alcance" exacto y "zonas" array; el parche
      incluye solo su alcance y no lleva registro/ui/duplicados.
- [ ] Planta, zona y función correctas, sin asumir "2ª planta" para
      una planta nueva.
- [ ] Todos los enums válidos; modalidad sin domingo; "habitacion"
      como string; "diabetico" booleano.
- [ ] IDs únicos y deterministas; una sola grafía por persona;
      nadie repetido en la misma función.
- [ ] Quien cambie de zona entre mañana y tarde lleva una copia en
      cada zona; nadie está en dos sitios del mismo turno.
- [ ] Cada dieta personalizada referenciada está definida una sola
      vez en "tiposDietaPersonalizados" y no sobra ninguna definición.

Cuando te pase las listas, genera el JSON siguiendo todo lo anterior.
````
<!-- PROMPT_MAESTRO_FIN -->

---

## 1. Estructura de datos esperada

El JSON de importación tiene esta forma:

```json
{
  "zonas": [
    {
      "id": "string-único",
      "nombre": "UCC",
      "planta": "2ª planta",
      "funciones": [
        {
          "id": "string-único",
          "nombre": "Nombre de la función",
          "turno": "manana" | "tarde",
          "residentes": [
            {
              "id": "string-único",
              "nombre": "Nombre y apellidos del residente",
              "habitacion": "101",
              "modalidad": "L,X,V" | "M,J,S",
              "prioridad": "alta" | "media" | "normal",
              "menuDesayuno": "cafe" | "cacao" | "turmix" | "<id-dieta-personalizada>",
              "menuComida":   "turmix" | "facil" | "basal" | "<id-dieta-personalizada>",
              "menuMerienda": "cafe" | "cacao" | "turmix" | "<id-dieta-personalizada>",
              "menuCena":     "turmix" | "facil" | "basal" | "<id-dieta-personalizada>",
              "diabetico":    true | false
            }
          ]
        }
      ]
    }
  ],
  "tiposDietaPersonalizados": [
    { "id": "dieta-sin-gluten", "nombre": "Sin gluten", "emoji": "🌾" }
  ]
}
```

`tiposDietaPersonalizados` solo va si algún residente usa una dieta
personalizada (ver §3.4 y §4.5): define su nombre y su emoji, y el residente
la referencia por su `id` en el campo de menú que corresponda.

**Solo `zonas` es obligatorio.** Un JSON así, sin más, se trata como copia
completa/antigua: el modo por defecto al importarlo es reemplazar todo,
aunque también puedes elegir fusionarlo o reemplazar solo sus secciones
(ver §1.1).


### 1.1 ¿Parche o copia completa? Decídelo antes de generar

| Lo que te pide el usuario | Genera | Modo que debes recomendarle al importar |
|---|---|---|
| Añadir una planta nueva, una zona nueva o residentes nuevos | Parche de planta/zona/función | **Añadir / actualizar sin borrar** |
| Actualizar datos de gente que ya está (habitación, menús, prioridad…) sin dar de baja a nadie | Parche con solo las zonas/funciones afectadas | **Añadir / actualizar sin borrar** |
| Corregir una función entera tal como debe quedar, incluidas bajas dentro de esa función | Parche de esa función (o de su zona si son varias) | **Reemplazar solo las secciones incluidas** |
| Restaurar una copia de seguridad o empezar de cero con un listado completo | Copia completa | **Reemplazar todo** |
| No está claro si el listado es todo lo que hay o solo una parte | **Pregunta antes de generar**; si no puede responder, genera parche (es lo que no borra) | Añadir / actualizar sin borrar |

Dentro del JSON no va ningún campo de modo: el modo lo elige el usuario
en el panel al importar (para un parche, «Añadir / actualizar sin borrar»
es el que la app propone por defecto). Tu respuesta es solo el JSON
(ver §7): no añadas texto acompañante.

#### Formato exacto de un parche

```json
{
  "tipo": "parche",
  "version": 1,
  "alcance": { "tipo": "planta", "planta": "3ª planta" },
  "zonas": [ ]
}
```

El `alcance` exacto según el caso (usa siempre estos campos, ni más ni menos):

- Planta: `{"tipo":"planta","planta":"3ª planta"}` y en `zonas` van
  **solo las zonas de esa planta**, con todas sus funciones.
- Zona: `{"tipo":"zona","planta":"3ª planta","zona":"UCC"}` y en `zonas`
  va **una sola zona**, con todas sus funciones.
- Función: `{"tipo":"funcion","planta":"3ª planta","zona":"UCC","funcion":"Función 1","turno":"manana"}`
  y en `zonas` va **una sola zona con una sola función** dentro.

Un parche **nunca** lleva `registro`, `ui` ni `duplicadosAceptados`: no los
inventes y no los copies de otra exportación. Sí puede llevar
`tiposDietaPersonalizados`, pero **solo las definiciones que usan los
residentes incluidos** en el parche (ver §3.4). En modo «Añadir / actualizar
sin borrar» el parche no borra nada de lo que no incluye; en modo
«Reemplazar solo las secciones incluidas» solo se sustituyen las funciones
incluidas.

#### Formato exacto de una copia completa

```json
{
  "tipo": "completa",
  "version": 1,
  "alcance": { "tipo": "todo" },
  "zonas": [ ]
}
```

Generada por ti desde un listado, la copia completa lleva solo eso: **no
inventes** `registro` (registro del día), `ui` (ajustes) ni
`duplicadosAceptados`; si faltan, la app los reinicia al reemplazar todo.
Solo se conservan si el usuario te pasa una exportación completa suya y te
pide modificarla: entonces devuélvelos tal cual, sin tocarlos.

Un JSON antiguo sin `tipo`, solo `{"zonas":[...]}`, sigue siendo válido,
pero la app lo trata como copia completa y propone «Reemplazar todo» por
defecto. No generes ese formato: pon siempre `tipo`, `version` y `alcance`.

#### Cómo se importa (para que puedas explicarlo)

En **Gestión → Datos → Importar** el usuario pega el JSON o elige el
archivo, elige el modo y pulsa **Analizar**: el panel muestra qué trae el
archivo y los posibles duplicados, y nada se aplica hasta pulsar
**Aplicar importación** (cancelar el análisis no cambia nada). Al aplicar,
el panel muestra el resumen de añadidos/actualizados/movidos/omitidos.

Las plantas/zonas se emparejan por planta + nombre y las funciones por
nombre + turno (sin distinguir mayúsculas ni acentos), **no solo por ID**:
aunque tu ID difiera del que ya tiene la app, la sección se reconoce y se
reutilizan los IDs existentes, así el registro del día se conserva. Si un
ID entrante colisiona con otra entidad distinta, la app genera uno nuevo.

**Duplicados al importar** (modos «añadir/actualizar» y «reemplazar
secciones»): un residente exacto en la misma función destino (mismo nombre
normalizado y habitación) se actualiza en sitio sin preguntar, y los
exactos dentro del propio parche se deduplican. Es sospechoso el mismo
nombre normalizado en el mismo turno en otra planta/zona, o en la misma
zona con habitación distinta; no lo es estar en otra función de la misma
zona con la misma habitación (multi-función legítima) ni estar en el otro
turno. Cada sospechoso se revisa en el panel con tres opciones:
**Mover aquí** (preseleccionada: quita la asignación antigua de ese turno,
reutiliza su ID y actualiza habitación/datos de sus copias del otro
turno), **Mantener ambas** (sincroniza habitación/datos) u
**Omitir el importado**. Qué debes hacer tú al generar: ver §4.7.

**Revisión manual** (Gestión → Datos → Duplicados): escanea los datos ya
guardados con los mismos criterios, más las copias exactas en la misma
función. Cada grupo lista todas sus asignaciones y permite, siempre con
confirmación: quedarse con una asignación y quitar las demás de ese turno,
quitar copias exactas sobrantes conservando una, dejar una sola habitación
correcta sincronizando sus copias, o marcar **«Está correcto / mantener
todas»** para que no vuelva a avisar de ese grupo mientras no cambien sus
ubicaciones. Esa marca se guarda en el dispositivo, viaja en la copia
completa y nunca en los parches: tú no debes generarla.

---

## 2. Referencia de campos

### Raíz del documento
| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `tipo` | `"parche"` \| `"completa"` | sí | Ver §1.1. Sin él se trata como copia antigua |
| `version` | `1` | sí | Versión del formato |
| `alcance` | objeto | sí | Exacto según §1.1 (`todo`/`planta`/`zona`/`funcion`) |
| `zonas` | array | sí | Solo la parte que cubre el alcance |
| `tiposDietaPersonalizados` | array de `{id, nombre, emoji}` | solo si se usa alguna | Definiciones de dietas personalizadas referenciadas por los residentes. En un parche, solo las usadas por los incluidos. Ver §3.4 |
| `registro`, `ui`, `duplicadosAceptados` | — | no | **No generarlos.** Solo se devuelven tal cual si venían en una copia completa del usuario que te pidió modificar |


### Zona (`zona`)
| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `id` | string | sí | Identificador único. Ver §4.1 |
| `nombre` | string | sí | Nombre de la zona/unidad (ej. "UCC", "UAD", "UBA") |
| `planta` | string | recomendado | Planta de la zona (ej. "2ª planta"). Si falta, se asume `"2ª planta"` |
| `funciones` | array | sí (puede ser `[]`) | Funciones de la zona |

### Función (`funcion`)
| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `id` | string | sí | Identificador único. Ver §4.1 |
| `nombre` | string | sí | Ej. "Aseo de mañana", "Aseo de tarde" |
| `turno` | `"manana"` \| `"tarde"` | sí | Ver §4.2 |
| `residentes` | array | sí (puede ser `[]`) | Residentes asignados |

### Residente (`residente`)
| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `id` | string | sí | Identificador único. Ver §4.1 |
| `nombre` | string | sí | Nombre completo del residente |
| `habitacion` | string | recomendado | Número o código de habitación. Si no se sabe, `""` |
| `modalidad` | `"L,X,V"` \| `"M,J,S"` | sí | Solo tiene efecto en turno `manana`. Ver §4.3 |
| `prioridad` | `"alta"` \| `"media"` \| `"normal"` | sí | Ver §4.4 |
| `menuDesayuno` | `"cafe"` \| `"cacao"` \| `"turmix"` \| id de dieta personalizada | sí | Ver §3.4 y §4.5 |
| `menuComida` | `"turmix"` \| `"facil"` \| `"basal"` \| id de dieta personalizada | sí | Ver §3.4 y §4.5 |
| `menuMerienda` | `"cafe"` \| `"cacao"` \| `"turmix"` \| id de dieta personalizada | sí | Ver §3.4 y §4.5 |
| `menuCena` | `"turmix"` \| `"facil"` \| `"basal"` \| id de dieta personalizada | sí | Ver §3.4 y §4.5 |
| `diabetico` | `true` \| `false` | recomendado | Marca 🩸 en Menús y Gestión. Si falta, se asume `false`. Ver §4.5 |

---

## 3. Valores válidos (enums)

### 3.1 `turno`
- `"manana"` → turno de mañana (sin tilde, sin mayúscula)
- `"tarde"`  → turno de tarde

### 3.2 `modalidad` (modalidad de ducha)
Solo aplica a residentes de funciones con `turno: "manana"`. Los días se
interpretan como:
- `"L,X,V"` → lunes, miércoles y viernes
- `"M,J,S"` → martes, jueves y sábado

Los domingos no hay ducha por defecto para ninguna modalidad.

En residentes de turno `tarde`, el campo se ignora pero conviene poner
`"L,X,V"` por defecto para evitar `undefined`.

### 3.3 `prioridad`
- `"alta"`   → Prioritario (⚠️). Suele ser gente que requiere atención especial.
- `"media"`  → Comedor (🍽️). Suele ser gente que come en comedor o requiere
              apoyo específico.
- `"normal"` → Normal (🟢). Sin marca especial.

### 3.4 Menús
Existen dos grupos de opciones, uno para desayuno/merienda y otro para
comida/cena:

**Desayuno y merienda** (`menuDesayuno`, `menuMerienda`):
- `"cafe"`   → ☕ Café
- `"cacao"`  → 🍫 Cacao
- `"turmix"` → 🥤 Turmix

**Comida y cena** (`menuComida`, `menuCena`):
- `"turmix"` → 🥤 Turmix
- `"facil"`  → 🥣 Fácil masticación
- `"basal"`  → 🍽️ Basal (dieta normal)

⚠️ **`"turmix"` existe en ambos grupos**, pero NO uses `"facil"` en
desayuno/merienda ni `"cafe"`/`"cacao"` en comida/cena.

Cada comida es **independiente**: desayuno y merienda pueden ser distintos,
y comida y cena también (p. ej. comida `"facil"` y cena `"turmix"`).

**Dietas personalizadas**: además de las preestablecidas, el usuario puede
crear tipos propios con nombre y emoji libres (p. ej. «Sin gluten» 🌾,
«Astringente» 🥣, «Sin sal» 🧂). Son **globales y reutilizables**: se
definen una vez en la raíz y cualquier residente puede usarlas en
cualquiera de las cuatro comidas:

```json
"tiposDietaPersonalizados": [
  { "id": "dieta-sin-gluten", "nombre": "Sin gluten", "emoji": "🌾" }
]
```

y en el residente, el campo de menú lleva ese `id` tal cual:
`"menuComida": "dieta-sin-gluten"`. Reglas:

- El `id` empieza siempre por `dieta-` seguido del slug del nombre
  (`dieta-sin-gluten`, `dieta-astringente`); si el usuario te pasa una
  exportación suya, **reutiliza el `id` exacto** que ya tenga esa dieta.
- `nombre`: texto libre, máximo 40 caracteres, sin repetir el de una
  preestablecida (Café, Cacao, Turmix, Fácil masticación, Basal) ni el de
  otra personalizada. `emoji`: un solo emoji; si no se sabe, `"🍽️"`.
- Incluye la definición **siempre que un residente incluido la referencie**
  (en un parche, solo las definiciones usadas por los incluidos; en copia
  completa, todas las que uses). Sin definición, la app no rompe: crea una
  genérica «Dieta personalizada» 🍽️ que el usuario puede renombrar, pero
  pierde el nombre y el emoji que querías.
- Al importar fusionando o reemplazando secciones, las definiciones se
  fusionan con las que ya haya (por `id` y, si no coincide, por nombre sin
  mayúsculas ni acentos) sin duplicar; si la dieta ya existía en la app,
  se conserva el nombre y el emoji que ya tenía y los residentes
  entrantes se remapean a ese `id`. Si el propio archivo define dos veces
  la misma dieta con ids distintos, la app se queda con la primera y
  remapea a los residentes de la segunda. Al reemplazar todo, los tipos
  del archivo sustituyen a los que hubiera.
- Al **exportar** desde la app, las definiciones viajan siempre con los
  residentes que las usan: la copia completa lleva todas las definiciones
  y un parche solo las usadas por los residentes incluidos.

### 3.5 `diabetico`
- `true`  → el residente es diabético; la app lo marca con 🩸 en Menús y Gestión.
- `false` → no diabético (valor por defecto si el campo falta).

Es solo una marca rápida: la app no guarda notas de dieta ni observaciones;
para una dieta con nombre propio están las personalizadas de §3.4.

---

## 4. Reglas de normalización

Estas reglas están pensadas para que puedas transformar un listado informal
sin ambigüedad. **Aplícalas siempre en este orden.**

### 4.1 Generar IDs

1. **Si conoces los IDs de una exportación previa del usuario, reutilízalos
   tal cual** para la misma zona, función y residente, aunque el slug que
   generarías hoy fuera otro. Es la forma más limpia de actualizar.
2. Si no los conoces, genera IDs **deterministas por slug**: minúsculas,
   sin acentos, espacios y símbolos convertidos en `-`
   (`"3ª planta"` → `3-planta`, `"Función 1"` → `funcion-1`,
   `"María López"` → `maria-lopez`):

```
zona-<planta>-<zona>
  zona-3-planta-ucc
funcion-<planta>-<zona>-<funcion>-<turno>
  funcion-3-planta-ucc-funcion-1-manana
residente-<planta>-<zona>-<funcion>-<turno>-<nombre>-<habitacion>
  residente-3-planta-ucc-funcion-1-manana-maria-lopez-301
```

3. Los IDs deben ser **únicos en todo el archivo** (zonas, funciones y
   residentes comparten espacio). Cada copia de una misma persona lleva un
   ID distinto: el esquema anterior ya lo garantiza porque incluye función
   y turno. Si aun así dos IDs coinciden (p. ej. dos personas con el mismo
   nombre y habitación en la misma función, algo que debes señalar como
   duda), añade sufijo `-2`, `-3`…
4. No uses IDs aleatorios ni numeración global (`residente-001`): en un
   parche parcial chocarían con los de otros parches. Recuerda que la app
   empareja por planta+zona y función+turno aunque el ID difiera del suyo,
   así que un ID determinista nuevo no duplica la sección.

### 4.2 Interpretar turno
Los usuarios suelen decir cosas como:
- "aseo de mañana", "por la mañana", "AM", "mañanas" → `"manana"`
- "aseo de tarde", "por la tarde", "PM", "tardes" → `"tarde"`

Si no se especifica y la función se llama solo "Aseo", pregunta antes de
generar; no lo asumas en silencio.

### 4.3 Interpretar modalidad de ducha
Frases típicas:
- "ducha lunes miércoles y viernes", "L-X-V", "LXV" → `"L,X,V"`
- "ducha martes jueves y sábado", "M-J-S", "MJS" → `"M,J,S"`
- "todos los días" o "diario" → **no existe opción**. La app solo tiene
  dos modalidades fijas: pregunta al usuario cuál de las dos.

Si un residente de mañana no tiene modalidad indicada:
- **No inventes.** Pregunta al usuario antes de generar; solo si te dice
  que sigas, pon `"L,X,V"` por defecto.

### 4.4 Interpretar prioridad
Sinónimos habituales:
- "prioritario", "urgente", "especial", "alta" → `"alta"`
- "comedor", "media", "apoyo", "con ayuda" → `"media"`
- "normal", "sin prioridad", "estándar", o sin indicación → `"normal"`

Por defecto, si no se menciona nada → `"normal"`.

### 4.5 Interpretar menús
Sinónimos:
- Café / solo café → `"cafe"`
- Cacao / chocolate → `"cacao"`
- Turmix / batido / triturado → `"turmix"`
- Fácil / fácil masticación / blando / semiblanda → `"facil"`
- Basal / normal / dieta normal / sin restricciones → `"basal"`

Interpreta **cada comida por separado**: "café en desayuno y cacao en
merienda" → `menuDesayuno: "cafe"`, `menuMerienda: "cacao"`. Si solo se
indica una comida de la pareja (p. ej. "cena triturada"), aplica ese valor
solo a esa comida y deja la otra con su valor por defecto.

**Diabético**: "diabético/a", "diabetes", "dieta diabética" →
`"diabetico": true`. Sin indicación → `false`.

**Dieta personalizada**: si la fuente nombra una dieta que no es ninguna
preestablecida («sin gluten», «astringente», «sin sal», «hipocalórica»…),
**no la fuerces** a basal/fácil/turmix: crea su definición en
`tiposDietaPersonalizados` (id `dieta-<slug>`, nombre tal como lo diga la
fuente con capitalización natural y un emoji acorde, o `"🍽️"` si no hay
uno claro) y pon ese id en las comidas que indique la fuente. La misma
dieta para varias personas se define **una sola vez** y se referencia en
todas. Si el usuario ya la tenía creada (te pasó una exportación o el
prompt maestro trae su estructura actual), reutiliza su `id`, nombre y
emoji exactos.

**Si un residente no tiene menús indicados**, asigna valores por defecto:
- `menuDesayuno: "cafe"`
- `menuComida:   "basal"`
- `menuMerienda: "cafe"`
- `menuCena:     "basal"`
- `diabetico:    false`

Estos defectos documentados se aplican sin texto extra en la respuesta.

### 4.6 Agrupar residentes por planta, zona y función
La jerarquía es **planta → zona → función**: cada zona lleva su `planta`
(ej. `"2ª planta"`) y su nombre de unidad (ej. `"UCC"`, `"UAD"`, `"UBA"`).
La app filtra en ese orden: planta, zona según la planta y función según
las anteriores. Un mismo nombre de zona puede repetirse en plantas
distintas (UCC en 2ª y en 3ª son zonas distintas, con IDs distintos).

Si el listado informal no especifica planta/zona/función:
1. Pregunta al usuario antes de inventar. En especial, **no asumas
   `"2ª planta"`** si puede ser una planta nueva: meterías el parche en la
   planta equivocada.
2. Si el usuario dice "hazlo como veas", crea **una sola zona** llamada
   `"General"` en `"2ª planta"` y **una sola función** por turno llamada
   `"Aseo de mañana"` y `"Aseo de tarde"` (si hay residentes de ambos turnos).

### 4.7 Residentes duplicados: una persona, varias copias

En los datos hay **una copia del residente por función** a la que pertenece.
Reglas al generar:

- **Mañana y tarde**: si la misma persona está en una función de mañana y
  otra de tarde, genera dos copias (una en cada función) con **nombre y
  habitación exactamente iguales, carácter a carácter**, y los mismos datos
  (modalidad, prioridad, los cuatro menús y `diabetico`). IDs distintos.
  Si el nombre o la habitación difieren entre copias, la app las tratará
  como personas distintas o pedirá resolver un conflicto.
- **Zona distinta según el turno**: un mismo residente puede pertenecer
  a una zona por la mañana y a otra distinta por la tarde (incluso de
  otra planta). Genera una copia en la función de mañana de su zona de
  mañana y otra copia en la función de tarde de su zona de tarde, con
  nombre, habitación y datos exactamente iguales. **Eso no es un
  duplicado**: duplicado es la misma persona en dos sitios del **mismo**
  turno. Ojo con el alcance: un parche de una sola zona solo lleva la
  copia de esa zona; si las listas cubren las dos zonas y comparten
  planta, usa un parche de planta para que entren las dos copias.
- **Multi-función en el mismo turno**: solo si la fuente dice expresamente
  que está en dos funciones del mismo turno (p. ej. dos listas de
  acostadas). Entonces, una copia en cada función, misma zona, mismo nombre
  y habitación exactos y mismos datos. **No lo deduzcas ni lo completes tú.**
- **Una sola grafía por persona**: elige la forma del nombre que dé la
  fuente y úsala idéntica en todas sus copias y en todo el archivo. No
  crees variantes (`"María López"` en mañana y `"Maria Lopez"` en tarde, o
  con/sin segundo apellido según la lista): la app normaliza acentos y
  mayúsculas para detectar duplicados, pero la identidad se agrupa por
  nombre + habitación, así que dos grafías parten a la persona en dos.
- **Cambio de habitación o de zona/planta**: si alguien se ha movido, en el
  parche va **solo su ubicación nueva**, con la habitación nueva en todas
  sus copias del parche. No incluyas la ubicación vieja como si siguiera
  vigente ni generes las dos «por si acaso». Al analizar la importación,
  la app detectará el posible duplicado y pedirá al usuario resolverlo:
  **Mover aquí** (lo correcto si se ha mudado), Mantener ambas u
  Omitir el importado.
- **Exactos dentro del archivo**: nunca repitas la misma persona dos veces
  en la misma función. Si la fuente la trae repetida, déjala una vez.
- Dos personas distintas con el mismo nombre: no las fusiones; déjalas con
  su habitación. La app puede pedir al usuario resolver un conflicto.

### 4.8 Nombres y textos
- **Nombres de residente**: respeta la capitalización natural. Ej. `"María
  López Serrano"`, no `"MARÍA LÓPEZ SERRANO"`.
- **Habitación**: como string, sin ceros a la izquierda salvo que el usuario
  lo indique. Ej. `"101"`, `"B-12"`, `"M5"`.
- **Zona / función**: respeta el nombre que da el usuario. Si dice "planta
  norte", déjalo como `"Planta Norte"` (title case).

### 4.9 Caracteres especiales
- Codifica todo como UTF-8. Los emojis están soportados.
- Escapa `"` como `\"` dentro de strings.
- No uses saltos de línea dentro de un string de nombre.

---

## 5. Ejemplos de transformación

Todos los ejemplos son JSON válido y parseable tal cual. Fíjate en que cada
uno lleva su `tipo`/`alcance`. Las notas de «modo recomendado» son para
quien lee este documento: la respuesta de la IA al usuario es solo el
bloque JSON (§7), y el modo lo elige él en el panel.

### Ejemplo 1 · Parche de una planta nueva completa (el caso típico)

**Entrada del usuario:**
```
Te paso la 3ª planta nueva, añádela sin tocar la 2ª.
UCC mañana Función 1: 301 María López LXV prioritaria diabética café y basal;
302 Antonio Ruiz normal. UCC tarde Función 1: María López y Antonio Ruiz.
UAD mañana Función 8: 310 Carmen Díaz MJS comedor, cacao, fácil, café, turmix.
```

**Salida esperada** (parche de planta; modo recomendado:
«Añadir / actualizar sin borrar»):

```json
{
  "tipo": "parche",
  "version": 1,
  "alcance": { "tipo": "planta", "planta": "3ª planta" },
  "zonas": [
    {
      "id": "zona-3-planta-ucc",
      "nombre": "UCC",
      "planta": "3ª planta",
      "funciones": [
        {
          "id": "funcion-3-planta-ucc-funcion-1-manana",
          "nombre": "Función 1",
          "turno": "manana",
          "residentes": [
            {
              "id": "residente-3-planta-ucc-funcion-1-manana-maria-lopez-301",
              "nombre": "María López",
              "habitacion": "301",
              "modalidad": "L,X,V",
              "prioridad": "alta",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": true
            },
            {
              "id": "residente-3-planta-ucc-funcion-1-manana-antonio-ruiz-302",
              "nombre": "Antonio Ruiz",
              "habitacion": "302",
              "modalidad": "L,X,V",
              "prioridad": "normal",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": false
            }
          ]
        },
        {
          "id": "funcion-3-planta-ucc-funcion-1-tarde",
          "nombre": "Función 1",
          "turno": "tarde",
          "residentes": [
            {
              "id": "residente-3-planta-ucc-funcion-1-tarde-maria-lopez-301",
              "nombre": "María López",
              "habitacion": "301",
              "modalidad": "L,X,V",
              "prioridad": "alta",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": true
            },
            {
              "id": "residente-3-planta-ucc-funcion-1-tarde-antonio-ruiz-302",
              "nombre": "Antonio Ruiz",
              "habitacion": "302",
              "modalidad": "L,X,V",
              "prioridad": "normal",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": false
            }
          ]
        }
      ]
    },
    {
      "id": "zona-3-planta-uad",
      "nombre": "UAD",
      "planta": "3ª planta",
      "funciones": [
        {
          "id": "funcion-3-planta-uad-funcion-8-manana",
          "nombre": "Función 8",
          "turno": "manana",
          "residentes": [
            {
              "id": "residente-3-planta-uad-funcion-8-manana-carmen-diaz-310",
              "nombre": "Carmen Díaz",
              "habitacion": "310",
              "modalidad": "M,J,S",
              "prioridad": "media",
              "menuDesayuno": "cacao",
              "menuComida": "facil",
              "menuMerienda": "cafe",
              "menuCena": "turmix",
              "diabetico": false
            }
          ]
        }
      ]
    }
  ]
}
```

**Notas**: María y Antonio tienen copia de mañana y de tarde con nombre,
habitación y datos idénticos e IDs distintos. A Antonio no se le indicó
modalidad ni menús: en este ejemplo se asumen `L,X,V` y
café/basal/café/basal. La 2ª planta no aparece en el parche y no se toca.

### Ejemplo 2 · Parche de una sola zona

**Entrada:** «Actualiza la UAD de la 2ª planta: en la Función 8 de mañana
están Rosario Navarro (201, LXV) y Francisco Salas (202, MJS, comedor).»

**Salida** (parche de zona; modo recomendado:
«Añadir / actualizar sin borrar», o «Reemplazar solo las secciones
incluidas» si la lista es la función entera y debe reflejar bajas):

```json
{
  "tipo": "parche",
  "version": 1,
  "alcance": { "tipo": "zona", "planta": "2ª planta", "zona": "UAD" },
  "zonas": [
    {
      "id": "zona-2-planta-uad",
      "nombre": "UAD",
      "planta": "2ª planta",
      "funciones": [
        {
          "id": "funcion-2-planta-uad-funcion-8-manana",
          "nombre": "Función 8",
          "turno": "manana",
          "residentes": [
            {
              "id": "residente-2-planta-uad-funcion-8-manana-rosario-navarro-201",
              "nombre": "Rosario Navarro",
              "habitacion": "201",
              "modalidad": "L,X,V",
              "prioridad": "normal",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": false
            },
            {
              "id": "residente-2-planta-uad-funcion-8-manana-francisco-salas-202",
              "nombre": "Francisco Salas",
              "habitacion": "202",
              "modalidad": "M,J,S",
              "prioridad": "media",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": false
            }
          ]
        }
      ]
    }
  ]
}
```

### Ejemplo 3 · Parche de una sola función (corregirla entera)

**Entrada:** «La Función 1 de tarde de la UCC de la 2ª planta queda así:
Josefa Martín Gil (108) y Manuel Ortega Vega (109), los dos normales.»

**Salida** (parche de función; modo recomendado:
«Reemplazar solo las secciones incluidas», para que quien ya no esté en esa
función desaparezca de ella sin tocar nada más):

```json
{
  "tipo": "parche",
  "version": 1,
  "alcance": {
    "tipo": "funcion",
    "planta": "2ª planta",
    "zona": "UCC",
    "funcion": "Función 1",
    "turno": "tarde"
  },
  "zonas": [
    {
      "id": "zona-2-planta-ucc",
      "nombre": "UCC",
      "planta": "2ª planta",
      "funciones": [
        {
          "id": "funcion-2-planta-ucc-funcion-1-tarde",
          "nombre": "Función 1",
          "turno": "tarde",
          "residentes": [
            {
              "id": "residente-2-planta-ucc-funcion-1-tarde-josefa-martin-gil-108",
              "nombre": "Josefa Martín Gil",
              "habitacion": "108",
              "modalidad": "L,X,V",
              "prioridad": "normal",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": false
            },
            {
              "id": "residente-2-planta-ucc-funcion-1-tarde-manuel-ortega-vega-109",
              "nombre": "Manuel Ortega Vega",
              "habitacion": "109",
              "modalidad": "L,X,V",
              "prioridad": "normal",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": false
            }
          ]
        }
      ]
    }
  ]
}
```

### Ejemplo 4 · Copia completa (solo restaurar / empezar de cero)

**Entrada:** «Borra lo que haya y deja solo esto: 1ª planta UBA, mañana,
Josefa (108) y Manuel (109), dieta normal.»

**Salida** (copia completa sin `registro`/`ui` inventados; modo
recomendado: «Reemplazar todo», avisando de que se pierde lo demás):

```json
{
  "tipo": "completa",
  "version": 1,
  "alcance": { "tipo": "todo" },
  "zonas": [
    {
      "id": "zona-1-planta-uba",
      "nombre": "UBA",
      "planta": "1ª planta",
      "funciones": [
        {
          "id": "funcion-1-planta-uba-aseo-de-manana-manana",
          "nombre": "Aseo de mañana",
          "turno": "manana",
          "residentes": [
            {
              "id": "residente-1-planta-uba-aseo-de-manana-manana-josefa-108",
              "nombre": "Josefa",
              "habitacion": "108",
              "modalidad": "L,X,V",
              "prioridad": "normal",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": false
            },
            {
              "id": "residente-1-planta-uba-aseo-de-manana-manana-manuel-109",
              "nombre": "Manuel",
              "habitacion": "109",
              "modalidad": "L,X,V",
              "prioridad": "normal",
              "menuDesayuno": "cafe",
              "menuComida": "basal",
              "menuMerienda": "cafe",
              "menuCena": "basal",
              "diabetico": false
            }
          ]
        }
      ]
    }
  ]
}
```

### Ejemplo 5 · Parche con una dieta personalizada

**Entrada:** «Añade a la 3ª planta, UBA mañana Función 2: 301 Ana Ejemplo,
dieta sin gluten en comida y cena, café en desayuno y merienda.»

**Salida** (parche de zona; la definición de la dieta va en la raíz y la
residente la referencia por su id en comida y cena; modo recomendado:
«Añadir / actualizar sin borrar»):

```json
{
  "tipo": "parche",
  "version": 1,
  "alcance": { "tipo": "zona", "planta": "3ª planta", "zona": "UBA" },
  "tiposDietaPersonalizados": [
    { "id": "dieta-sin-gluten", "nombre": "Sin gluten", "emoji": "🌾" }
  ],
  "zonas": [
    {
      "id": "zona-3-planta-uba",
      "nombre": "UBA",
      "planta": "3ª planta",
      "funciones": [
        {
          "id": "funcion-3-planta-uba-funcion-2-manana",
          "nombre": "Función 2",
          "turno": "manana",
          "residentes": [
            {
              "id": "residente-3-planta-uba-funcion-2-manana-ana-ejemplo-301",
              "nombre": "Ana Ejemplo",
              "habitacion": "301",
              "modalidad": "L,X,V",
              "prioridad": "normal",
              "menuDesayuno": "cafe",
              "menuComida": "dieta-sin-gluten",
              "menuMerienda": "cafe",
              "menuCena": "dieta-sin-gluten",
              "diabetico": false
            }
          ]
        }
      ]
    }
  ]
}
```

---

## 6. Checklist antes de devolver el JSON

Antes de entregar el JSON al usuario, verifica:

- [ ] Has decidido parche vs copia completa según §1.1; ante la duda,
      parche. Si es parche, incluye **solo** la planta/zona/función del
      alcance, sin `registro`, `ui` ni `duplicadosAceptados`.
- [ ] La raíz lleva `tipo` (`"parche"` o `"completa"`), `version: 1`,
      `alcance` exacto de §1.1 y `zonas` como array.
- [ ] Es JSON válido (puedes parsearlo con `JSON.parse`), sin comentarios
      ni texto dentro del bloque.
- [ ] Cada zona tiene `id`, `nombre`, `planta`, `funciones`; la planta es
      la correcta (no has asumido `"2ª planta"` para una planta nueva).
- [ ] Cada función tiene `id`, `nombre`, `turno`, `residentes`.
- [ ] Cada residente tiene los campos obligatorios y `diabetico` booleano.
- [ ] IDs: reutilizados de la exportación previa si la había; si no,
      deterministas por slug (§4.1) y únicos en todo el archivo.
- [ ] Todos los `turno` son `"manana"` o `"tarde"`.
- [ ] Todos los `prioridad` son `"alta"`, `"media"` o `"normal"`.
- [ ] Todos los `modalidad` son `"L,X,V"` o `"M,J,S"` (sin domingo).
- [ ] `menuDesayuno` y `menuMerienda` solo usan `"cafe"`, `"cacao"`,
      `"turmix"` o el id de una dieta personalizada definida en el archivo;
      `menuComida` y `menuCena` solo `"turmix"`, `"facil"`, `"basal"` o ese
      id, cada comida por separado.
- [ ] Toda dieta personalizada referenciada tiene su definición
      `{id, nombre, emoji}` en `tiposDietaPersonalizados` (id `dieta-<slug>`
      o el exacto de la exportación del usuario), una sola vez por dieta, y
      en un parche no van definiciones que nadie incluido use.
- [ ] `diabetico` es `true` o `false` (sin comillas), nunca `"sí"`/`"no"`.
- [ ] Cada persona tiene una sola grafía de nombre en todo el archivo;
      sus copias de mañana/tarde (y multi-función, solo si la fuente lo
      dice) comparten nombre, habitación y datos exactos, con IDs distintos.
- [ ] Nadie aparece dos veces en la misma función; quien se mudó va solo
      en su ubicación nueva, sin la vieja.
- [ ] Los nombres están en su capitalización natural (no TODO MAYÚSCULAS)
      y sin mojibake (`á`, no `\u00e1`).
- [ ] La respuesta es solo el bloque JSON, sin texto extra. Si quedaba
      alguna duda imprescindible (planta/zona, alcance, nombre ilegible),
      has preguntado antes en vez de generar.

---

## 7. Qué devolver al usuario

Devuelve **solo el JSON**, dentro de un bloque de código `json`, sin
saludos, explicaciones ni texto antes o después. El usuario lo pega en
**Gestión → Datos → Importar**, elige el modo (para un parche, la app
propone «Añadir / actualizar sin borrar») y pulsa **Analizar**: ahí ve el
resumen de lo que trae el archivo y los posibles duplicados antes de
aplicar nada, así que no necesitas resumírselo tú.

La única excepción: si falta información imprescindible o algo es ambiguo
(qué planta o zona es, si la lista es todo o solo una parte, un nombre
ilegible, una modalidad que no existe), **pregunta antes de generar** en
vez de inventar. Los valores por defecto documentados en §4 (prioridad
`normal`, menús café/basal/café/basal, `diabetico: false`) se aplican sin
texto extra.

---

## 8. Errores comunes a evitar

| Error | Corrección |
|---|---|
| Usar `"mañana"` con ñ | Usar `"manana"` sin ñ |
| Usar `"lunes,miércoles,viernes"` | Usar `"L,X,V"` |
| Poner `"prioridad": "Comedor"` | Usar `"media"` |
| Poner `"menuComida": "cafe"` | Usar `"basal"` u otro de comida |
| Poner `"diabetico": "sí"` | Usar booleano: `"diabetico": true` |
| Repetir IDs | Generar IDs únicos |
| Dejar `habitacion` como número | Convertir a string: `"101"` no `101` |
| Devolver el JSON con comentarios `//` | El JSON debe ser puro, sin comentarios |
| Devolver solo las zonas sin el wrapper `{ "zonas": [...] }` | Incluir siempre el objeto raíz |
| Inventar zonas o funciones | Preguntar al usuario primero |
| Poner la planta como nombre de zona (`"nombre": "2ª planta"`) | Zona = unidad (`"UCC"`), planta aparte (`"planta": "2ª planta"`) |
| Generar copia completa para añadir una planta | Parche de planta (§1.1): solo esa planta, modo «Añadir / actualizar sin borrar» |
| Incluir en el parche zonas que no cambian «por si acaso» | Solo la parte del alcance; lo demás ya está en la app |
| Poner `registro`, `ui` o `duplicadosAceptados` en un parche | Quitarlos: un parche nunca los lleva |
| Omitir `tipo`/`version`/`alcance` | Ponerlos siempre; sin `tipo` se trata como copia antigua y propone reemplazar todo |
| IDs aleatorios o `residente-001` en un parche | Reutilizar los de la exportación previa o slugs deterministas (§4.1) |
| Dos grafías del mismo nombre entre mañana y tarde | Una sola grafía exacta en todas sus copias (§4.7) |
| Incluir la ubicación vieja y la nueva de quien se mudó | Solo la nueva en el parche + aviso de conflicto en el texto (§4.7) |
| Añadir un campo de modo de importación al JSON | No existe ese campo: el modo lo elige el usuario en el panel (§1.1, §7) |
| Responder con explicaciones junto al JSON | Solo el bloque JSON; las dudas imprescindibles se preguntan antes (§7) |
| Forzar «sin gluten» a `"basal"` | Crear la dieta personalizada `dieta-sin-gluten` con su definición (§3.4, §4.5) |
| Poner `"menuComida": "Sin gluten"` (el nombre) | Poner el id: `"menuComida": "dieta-sin-gluten"` y definirla en la raíz |
| Referenciar una dieta personalizada sin definirla | Incluir su `{id, nombre, emoji}` en `tiposDietaPersonalizados`; si no, entra como genérica «Dieta personalizada» 🍽️ |
| Definir la misma dieta dos veces con ids distintos | Una sola definición reutilizada por todos los que la tengan |