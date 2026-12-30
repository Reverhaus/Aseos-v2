# 🧼 Aseo y Menús

PWA ligera para gestionar el **aseo diario** (mañana/tarde) y los **menús**
(desayuno, comida, merienda, cena) de residentes en residencias o centros
de día.

Funciona **sin conexión**, guarda los datos **solo en el dispositivo** y se
instala como app en móvil o tablet. No necesita servidor ni base de datos.

---

## ✨ Funcionalidades

- **Aseo de mañana y Acostada de tarde** con orden por prioridad, ducha o
  habitación. El turno elegido se mantiene al cambiar entre Aseo y Menús.
- **Filtros en cascada** planta → zona (UCC/UAD/UBA…) → función, y
  **buscador de residentes** en Aseo/Acostada y en Menús.
- **Menú superior compacto** que se despliega y encoge arrastrando el dedo
  en la zona verde (o tocando el asa); el listado se desplaza aparte.
- **Menús por turno** (desayuno/comida y merienda/cena) con grupos por tipo
  de dieta.
- **Swipe**: derecha marca completado/servido, izquierda **anula** la ficha
  (residente ausente, sin contar como servido); sobre un completado o anulado,
  deslizar a cualquier lado lo recupera.
- **Botón de ducha** que se marca por defecto si al residente le toca ducha
  hoy (L·X·V o M·J·S) y se puede desmarcar manualmente.
- **Incidencia** de deposición (💩).
- **Tema día/noche** que interpola con el deslizamiento del selector.
- **Gestión completa** de plantas, zonas, funciones y residentes con buscador de residentes.
- **Residente agrupado**: una sola ficha por persona, con todas sus funciones
  de mañana y de tarde (puede estar en varias del mismo turno). Puede
  pertenecer a una zona por la mañana y a otra distinta por la tarde: el
  editor tiene un selector «Planta · Zona» por turno, y en Gestión cada
  zona indica la función del otro turno con su zona.
- **Editor completo de residente** en apartado propio, con datos, funciones
  de mañana/tarde y alimentación separada: desayuno, comida, merienda y cena
  se eligen cada una por su lado, más marca de **diabético** (🩸) visible en
  Menús y en Gestión. Sin notas de dieta: es una chuleta rápida.
- **Dietas personalizadas**: además de las preestablecidas, en el editor se
  puede crear un tipo de dieta propio con el nombre que quieras y un emoji
  a elegir (rejilla táctil o cualquier emoji de tu teclado). Se crea una vez
  y queda disponible para todos los residentes en las cuatro comidas; se
  puede editar y borrar desde el mismo apartado de alimentación (borrar una
  que esté en uso se bloquea avisando de cuántos residentes la usan). En
  Menús aparece en la leyenda y en su grupo como cualquier otra dieta, y
  viaja en las exportaciones: la completa lleva todas las definiciones y un
  parche solo las que usan los residentes incluidos.
- **Panel Datos** (Gestión → Datos): exportar todo o un parche por
  planta/zona/función, importar fusionando sin borrar, reemplazando solo las
  secciones incluidas o reemplazando todo, con análisis previo y revisión de
  posibles duplicados; y revisión manual de duplicados sobre los datos
  guardados, con acciones confirmadas en el propio panel. Las dietas
  personalizadas viajan en la exportación/importación: la copia completa
  lleva todas sus definiciones y un parche solo las que usan los residentes
  incluidos.
- **Prompt maestro para una IA** (Gestión → Datos → Importar → «📋 Copiar
  prompt maestro»): copia un prompt completo para pegar en la IA que
  prefieras junto a tus listas o fichas; la IA devuelve el JSON de
  importación listo para pegar en el mismo panel. Puede incluir tu
  estructura actual (plantas, zonas, funciones y dietas personalizadas ya
  creadas, sin ningún residente) para que reutilice nombres e ids exactos.
  El mismo texto está en `PLANTILLA_IMPORTACION.md` (§0).
- **Reinicio diario automático**: los registros son del día y se limpian al
  cambiar la fecha. Los residentes se conservan.

---

## 🚀 Uso en local

Como es una PWA con Service Worker, **necesita servirse por HTTP**, no
vale abrir el `index.html` directamente.

```bash
# Python 3
python -m http.server 8000

# o con Node
npx serve