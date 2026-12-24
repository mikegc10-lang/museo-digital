# Museo Digital

Un museo de arte y poesía que cabe en el bolsillo. Recorre **82 obras maestras** del arte universal y **26 poemas** de cuatro mil años de historia. Cada obra viene con su historia, sus detalles y la mirada de especialistas. Funciona en el celular y **sin internet**.

**Abrir la app:** https://mikegc10-lang.github.io/museo-digital/

---

## Qué tiene

### Seis salas de arte
Las obras están ordenadas por época, de la China de la dinastía Song a las vanguardias del siglo XX:

| Sala | Nombre y época | Algunos artistas |
|---|---|---|
| 1 | Primeros maestros · c. 1000–1512 | Fan Kuan, Van Eyck, Botticelli, Leonardo, El Bosco, Durero, Miguel Ángel, Rafael |
| 2 | Renacimiento tardío y Barroco · 1533–1668 | Holbein, Bruegel, El Greco, Caravaggio, Artemisia Gentileschi, Rembrandt, Velázquez, Vermeer |
| 3 | Del Rococó al Romanticismo · 1767–1857 | Fragonard, Goya, Friedrich, Hokusai, Delacroix, Turner, Hiroshige |
| 4 | Realismo e Impresionismo · 1857–1886 | Millet, Manet, Monet, Degas, Renoir, José María Velasco, Seurat |
| 5 | Hacia el arte moderno · 1887–1913 | Van Gogh, Munch, Cézanne, Gauguin, Toulouse-Lautrec, Mucha, Klimt, Posada |
| 6 | Las vanguardias · 1907–1930 | Hilma af Klint, Matisse, Kandinsky, Malévich, Klee, Mondrian, Saturnino Herrán, Grant Wood |

Cada obra se lee en secciones que pasas deslizando a la derecha, como tarjetas:

- **Ficha**: nombre, autor con bandera, año, país de origen, país y museo donde está hoy, técnica, medidas y número de inventario.
- **La obra**: qué se ve y cómo está hecha.
- **Voz eterna**: una frase real del artista o de un poeta sobre la obra, con su contexto.
- **Historia**: cómo nació y por dónde ha pasado.
- **Mirada experta**: lo que dicen especialistas, con autor, libro y año.
- **Fíjate en**: tres detalles para mirar con calma y por qué importan.
- **Entre nos**: un dato curioso, con humor.

### Voces de la humanidad (poesía)
26 poemas en una línea del tiempo: del *Poema de Gilgamesh* a César Vallejo, pasando por Safo, Li Bai, Nezahualcóyotl, Dante, Sor Juana, Bashō, Bécquer, Whitman, Tagore, Machado, Darío y Nervo.

- Aquí el poema es lo principal: se muestra sin imágenes, con letra grande y a todo lo ancho.
- **Rimas de colores**: las palabras que riman entre sí se marcan con el mismo color y una letra (A, B, C…), así se ve la estructura de un soneto o de una redondilla. Se pueden ocultar con el botón ✦.
- Pestañas propias: *El poema*, *Ficha*, *Análisis*, *Voz eterna* (el texto en su idioma original), *Historia*, *Mirada experta*, *Fíjate en* y *Entre nos*.

### Además
- **Explorar** por sala, por autor o por país, con buscador.
- **Favoritas** guardadas en el propio teléfono.
- Fondo estrellado y diseño oscuro pensado para leer.
- **Instalable** como app: en el celular, abre el enlace y elige «Agregar a pantalla de inicio». Después de abrirla una vez con internet, funciona sin conexión.

---

## De dónde sale la información

- **Imágenes**: reproducciones de obras en dominio público tomadas de Wikimedia Commons. Solo se incluyen artistas cuya obra ya es de dominio público, por eso no hay arte contemporáneo.
- **Datos de catálogo** (museo, medidas, inventario): contrastados con Wikidata, que recoge los datos de los museos. Las pocas obras que no se pudieron confirmar lo indican en su ficha.
- **Mirada experta**: cada libro citado se comprobó en el catálogo de Open Library. Los artículos y cartas se citan por su publicación original. Los resúmenes son paráfrasis, no citas textuales.
- **Citas («Voz eterna»)**: frases reales. Cuando una frase solo se le atribuye a alguien y no hay fuente segura, aparece marcada como *Atribuida*.
- **Poemas**: textos en dominio público. Las traducciones que no indican otra fuente son de este museo.
- Los textos de divulgación («La obra», «Historia», «Fíjate en», «Entre nos», «Análisis») son propios del museo.

---

## Cómo está hecha

Es una app web progresiva (PWA) en un solo archivo, sin frameworks ni dependencias:

```
index.html             La app completa: HTML, CSS, JavaScript y los datos de obras y poemas
sw.js                  Service worker: guarda todo para usarlo sin internet
manifest.webmanifest   Datos para instalarla como app
icon-*.png             Íconos
img/                   Imágenes de las obras (grande, mediana en img/m/ y miniatura en img/t/)
```

- **Navegación** por rutas con `#` (`#salas`, `#sala-3`, `#poemas`, `#la-noche-estrellada`, `#poema-el-tigre`).
- **Secciones** como tarjetas que siguen el dedo al deslizar (eventos de puntero), con animaciones de resorte.
- **Sin conexión**: el service worker guarda en caché la página y todas las imágenes la primera vez que se abre.
- **Favoritas** en `localStorage`.

### Probarla en tu computadora

```bash
python3 -m http.server 8000
```

Luego abre http://localhost:8000. Hace falta un servidor y no abrir el archivo directamente, porque el service worker no funciona con `file://`.

### Publicarla

Se publica con **GitHub Pages** desde la rama `main`. Cada cambio que se sube aparece en la app en uno o dos minutos. Si se cambia el contenido, conviene subir el número de versión de la caché en `sw.js` (`const V='museo-v…'`) para que los teléfonos descarguen la versión nueva.

---

Hecho por Mike (Miguel García Cortés), con ayuda de Claude.
