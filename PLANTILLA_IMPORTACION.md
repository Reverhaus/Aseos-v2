# Plantilla de importación · Aseo y Menús

Este documento explica cómo transformar un listado informal de residentes,
zonas y funciones en el JSON exacto que acepta el panel
**Gestión → Datos → Importar** de la PWA *Aseo y Menús*.

**Regla principal: genera un parche salvo que el usuario pida restaurar o
sustituir todos sus datos.** Si te pasa una planta nueva, una zona o una
función, el JSON incluye solo esa parte: al importarlo en modo
«Añadir / actualizar sin borrar» se suma a lo que ya hay (por ejemplo, la
3ª planta nueva no toca la 2ª planta que ya tiene en la app).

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
              "menuDesayuno": "cafe" | "cacao" | "turmix",
              "menuComida":   "turmix" | "facil" | "basal",
              "menuMerienda": "cafe" | "cacao" | "turmix",
              "menuCena":     "turmix" | "facil" | "basal",
              "diabetico":    true | false
            }
          ]
        }
      ]
    }
  ]
}
```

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

El modo recomendado se dice **fuera del JSON**, en el texto que acompaña a
tu respuesta (ver §7). Dentro del JSON no va ningún campo de modo: el modo
lo elige el usuario en el panel al importar.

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
inventes y no los copies de otra exportación. En modo «Añadir / actualizar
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
| `menuDesayuno` | `"cafe"` \| `"cacao"` \| `"turmix"` | sí | Ver §4.5 |
| `menuComida` | `"turmix"` \| `"facil"` \| `"basal"` | sí | Ver §4.5 |
| `menuMerienda` | `"cafe"` \| `"cacao"` \| `"turmix"` | sí | Ver §4.5 |
| `menuCena` | `"turmix"` \| `"facil"` \| `"basal"` | sí | Ver §4.5 |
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

### 3.5 `diabetico`
- `true`  → el residente es diabético; la app lo marca con 🩸 en Menús y Gestión.
- `false` → no diabético (valor por defecto si el campo falta).

Es solo una marca rápida: la app **no** guarda notas de dieta ni observaciones.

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

Si no se especifica y la función se llama solo "Aseo", asume `"manana"` y
**avisa al usuario** de que lo has asumido.

### 4.3 Interpretar modalidad de ducha
Frases típicas:
- "ducha lunes miércoles y viernes", "L-X-V", "LXV" → `"L,X,V"`
- "ducha martes jueves y sábado", "M-J-S", "MJS" → `"M,J,S"`
- "todos los días" o "diario" → **no existe opción**, avisa. La app solo
  tiene dos modalidades fijas. Lo más cercano es preguntar al usuario.

Si un residente de mañana no tiene modalidad indicada:
- **No inventes.** Pregunta al usuario, o pon `"L,X,V"` por defecto y
  **marca ese residente como "revisar"** en tu respuesta.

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
solo a esa comida y deja la otra por defecto, avisando.

**Diabético**: "diabético/a", "diabetes", "dieta diabética" →
`"diabetico": true`. Sin indicación → `false`. No inventes notas de dieta:
la app no las guarda.

**Si un residente no tiene menús indicados**, asigna valores por defecto:
- `menuDesayuno: "cafe"`
- `menuComida:   "basal"`
- `menuMerienda: "cafe"`
- `menuCena:     "basal"`
- `diabetico:    false`

Y avisa al usuario de que lo has hecho.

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
  vigente ni generes las dos «por si acaso». En el texto que acompaña al
  JSON avisa de que, al analizar la importación, la app detectará el
  posible duplicado y pedirá resolverlo: **Mover aquí** (lo correcto si se
  ha mudado), Mantener ambas u Omitir el importado.
- **Exactos dentro del archivo**: nunca repitas la misma persona dos veces
  en la misma función. Si la fuente la trae repetida, déjala una vez y
  avísalo en el texto acompañante.
- Dos personas distintas con el mismo nombre: no las fusiones; déjalas con
  su habitación y avisa de la homonimia en el texto acompañante, porque la
  app puede pedir resolver un conflicto.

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
uno lleva su `tipo`/`alcance` y en el modo recomendado que se dice fuera
del JSON.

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
modalidad ni menús: se asumen `L,X,V`, café/basal/café/basal y se avisa en
el texto acompañante. La 2ª planta no aparece en el parche y no se toca.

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
- [ ] `menuDesayuno` y `menuMerienda` solo usan `"cafe"`, `"cacao"` o
      `"turmix"`; `menuComida` y `menuCena` solo `"turmix"`, `"facil"` o
      `"basal"`, cada comida por separado.
- [ ] `diabetico` es `true` o `false` (sin comillas), nunca `"sí"`/`"no"`.
- [ ] Cada persona tiene una sola grafía de nombre en todo el archivo;
      sus copias de mañana/tarde (y multi-función, solo si la fuente lo
      dice) comparten nombre, habitación y datos exactos, con IDs distintos.
- [ ] Nadie aparece dos veces en la misma función; quien se mudó va solo
      en su ubicación nueva, sin la vieja.
- [ ] Los nombres están en su capitalización natural (no TODO MAYÚSCULAS)
      y sin mojibake (`á`, no `\u00e1`).
- [ ] En el texto acompañante: modo de importación recomendado, conteos,
      valores asumidos, dudas/preguntas y avisos de posibles conflictos de
      duplicado (mudanzas, homónimos).

---

## 7. Qué devolver al usuario

Cuando entregues el JSON, incluye **fuera del JSON**:

1. **El JSON completo**, en un bloque de código, listo para pegar en
   **Gestión → Datos → Importar** (o guardar como `.json` y elegir el
   archivo).
2. **El modo de importación recomendado** según §1.1, en una frase clara:
   p. ej. «Importa en modo **Añadir / actualizar sin borrar**: es un parche
   de la 3ª planta y no toca la 2ª». Si es copia completa, avisa de que
   «Reemplazar todo» borra los datos actuales.
3. **Un resumen** con cuántas zonas, funciones y residentes has generado.
4. **Valores asumidos** por defecto (modalidad, menús, prioridad, planta…)
   y **dudas o información que falta**, para que la complete editando en la
   app o te la confirme.
5. **Avisos de duplicado**: quién se ha mudado de habitación/zona (la app
   pedirá resolver el conflicto al analizar; lo correcto es «Mover aquí»),
   homónimos y repetidos que hayas deduplicado.

Ejemplo de respuesta:

> Es un **parche de la 3ª planta** (2 zonas, 3 funciones, 5 residentes).
> Impórtalo en **Gestión → Datos → Importar** en modo
> **Añadir / actualizar sin borrar** y pulsa **Analizar** antes de aplicar;
> tu 2ª planta no se toca.
>
> **Valores asumidos**: a Antonio Ruiz, modalidad `L,X,V` y menús
> café/basal/café/basal.
>
> **Aviso**: María López venía también en la lista de la 2ª planta; en el
> parche va solo en la 3ª, así que la app te pedirá resolver el duplicado:
> elige **Mover aquí**.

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
| Decir el modo de importación dentro del JSON | No existe ese campo: se recomienda fuera, en el texto acompañante (§7) |