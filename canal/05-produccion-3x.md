# 5. Producción 3 veces más rápida (flujo asistido por IA)

## 5.1 Principio: plantilla técnica, historia única

Tu pipeline ya separa **datos** (guion JSON, línea de tiempo, subtítulos) de **motor** (HTML/Three.js, mezcla de audio en Python con numpy). La velocidad viene de llevar esa separación al extremo:

```
idea → guion.json → voces (TTS por frase) → linea-de-tiempo.json → escena.html (render) → sonido.py (mezcla) → ffmpeg (MP4 + .ass) → miniatura → publicar → reutilizar
```

Objetivo de tiempos por episodio Short:
| Paso | Ahora (estimado) | Objetivo |
|---|---|---|
| Guion | 1–2 h | 30 min |
| Voces | 1 h | 10 min (automático) |
| Escenas/animación | 4–8 h | 1–1,5 h (biblioteca de escenas y personajes) |
| Audio/música | 1–2 h | 10 min (biblioteca de *stems* + `sonido.py` parametrizado) |
| Render + subtítulos | 1 h | 15 min (un solo comando) |
| Miniatura/portada | 30 min | 10 min (render desde la escena) |
| Publicar + reutilizar | 45 min | 15 min |
| **Total** | **~10–15 h** | **~3 h** |

## 5.2 El sistema por etapas

### 1) Investigación de temas (15 min/semana)
- **Fuentes**: la lista de 100 ideas (`02`), comentarios del canal (exporta los comentarios con preguntas), búsquedas de YouTube con autocompletado («leyenda de…»), Google Trends (estacionalidad) y la pestaña Investigación de YouTube Studio.
- **Prompt de IA** para ampliar ideas:
  > «Eres guionista de una serie de terror mexicano animada. Universo: [pegar 02 §2.2]. Último episodio: [resumen]. Votación ganadora: [A/B]. Propón 5 continuaciones; cada una con gancho de ≤ 12 palabras, 3 escaladas, una revelación que abra un misterio mayor y un dilema A/B donde ambas opciones den miedo. No repitas giros de: [lista de giros usados].»
- Mantén `canal/biblia.md` con personajes, reglas, giros usados y pistas plantadas. Es la memoria de la serie y lo que le pasas a la IA como contexto.

### 2) Redacción del guion (30 min)
1. Rellena la plantilla de `03 §3.11` (5 min).
2. Pide a la IA un borrador **en el formato JSON del pipeline** (las claves `n*` para el narrador, `d*` para Daniel, `a*` para la abuela, `sus` para la figura, `v1` para la votación; cada frase con velocidad, tono y pausa).
3. **Tú reescribes**: el gancho, la revelación y el dilema son siempre tuyos. Esto es lo que aporta autoría humana y te protege de la política de contenido no auténtico.
4. Lee el guion en voz alta en 60–80 s con cronómetro. Si pasa de 85 s, corta.

### 3) Locuciones (10 min)
- **Opción actual**: el TTS que ya usas (voz es-MX tipo Jorge) con control de velocidad y tono por frase. Es suficiente para empezar.
- **Mejora recomendada para el narrador**: una voz diseñada o clonada de alta calidad (por ejemplo ElevenLabs: diseño de voz «narrador mexicano grave, pausado, tono de cuento de terror»). El narrador es la marca: invertir aquí es lo que más rinde. Mantén la **misma voz siempre**.
- Genera **frase por frase** (como ya haces) para poder regrabar una sola línea sin rehacer todo.
- Normaliza a −16 LUFS integrados (estándar de plataformas) y deja picos ≤ −1 dBTP.
- Si alguna vez usas tu propia voz: un micro USB dinámico (Samson Q2U o similar), una habitación con ropa o mantas y grabación a 48 kHz.

### 4) «Grabación» = escenas 3D reutilizables (1–1,5 h)
Convierte las escenas del Ep. 01 en una **biblioteca**:
```
pueblo/fuente/lib/
  escenarios/  calle-noche.js, casa-sala.js, cocina.js, carretera.js, sotano.js, rio.js, plaza.js
  personajes/  daniel.js, abuela.js, policia.js, perro.js, figura.js  (con poses y expresiones)
  camaras/     dolly-in.js, paneo-lento.js, plano-contraplano.js, temblor.js, dutch-angle.js
  efectos/     niebla.js, lluvia.js, parpadeo-luz.js, reloj-333.js, viñeta.js
```
- Cada episodio es una **lista de planos** en JSON: `{escenario, personajes, pose, cámara, duración, clave_de_voz}`. El HTML lee la lista y monta el episodio.
- Regla anti-repetición: en cada episodio, como mínimo **un escenario o personaje nuevo** y **2 planos nuevos**. Así la biblioteca crece y no hay dos vídeos iguales.
- Para el formato horizontal del largo: el mismo JSON con la cámara en aspecto 16:9 y un encuadre más abierto.

### 5) Edición y audio (25 min)
- `sonido.py` ya genera la música (pads de cuerda, piano), el ambiente (grillos, búho, viento), los golpes y los sobresaltos. Parametrízalo: que lea de la línea de tiempo una lista de «momentos» (`tension`, `susto`, `calma`, `golpes`) y aplique el preset correspondiente.
- Un único comando de render, por ejemplo `make ep EP=02a`, que:
  1. genere las voces que falten,
  2. calcule la línea de tiempo con la duración real de cada voz,
  3. renderice los fotogramas con Playwright o Chromium sin interfaz,
  4. mezcle el audio,
  5. componga con ffmpeg el MP4 con los subtítulos `.ass` quemados (y exporte además el `.srt` para subirlo).
- Exporta 3 salidas por episodio: `vertical.mp4` (1080×1920), `horizontal.mp4` (1920×1080) y `sin-subtitulos.mp4` (para doblajes o reutilizar).

### 6) Miniaturas (10 min)
- Añade al HTML un modo `?miniatura=1` que congele el plano elegido a 1280×720 (largo) o 1080×1920 (portada de Short), sin interfaz y con iluminación «hero» (luz de borde ámbar).
- Superpón el texto y el reloj 3:33 con una plantilla fija (Canva, Photopea o una capa SVG generada).
- Genera 3 variantes para «Probar y comparar».

### 7) Publicación (10 min)
- Plantilla de descripción:
```
[Gancho en 1 línea]
Ep. 0X de "El pueblo que no duerme": la serie de terror mexicano animado donde TÚ decides.
▶ Empieza desde el Ep. 01: [lista]
🗳 Vota A o B en el comentario fijado. Resultado el [día].

[Solo largos] Capítulos:
0:00 …

#terror #historiasdeterror #leyendasmexicanas
```
- Programa las subidas con antelación (martes, jueves y sábado a las 21:00).
- Comentario de votación fijado preparado de antemano.

### 8) Revisión de analíticas (30 min/semana)
Sigue el marco de `07-analiticas.md`. Las conclusiones van a `biblia.md` (qué giros funcionan) y a `registro-pruebas.csv`.

### 9) Reutilización (15 min por episodio)
| Plataforma | Qué subir | Ajuste |
|---|---|---|
| YouTube Shorts | `vertical.mp4` | Original |
| TikTok | El mismo vertical | Texto del gancho en la portada; «Parte 2 en el perfil»; sonido original del pueblo |
| Instagram Reels | El mismo vertical | Portada con el reloj; carrusel «Las reglas del pueblo» como contenido extra |
| Facebook Reels / páginas de terror | El mismo vertical | Público de 30–50 años, bueno para leyendas |
| YouTube largo | Recopilatorio horizontal | Escenas extra + rama perdedora |
| Comunidad de YouTube | Encuesta A/B + fotograma | Votación |
| Pinterest/X | Fotograma + regla | Opcional |

Sin marcas de agua de otras plataformas (TikTok e Instagram penalizan los vídeos que llevan la marca de la competencia): sube siempre el MP4 limpio exportado.

## 5.3 Herramientas recomendadas

| Necesidad | Lo que ya tienes | Opción recomendada | Alternativa gratuita |
|---|---|---|---|
| Guion e ideas | — | Claude (con `biblia.md` como contexto) | — |
| Voz | TTS es-MX | ElevenLabs (diseño de voz, voces consistentes) | Edge TTS/Piper |
| Animación | Three.js + HTML | Ampliar la biblioteca propia | Blender (planos especiales) |
| Render | Chromium/Playwright + ffmpeg | Igual, automatizado | — |
| Música/efectos | `sonido.py` (síntesis propia) | + Biblioteca de audio de YouTube | Freesound (CC0) |
| Miniaturas | Render de la escena | Photopea/Canva | GIMP |
| Programación de publicaciones | YouTube Studio | Studio + Metricool (multiplataforma) | Studio |
| Subtítulos | `.ass` propios | Convertir a `.srt` con ffmpeg (`ffmpeg -i x.ass x.srt`) | — |
| Analíticas | YouTube Studio | Studio + hoja de cálculo | — |

## 5.4 Checklist de control de calidad (antes de publicar)

**Historia**
- [ ] El gancho se entiende en 3 s y sin sonido (texto en pantalla).
- [ ] Hay una pregunta abierta desde el inicio hasta el final.
- [ ] Hay 3 escaladas y una revelación.
- [ ] El dilema A/B tiene dos opciones atractivas y con miedo.
- [ ] Hay continuidad con `biblia.md`: nombres, reglas, horas.

**Imagen**
- [ ] El primer fotograma tiene movimiento (no hay negro ni título estático).
- [ ] Hay un cambio de plano cada 2–4 s en Shorts.
- [ ] Las caras se leen en el móvil (prueba en un teléfono real).
- [ ] Nada importante queda en la zona inferior del 20 % ni en la franja derecha (ahí van los botones de Shorts).
- [ ] El reloj 3:33 aparece al menos una vez.

**Audio**
- [ ] Voz a −16 LUFS, sin saturar; la música 12–18 dB por debajo de la voz.
- [ ] No hay cortes ni clics entre frases.
- [ ] El sonido de marca está en el segundo 0.
- [ ] Todo el audio es propio o tiene licencia.

**Texto**
- [ ] Los subtítulos están sincronizados, sin errores ortográficos y con tildes y «ñ» correctas (UTF-8; el problema del Ep. 01 está ya corregido).
- [ ] El título, la descripción, los hashtags y el «vídeo relacionado» están puestos.
- [ ] El comentario de votación está preparado.

**Política**
- [ ] No hay gore explícito ni violencia contra menores mostrada de forma gráfica.
- [ ] No es «para niños», pero tampoco excluye a adolescentes; márcalo correctamente como **no** dirigido a niños.
- [ ] No usa marcas ni personajes ajenos.
- [ ] Declaración de contenido sintético solo si representa personas o eventos reales de forma realista.
