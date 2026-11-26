# ATLAS · territorios compartidos

LAB VIII · Fuentes · Oro · Zita · 2026

Sitio sin build: abrí la carpeta con VS Code y usá **Live Server** (o cualquier servidor local).
Todo es HTML, CSS y JavaScript plano.

## Recorrido de la web

1. **¿Qué es ATLAS?** (`#intro`). Es SIEMPRE la entrada. En "13 temas · 5 capas" cada capa se enciende
   y queda unida a su nombre con una línea punteada. En "La oportunidad" los círculos solo se apagan;
   al final queda solo el triángulo negro.
2. **Umbral** (`#umbral`): "¿Cómo querés leer este espacio?". Tres puertas, una por mirada:
   - **Caminar el parque** · conflictos · ciudadanía
   - **Consultar la evidencia** · necesidades · sector público
   - **Explorar oportunidades** · recursos · sector privado
3. **Caminar el parque** (`#recorrido`): mapa de la ciudad → parque actual con sus capas. La última capa,
   **¿Qué dice la gente?**, muestra pelotas para sumarse. Después del scroll viene **Sumá tu voz**
   (`#recorrido/suma-voz`, `js/sumavoz.js`): la única parte para participar, en tres pasos (qué querés
   hacer, contalo, marcá dónde). Lo que se publica alimenta Oportunidades en vivo.
4. **Consultar la evidencia** (`#archivo`): un solo scroll con índice fijo. Cómo se procesa · Cómo se
   recolecta · Relaciones (con descarga del informe) · Qué se puede hacer acá · Patrimonio · Quién viene
   y cuánto vale · Números · Fichas · Noticias · Normativa, manuales y bibliografía · Cargar información
   (solo con la mirada Sector público).
5. **Explorar oportunidades** (`#oportunidades`): abierto para todos. Un mapa del parque fusionado con un
   ranking que se reordena en vivo con cada aporte. Cada oportunidad muestra sus tres miradas (se pide,
   se puede, se sostiene) y el triángulo negro aparece cuando coinciden. Más contexto con cifras claras.
6. **ATLAS Norte** (`#norte`, botón negro arriba a la derecha): SOLO con la mirada Sector privado. Radar de
   oportunidades por rubro, alertas por mail, análisis (tasación, presupuesto, retorno con escenarios,
   pasos, contactos, riesgos), chat libre y dossier descargable en PDF (`js/pdf.js`, sin librerías).
   Con otra mirada, la página muestra que es un servicio exclusivo.
7. **Compará** (`#compara`, botón arriba a la derecha en las tres secciones): de 2 a 4 parques. En vivo,
   arriba de todo el buscador de equipamiento (por ejemplo skate: dónde hay y cuándo conviene ir) y la
   agenda con filtros; después en vivo, horarios, quiénes van, qué hacen y qué prefieren y qué piden,
   todo comparado con círculos.

**Solo en celular**: las tres secciones van en una barra fija abajo y, en Caminar el parque, la parte
participativa (¿Qué dice la gente?) aparece arriba de todo.

## ATLAS Norte

Una IA en la convergencia de las tres miradas: cruza aportes, normativa y mercado, filtra por relevancia y
encuentra oportunidades para el rubro de una empresa suscripta. Le llega un aviso por mail y abre un
dossier (por qué existe, tasación y presupuesto de ejemplo, pasos, con quién hablar, riesgos, qué le
devuelve al barrio, presentación descargable y preguntas). Reglas:
- Los datos ciudadanos, sensores, cámaras y micrófonos son 100% anónimos.
- Sin validación del sector público no hay propuesta.
- Las oportunidades son públicas; lo pago es el análisis profundo.

## Identidad (no sumar nada fuera de esto)

- **Tipografía**: **Neue Montreal** (PP Neue Montreal, de Pangram Pangram). Su licencia no permite
  incluirla acá: descargala desde pangrampangram.com y copiá en `fonts/` los archivos
  `PPNeueMontreal-Book`, `-Medium` y `-SemiBold` (`.woff2` u `.otf`). Si está instalada en la compu
  también la toma. Mientras no esté, se ve Inter Tight (incluida) para que nada se rompa.
  La declaración está al principio de `css/v8.css`.
- **Escala**: está documentada al principio de `css/sistema.css`. Usar solo esos tamaños
  (`--fs-label`, `--fs-small`, `--fs-body`, `--fs-lead`, `--fs-h3`, `--fs-h2`, `--fs-h1`, `--fs-display`).
- **Colores**: violeta `#9b6cff`, verde `#00e887`, celeste `#08b8f8`, amarillo `#f8e544`, negro `#111`.
- **Logo**: ΔTLΔS + el triángulo ATLAS (Reuleaux amarillo, símbolo `#simbolo` en `index.html`).
- Entre pantallas hay un fundido corto (sin símbolos que crecen).

## Dónde se edita cada cosa

| Qué | Archivo |
| --- | --- |
| Datos del parque, zonas, capas, Parque Centenario, espacios verdes y su estado | `js/data.js` |
| Fichas de evidencia | `js/data-informe.js` |
| Plano del parque (calles, zonas, pictogramas) | `js/park.js` |
| Capas (textos, juguetes, señalética, encuadre de cada capa) | `js/layers.js` |
| Mapa de la ciudad | `js/city.js` |
| Participación (aportes anónimos, compartidos con Oportunidades) | `js/aportes.js` |
| Explorar oportunidades | `js/oportunidades.js` |
| ATLAS Norte (solo sector privado) y el PDF del dossier | `js/norte.js`, `js/pdf.js` |
| Compará (página) y sus datos | `js/compara.js`, `js/data-compara.js` |
| Evidencia (un solo scroll) | `js/archivo.js` |
| Guía de primera vez | `js/guia.js` |
| Rutas y entrada | `js/router.js` |
| Escala tipográfica | `css/sistema.css` |
| Neue Montreal y componentes de v8 | `css/v8.css` |
| Evidencia, Oportunidades, ATLAS Norte y Compará (v9) | `css/v9.css` |
| Ajustes finales y Sumá tu voz (v10) | `css/v10.css` |

Para cambiar el **parque actual** o sumar uno **completado**, cambiá `estado` en `espacios` (`js/data.js`):
`"activo"` (en curso), `"completado"` o `"pendiente"`.

## Datos

Los datos marcados **real** tienen fuente. Los marcados **ejemplo** son simulados hasta conectar sensores,
conteos y encuestas (Parque Centenario es todo de ejemplo). Los aportes, votos y el informe se guardan en el
navegador de cada persona. Para compartirlos con todos hay que conectar un backend (ver el comentario en
`js/aportes.js`).

## v11 · Nueva identidad gráfica (misma funcionalidad)

Todo lo nuevo vive en dos archivos, cargados al final:

- `css/v11.css`: tipografía, jerarquías, misceláneas, botones, highlight (mancha amarilla), papel con textura de puntos.
- `js/v11.js`: logo que se forma al cargar y en el margen superior izquierdo, palabra gigante al corte en cada pantalla, metadatos verticales en los bordes, trazos finos "a mano" en todos los gráficos.

Además, las hojas `styles / caminos / sistema / v8 / v9 / v10` se pasaron por un filtro que saca bordes redondeados, marquitos de color y cajas (los fondos de color pasan a un halo sin borde).

**Tipografías:** la display (Bricolage Grotesque) y la serif de "Norte" (Instrument Serif) se cargan desde Google Fonts, así que la primera vez hace falta internet. Para cambiar la display por otra (por ejemplo una de Pangram), editá `--display` arriba de todo en `css/v11.css`.

### v11 · correcciones del 26/11
- Sin metadatos en los bordes ni rótulos con puntito sobre los títulos. Botones sin óvalo. Barra superior en negrita con línea fina. Pie centrado.
- Todas las formas de los gráficos: borde de color + interior suave (también el amarillo). Lo hace `recolor()` en `js/v11.js`.
- Palabras gigantes partidas en líneas (Evi/den/cia, Opor/tuni/dades…) y títulos de sección partidos, alternando lado.
- Intro: los cinco pasos alrededor del triángulo. Umbral: mirada en su color y puertas limpias.
- Caminar: tipografía variada en el scroll; capas con menos texto; íconos nuevos; ruido en rojo con botón circular; proyectos con botones distintos; eventos → calendario; noticias sobre el plano.
- Evidencia: números grandes, un solo "Abrir fichas", 5 capas enteras con zoom de a una, recolección compacta, relaciones con etiquetas en dos líneas, "Qué se puede hacer acá" reorganizado.
