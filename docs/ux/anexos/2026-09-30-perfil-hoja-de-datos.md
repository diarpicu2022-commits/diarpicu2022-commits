# Anexo de diseño: perfil de GitHub, «Hoja de datos»

Fecha: 2026-09-30 · Pieza: README del perfil `diarpicu2022-commits` · Lienzo de trabajo: Claude Design
(https://claude.ai/artifact/ET5pLztxpaSm3VaZaoLJm7)

## 1. Usuarios y comunicación

- **Quién lo lee**: reclutadores técnicos y líderes de equipo (30–60 s, escritorio, a menudo desde un
  enlace en la hoja de vida), profesores y jurados de la universidad, y otros estudiantes o desarrolladores
  que llegan desde un repositorio. Leen español; parte del público técnico lee en diagonal.
- **Tarea dominante**: decidir en medio minuto si Diego es «alguien que hace sistemas completos, del sensor a
  la interfaz» y abrir un proyecto para comprobarlo.
- **Lectura voluntaria** (§3.2): nadie está obligado a mirarlo. Los puntos de entrada son obligatorios.
- **Qué se comunica**: una sola idea, *hardware y software como un solo sistema*. Todo lo demás la prueba.

## 2. Diagnóstico de la versión actual

El texto es bueno y se conserva. Lo visual es plano: un único encabezado y después tablas nativas de GitHub
sin ningún punto de entrada. Las cinco cajas del recorrido tienen el mismo peso, así que la idea más fuerte
(«del sensor a la interfaz») se lee como una lista y no como un recorrido.

## 3. Restricciones del medio

- GitHub no ejecuta JS en el README ni carga fuentes dentro de un SVG servido por `<img>`: **el texto de los
  SVG va convertido a trazos** y la animación es CSS dentro del SVG.
- Tema claro y oscuro con `<picture>` + `prefers-color-scheme`.
- Ancho real del README en el perfil ≈ 830 px en escritorio y ≈ 358 px en móvil. Un SVG de 1280 px se ve
  al 65 % y al 28 %. **Consecuencia**: el texto dentro del SVG es de apoyo (≥ 20 px en el lienzo, unos 13 px en
  escritorio). Toda la información vive también en markdown y en el `alt`. Nada se lee solo en la imagen.
- Los enlaces dentro de un SVG en `<img>` no funcionan: los proyectos y sus enlaces quedan en markdown.

## 4. Referentes (consultados el 2026-09-30)

| Fuente | Observación → decisión → límite |
|---|---|
| Refero · teenage engineering, https://styles.refero.design/style/aecf9dda-5cba-4dc7-9e73-59b65d895cdf | Catálogo industrial: un solo objeto denso y todo lo demás en líneas finas y espacio → el chip del encabezado es el único objeto denso; el resto son filetes → no copio su tipo ultrafino (peso 100), que en un SVG reducido al 28 % desaparece. |
| Refero · Vercel, https://styles.refero.design | «Terminal tipografiado sobre papel blanco» → monoespaciada para códigos de pieza, pines y etiquetas → nunca para párrafos. |
| Aceternity UI · Tracing Beam, https://ui.aceternity.com/components | Un haz que recorre un trazo SVG → una señal que viaja del sensor a la interfaz por el diagrama de bloques → sin brillo neón ni degradado, porque es una señal de osciloscopio, no un efecto. |
| Emil Kowalski · Great animations, https://emilkowal.ski/ui/great-animations | Solo `transform`/`opacity`, cada animación con un propósito, `prefers-reduced-motion` → **una** animación en toda la pieza (la señal) y parada total con reduced-motion → sin rebotes ni animaciones de entrada. |
| Taste Skill, https://www.tasteskill.dev | Dos temas con la misma jerarquía y contraste → claro y oscuro se diseñan por separado, con sus propios tokens → no invierto colores de forma automática. |
| Datasheets de fabricante (convención del formato: cabecera con código de pieza y revisión, diagrama de pines, diagrama de bloques, notas de aplicación) | La forma del documento es la tesis → la estructura del README imita la datasheet → sin logotipos ni marcas de fabricantes reales. |
| motionsites.ai | Solo plantillas de landings 3D. **No cuenta** para esta pieza. |
| Mobbin | **No accesible** (HTTP 403, 2026-09-30). |
| Pinterest | **No accesible** (la página solo carga con JS, 2026-09-30). |

Fuentes útiles: 6 (5 web + convención del formato datasheet).

## 5. Direcciones propuestas

1. **Hoja de datos** (recomendada, **elegida por Diego el 2026-09-30**).
2. Banco de pruebas: pantalla de osciloscopio oscura, proyectos como canales. Descartada: el tema claro pierde
   fuerza y el recurso de la traza se repetiría en cada sección.
3. Catálogo editorial: números de proyecto grandes y capturas reales. Descartada por ahora: depende de tener
   capturas de todos los proyectos.

## 6. CONTRATO DE DISEÑO (vigente desde 2026-09-30)

Nada de color, tipografía, espaciado o efecto fuera de este contrato. Si algo no funciona, se para y se
consulta. Cualquier enmienda se fecha aquí abajo.

**Tesis**: el perfil es la hoja de datos de un componente llamado DIECU. Se lee como se lee una datasheet:
cabecera, diagrama de pines, diagrama de bloques y notas de aplicación.

### Color (dos temas; la relación de contraste está medida contra `paper`)

| Token | Claro | Oscuro | Uso | Contraste C / O |
|---|---|---|---|---|
| `paper` | `#F2EFE6` | `#0F0F0D` | Fondo | — |
| `ink` | `#16150F` | `#F2EFE6` | Nombre, títulos, trazo del chip | 15.9 / 16.7 |
| `ink-2` | `#57544B` | `#A9A495` | Texto secundario, etiquetas | 6.6 / 7.7 |
| `rule` | `#8C877A` | `#6E6A60` | Filetes que separan, pines, flechas | 3.1 / 3.6 |
| `hair` | `#D3CEBF` | `#2E2D29` | Retícula decorativa solamente (nunca información) | 1.4 / 1.4 |
| `signal` | `#FFB000` | `#FFB547` | Relleno de la señal y del bloque activo. En claro **nunca** como texto ni como línea | 1.6 / 10.9 |
| `signal-ink` | `#8A5A00` | `#FFB547` | La línea por donde viaja la señal | 5.2 / 10.9 |

Texto `ink` sobre `signal`: 10.0 (claro) / 10.9 (oscuro).

### Tipografía (todas OFL, convertidas a trazos en los SVG)

| Rol | Familia | Uso |
|---|---|---|
| Display | Archivo Condensed Bold | Solo el nombre y los títulos de bloque |
| Mono | IBM Plex Mono Medium | Códigos de pieza, pines, etiquetas en versalitas con tracking +8 % |
| Texto | IBM Plex Sans Regular | Subtítulo y descripciones dentro de los SVG |

Escala en el lienzo de 1280 px: 132 / 44 / 28 / 22 / 20. **Mínimo 20 px** en el lienzo.

### Retícula y espaciado

Lienzo de 1280 px de ancho. Margen de 64 px. 12 columnas con canal de 24 px. Espaciado en múltiplos de 8
(8 · 16 · 24 · 32 · 48 · 64 · 96). Esquinas rectas (radio 0): es un plano técnico.

### Repertorio (lista cerrada; cada forma tiene un solo trabajo)

| Forma | Su único trabajo | Dónde |
|---|---|---|
| Chip con pines (rectángulo `ink` + patas `rule`) | Ser la identidad: DIECU y sus capacidades | Solo en el encabezado |
| Bloque del diagrama (caja con filete `rule`) | Ser una etapa del sistema | Solo en el diagrama de bloques |
| Señal ámbar (punto `signal` sobre línea `signal-ink`) | Mostrar que el sistema es uno solo y que los datos fluyen | Solo en el diagrama de bloques: **una vez** |
| Código de pieza en mono (`DPC-2026`, `AN-01`…) | Numerar y ordenar | Cabecera y notas de aplicación |
| Filete horizontal `rule` | Separar secciones | Entre secciones, nunca como marco |
| Retícula `hair` | Dar textura de plano | Solo en el fondo del encabezado |

Prohibido: degradados, sombras, esquinas redondeadas, emoji, iconos de banco, badges de shields.io.

### Puntos de entrada

1. El nombre a 132 px junto al chip (contraste de escala).
2. La señal ámbar que recorre el diagrama de bloques (el momento memorable).
3. Los códigos `AN-01`… delante de cada proyecto (numeración que invita a recorrer).

### Movimiento

Una sola animación: la señal recorre el diagrama con `transform` (+ `opacity` al entrar y salir), ciclo
de 4 s, `linear` en el tramo y pausa en cada bloque. Con `prefers-reduced-motion: reduce` la señal queda
quieta sobre el bloque ESP32.

## 7. Plan paso a paso (con parada en cada paso)

1. Tokens → 2. Componente clave (chip + pinout) → 3. Esqueleto del README → 4. Resto de componentes
(diagrama de bloques con señal y notas de aplicación) → 5. README completo → 6. Estados (claro/oscuro,
reduced-motion, móvil).

## 8. Verificación

(se completa en cada paso)

### Paso 1: tokens (2026-09-30)

- Contraste medido con un script WCAG: los valores están en la tabla de color. `rule` ≥ 3:1 en los dos
  temas (elementos gráficos). `signal` en claro, 1.6:1, **no apto para línea ni texto**: por eso existe
  `signal-ink`.

## 9. ENMIENDA AL CONTRATO (2026-09-30, pedida por Diego)

Diego rechazó la dirección «Hoja de datos» después de ver los tokens («no me gustó ese diseño») y pidió
seguir este referente: https://pin.it/3zmBln8rC (pin 928234173221708146, «GitHub Profile»: perfil oscuro con
banner ilustrado, «Sobre mí» en bloque de código junto a una ilustración, insignias de contacto, iconos del
stack, tarjetas de estadísticas y trofeos). **La §6 queda sustituida por esta dirección, «Taller nocturno».**

**Tesis**: Diego trabajando de noche en su banco, del ESP32 al dashboard. La ilustración cuenta lo que antes
contaba el diagrama.

| Qué | Contrato |
|---|---|
| Fondo | El de GitHub (`#0D1117` en oscuro); el README no impone su fondo |
| Acento | Ámbar de lámpara `#F2A93B`, tomado de la ilustración. Solo en la etiqueta del banner, el «+» y el anillo de la racha |
| Texto del banner | `#F0F3F6` (nombre), `#C9D1D9` (subtítulo) |
| Tipografía del banner | Archivo expandida (wdth 125) ExtraBold en mayúsculas para el nombre; JetBrains Mono Medium para la etiqueta y el subtítulo |
| Ilustraciones | Dos piezas generadas con Canva IA el 2026-09-30 (banner 2:1 y retrato 3:4), estilo anime cinematográfico nocturno, con elementos reales del trabajo de Diego: ESP32, invernadero, dashboard, volcán y montañas |
| Repertorio | Banner (identidad) · bloque de código `const diecu` (resumen escaneable) · cita propia (voz) · insignias shields.io (contacto) · tabla numerada `01…08` (proyectos) · iconos skillicons.dev por categoría (stack) · tarjetas de estadísticas (actividad) |
| Fuera | Trofeos (github-profile-trophy responde HTTP 402) y gráfica de actividad (github-readme-activity-graph responde HTTP 402). Tarjeta de horas productivas (límite de peticiones en la prueba). Rango «C+» de github-readme-stats: no se muestra. Emojis en los títulos: el referente los usa, pero la regla global los prohíbe; quedan fuera salvo que Diego los pida |

Desvío explícito respecto a la regla global: insignias de shields.io y tarjetas de terceros. Se aceptan porque
son el contenido del referente que Diego eligió.

### Verificación del «Taller nocturno» (2026-09-30)

Medido, no a ojo. El README se renderizó con la API de Markdown de GitHub (`POST /markdown`, modo `markdown`)
y github-markdown-css 5.8.1, y se capturó con Edge headless a 944 px (oscuro y claro) y a 390 px (móvil, en un
iframe de 390 px porque la ventana headless no baja de ~500 px).

| Comprobación | Resultado |
|---|---|
| Servicios externos, con `curl` | github-readme-stats 200 · profile-summary-cards 200 · streak-stats 200 · skillicons 200 (34 ids comprobados) · activity-graph **402** · profile-trophy **402**. Los que fallan se quitaron |
| Tarjetas con datos reales, sin mensaje de error | Sí, salvo `productive-time`, que devolvió «rate limited»: **quitada** |
| Contraste del banner, muestreado sobre el render sin texto (peor píxel del fondo) | nombre 8.3:1 · subtítulo 11.4:1 · etiqueta ámbar 9.5:1: pasan AA |
| Fallos propios encontrados y corregidos | 1) Saltos de línea sueltos en párrafos. 2) Tabla de 4 columnas ilegible en móvil: pasa a 3 columnas, con el stack en `<sub>`. 3) Racha a 100 % desproporcionada: pasa a 49 % junto a Stats. 4) La racha salía vacía por su animación de entrada: `disable_animations=true`. 5) La racha no tenía borde: `border=30363D` |
| Pendiente, no verificado | Render en github.com real (hace falta hacer push). En el móvil, el bloque de código y la ilustración quedan en una tabla que GitHub desplaza en horizontal. Enlaces de LinkedIn y correo, a la espera de que Diego los confirme. La disponibilidad de los servicios de terceros no depende de nosotros |

## Privacidad

El README muestra solo datos públicos que Diego ya publica (nombre, estudios, proyectos). No hay cookies,
formularios ni rastreo. Tampoco hay contadores de visitas de terceros: quedan fuera a propósito, porque
registran la IP de quien visita.
