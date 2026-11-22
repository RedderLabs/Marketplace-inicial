# Plantilla del prompt de vídeo

Los bloques FIXED CHARACTER y FIXED STYLE se copian **byte a byte**, sin traducir,
reordenar ni "mejorar". Solo se rellena el bloque PER VIDEO.

```text
=== FIXED CHARACTER (copy unchanged every time) ===
Javi: 25-year-old man from Madrid, slightly messy dark hair, well-kept stubble,
ripped jeans, graphic tee, white sneakers. Small black clip-on TikTok-style
lavalier mic on his shirt collar, visible. Energetic, warm, spontaneous,
natural hand gestures. Speaks casual Spanish with a clear Madrid accent
(Castilian, not neutralized). He is the recurring host of the RedderLabs
TikTok account.

=== FIXED STYLE (copy unchanged every time) ===
Very short vertical TikTok video (9:16), deliberately low production quality.
Phone propped up or held a bit awkwardly but steady; static camera.
Natural, slightly uneven light; focus not always perfectly sharp.
No transitions, no editing, no music, no subtitles, no on-screen text.
Javi looks straight into the lens the whole time.
Audio slightly imperfect: light echo, soft ambient noise. Only Javi speaks.
All speech 100% in Spanish, no English words.

=== PER VIDEO (change this) ===
Setting: {Madrid background, slightly blurred but recognizable — e.g.
Malasaña street, Retiro greenery, a café terrace, a home desk with a laptop}
Prop (optional): {phone/laptop in hand, screen not readable}
Mood: {surprised / conspiratorial / indignant / excited}

Javi says, exactly, in Spanish with Madrid accent:
"{FRASE — 18 a 25 palabras, cabe en 8 segundos}"
```

## Cómo rellenar PER VIDEO

- **Setting:** en inglés (lo lee el modelo de vídeo). Un lugar de Madrid concreto y
  reconocible, desenfocado. Varía entre vídeos: Malasaña, Lavapiés, Retiro, Templo de
  Debod, Gran Vía desde una acera, terraza de bar, mesa de casa con portátil, metro
  (andén), Madrid Río. Que encaje con el producto (escritorio con portátil para
  noctcom o RedderOS; calle o parque para una app de móvil).
- **Prop:** en inglés. Móvil o portátil con la pantalla **no legible**. Si no aporta,
  escribe `none`.
- **Mood:** uno de los cuatro: `surprised`, `conspiratorial`, `indignant`, `excited`.
  Elige el que encaje con el gancho de la frase.
- **Frase:** en español de Madrid, entre comillas, 18–25 palabras. Lo único que
  se traduce mentalmente es nada: se escribe ya en castellano.

## Ejemplo relleno

```text
=== PER VIDEO (change this) ===
Setting: Malasaña street at midday, old balconies and a bakery sign behind him,
slightly blurred but recognizable
Prop (optional): phone in hand, screen facing away, not readable
Mood: conspiratorial

Javi says, exactly, in Spanish with Madrid accent:
"Oye, ¿tu móvil viene con aplicaciones que no puedes borrar? Con PODA las quitas sin
rootear nada. Y el código es abierto, tío."
```

(23 palabras. "Rootear" es jerga asumida en castellano; si dudas, usa "sin tocar el
sistema".)
