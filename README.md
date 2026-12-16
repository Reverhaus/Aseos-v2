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
  de mañana y de tarde (puede estar en varias del mismo turno).
- **Editor completo de residente** en apartado propio, con datos, funciones
  de mañana/tarde y alimentación separada: desayuno, comida, merienda y cena
  se eligen cada una por su lado, más marca de **diabético** (🩸) visible en
  Menús y en Gestión. Sin notas de dieta: es una chuleta rápida.
- **Panel Datos** (Gestión → Datos): exportar todo o un parche por
  planta/zona/función, importar fusionando sin borrar, reemplazando solo las
  secciones incluidas o reemplazando todo, con análisis previo y revisión de
  posibles duplicados; y revisión manual de duplicados sobre los datos
  guardados, con acciones confirmadas en el propio panel.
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