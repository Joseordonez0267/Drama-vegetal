# 1. Sistema operativo del canal

## 1.1 Diagnóstico de partida

**Lo que ya tienes a favor**
- Un pipeline reproducible: guion JSON → escenas Three.js → voces por frase → subtítulos `.ass` → MP4. Es tu ventaja más grande: un episodio nuevo es sobre todo **escribir un JSON**, no rehacer el vídeo desde cero.
- Un concepto con gancho natural: una regla prohibida («nunca salir después de las 3:33»), un misterio abierto y la **votación A/B** que convierte a cada espectador en coautor.
- Un estilo visual distinguible (low-poly, paleta nocturna) que se reconoce en el feed en menos de 1 segundo.

**Riesgos que hay que neutralizar desde el día 1**
1. **Política de «contenido no auténtico»** (antes «contenido repetitivo»): YouTube puede rechazar la monetización de canales con vídeos hechos en serie con plantillas y TTS sin aporte humano. Defensa: historia original con continuidad, personajes recurrentes, guiones escritos por ti, variación real de escenas y planos, y la participación del público integrada en la trama. Nada de «una plantilla con distinto texto».
2. **Voz sintética**: está permitida, pero una voz plana mata la retención. Ya ajustas tono y velocidad por frase (`"-8%","-14Hz"`): mantén esa dirección de voz como estándar, o cambia a una voz clonada/diseñada de mayor calidad para el narrador (ver `05-produccion-3x.md`).
3. **La Tuna**: la biografía novelada de un narcotraficante real implica anuncios limitados y riesgo de reclamaciones. Que no sea el pilar del canal (ver `06-monetizacion.md`).
4. **Shorts sin largos**: los Shorts dan suscriptores pero casi nada de horas de reproducción. Hacen falta largos.

## 1.2 Posicionamiento

**Nombre del canal (propuestas, por orden de recomendación)**
1. **El Pueblo que no Duerme**: el nombre de la serie como marca. Ventaja: fuerte y fácil de buscar. Riesgo: te encierra en una sola historia (se resuelve con «temporadas» y «otros pueblos»).
2. **3:33 Historias**: marca paraguas para varias series de terror; el número es un gancho visual.
3. **Relatos del Cerro**: más amplio y folclórico.
4. **Drama Vegetal**: el nombre actual del repo. Solo si quieres un canal de animación general y no de terror (no lo recomiendo para crecer rápido: el nombre no dice qué vas a ver).

**Declaración de posicionamiento**
> Para hispanohablantes de 16 a 34 años que se quedan despiertos viendo historias de miedo, **[canal]** es la serie animada de terror mexicano en la que **tú decides qué pasa**. A diferencia de los canales de creepypastas leídas o con imágenes de stock, aquí hay personajes que vuelven, un pueblo con reglas y misterios que se resuelven con tu voto.

**Promesa visible (banner + descripción del canal)**
«Terror mexicano animado. Cada episodio, tú decides: ¿A o B? Nuevos capítulos martes, jueves y sábado a las 9 p. m. (CDMX).»

**Identidad**
- Paleta: azul noche `#0b1530`, ámbar de foco `#f2a541`, rojo reloj `#c0392b` (solo para el 3:33 y el peligro).
- Elemento de marca: el reloj marcando **3:33** aparece en cada miniatura, cada intro y cada pantalla final.
- Sonido de marca: tres golpes en la puerta + el tic del reloj (0,8 s). Es el «logo sonoro»; úsalo en el primer segundo de cada Short.
- Voz del narrador: siempre la misma, grave y pausada. El narrador **es** la marca.

## 1.3 Pilares de contenido

| Pilar | % de subidas | Formato | Función |
|-------|---|---------|---------|
| **P1 · Serie principal: El pueblo que no duerme** | 50 % | Short vertical de 60–90 s por episodio + recopilatorio largo | Descubrimiento, suscripciones y regreso de los espectadores (por la votación) |
| **P2 · Expediente del pueblo (mitología)** | 20 % | Shorts de 30–45 s: «La regla nº 4», «¿Quién es la figura encapuchada?», teorías | Profundiza en el mundo y alimenta los comentarios; cuesta muy poco producirlo (reutiliza escenas) |
| **P3 · Leyendas mexicanas animadas** (autoconclusivas) | 20 % | Largos de 8–15 min + cortes en Shorts | Tráfico de búsqueda perenne («la llorona», «el charro negro», «la mujer de blanco»…) y horas de reproducción |
| **P4 · Comunidad** | 10 % | Shorts de resultados de votación, «tú decidiste», publicaciones en Comunidad, encuestas | Retiene a los fieles y convierte espectadores en suscriptores |

**La Tuna** queda en pausa, o en una lista aparte, hasta pasar la revisión del Programa de Socios.

## 1.4 Formatos de vídeo (fichas)

### F1 · Episodio Short (motor de crecimiento)
- 9:16, de 60 a 90 s (YouTube permite Shorts de hasta 3 min; el punto óptimo de retención en ficción está entre 60 y 75 s).
- 0–1 s: imagen en movimiento + sonido de marca + texto del gancho en pantalla.
- 1–3 s: la frase del gancho (pregunta o peligro).
- Cada 5–7 s: cambio de plano o revelación.
- Últimos 8 s: dilema A/B con el texto «Comenta A o B», y bucle: la última imagen enlaza con la primera.
- Título: `Ep. 02 | No abras la puerta 🕒3:33 #terror #historiasdeterror`.

### F2 · Recopilatorio / «película» (motor de horas de reproducción)
- 16:9, de 8 a 20 min. Junta los episodios 1–N, reencuadrados a horizontal (en Three.js es solo cambiar el aspecto de la cámara), más escenas nuevas exclusivas y la rama que no ganó la votación como «final alternativo».
- Capítulos en la descripción y pantalla final con el siguiente recopilatorio.

### F3 · Leyenda animada (motor de búsqueda)
- 16:9, de 8 a 15 min, autoconclusiva, título orientado a búsqueda: «La leyenda de La Llorona (animada) | Terror mexicano».
- Reutiliza los personajes del pueblo como «la abuela cuenta…»: conecta el pilar 3 con la serie.

### F4 · Expediente (relleno de alto rendimiento)
- Short de 30–45 s, imagen fija con *parallax* + narrador. Se produce en 30 min.

## 1.5 Estrategia de subida

**Cadencia sostenible (10–15 h/semana)**
| Día | Subida |
|-----|--------|
| Martes 21:00 CDMX | Episodio Short (P1) |
| Jueves 21:00 | Expediente o leyenda en Short (P2/P3) |
| Sábado 21:00 | Episodio Short (P1); el voto del martes decide este episodio |
| Cada 2–3 semanas, domingo | Largo (recopilatorio o leyenda) |
| Diario | Responder comentarios en la primera hora; fijar el comentario de votación |

¿Por qué a las 21:00? Es la franja de consumo de terror (21:00–01:00), y México es tu mercado principal. Revísalo a la semana 6 con el informe «Cuándo están conectados tus espectadores».

**Regla de la votación (mecánica central)**
1. Cada episodio termina con un dilema A/B.
2. Comentario fijado: «🅰️ Abrir la puerta / 🅱️ Hacer caso a la abuela. ¡Vota respondiendo a este comentario!»
3. Encuesta en la pestaña Comunidad (cuando esté disponible) con la misma pregunta.
4. 72 h después: se cierra la votación y se produce el episodio con la opción ganadora.
5. Abre el siguiente episodio con «El 63 % eligió A…»: el espectador se ve reflejado y vuelve.
6. La rama perdedora se guarda para el recopilatorio largo («¿Qué habría pasado si…?»), y así ganas contenido exclusivo para el largo sin trabajo extra.

## 1.6 Sistemas de crecimiento

1. **Bucle serie → suscripción**: un Short no tiene sentido sin el anterior y el siguiente. Pon «Ep. 03» en la miniatura y el título, y agrupa los episodios en una lista de reproducción con el orden correcto. Enlaza el Short al vídeo relacionado (la función «vídeo relacionado» de Shorts) apuntando al recopilatorio largo.
2. **Bucle votación → regreso**: quien vota vuelve a ver si ganó. Avísalo en pantalla: «Sube el sábado».
3. **Bucle búsqueda → serie**: las leyendas captan tráfico de búsqueda y al final dicen «¿Conoces el pueblo que no duerme?» con una tarjeta a la lista de la serie.
4. **Multiplataforma**: el mismo MP4 vertical va a TikTok, Reels y Facebook. Allí no se monetiza igual, pero sirve como embudo: «capítulo completo en YouTube».
5. **Colaboraciones** (a partir de 1.000 suscriptores): haz cameos animados de otros narradores de terror en el pueblo, o propón un «crossover de leyendas» con canales de tamaño similar.

## 1.7 Marco de retención (resumen; detalle en 03)

- **Regla 1-3-7**: en el segundo 1 hay movimiento y sonido; en el segundo 3 llega la pregunta o el peligro; en el segundo 7 la primera revelación.
- **Bucles abiertos**: siempre hay al menos una pregunta sin responder en pantalla.
- **Ritmo visual**: cambio de plano cada 2–4 s en Shorts y cada 5–8 s en largos.
- **Subtítulos resaltados palabra a palabra** (ya los tienes): mantenlos siempre.
- **Sin pantallas negras ni logos al inicio.**
- **Final en bucle**: la última frase del Short conecta gramaticalmente con la primera.

## 1.8 Plan de monetización (resumen; detalle en 06)

| Etapa | Suscriptores | Activar |
|-------|--------------|---------|
| 0 | 0–500 | Nada; solo audiencia. Formulario de lista de correo «Únete al pueblo» (opcional) |
| 1 | 500 + requisitos | YPP nivel de apoyo de fans: Super Thanks, Super Chat, membresías |
| 2 | 1.000 + 4.000 h o 10 M de vistas de Shorts | YPP completo: anuncios y reparto de ingresos de Shorts |
| 3 | 5.000+ | Producto digital (libro ilustrado PDF «Las reglas del pueblo»), afiliados de audio/terror, merch con el reloj 3:33 |
| 4 | 20.000+ | Patrocinios (VPN, apps de audiolibros, juegos de terror), episodios anticipados para miembros |

## 1.9 Cronograma de ejecución semanal

### Fase 0 · Preparación (semana 0, ~8 h)
- [ ] Decidir el nombre y crear el canal (cuenta de marca).
- [ ] Banner, avatar (el reloj 3:33) y descripción con palabras clave: terror mexicano, historias de terror animadas, leyendas mexicanas.
- [ ] Listas de reproducción: «El pueblo que no duerme (en orden)», «Expedientes del pueblo», «Leyendas mexicanas animadas».
- [ ] Verificar la cuenta por teléfono (activa miniaturas personalizadas y vídeos de más de 15 min).
- [ ] Preparar con antelación los episodios 01, 02A/02B y 03, y tres Expedientes.
- [ ] Revisar `episodio-01.mp4` con la checklist de calidad de `05-produccion-3x.md`.

### Fase 1 · Lanzamiento y aprendizaje (semanas 1–4)
Meta: 12 Shorts publicados, descubrir qué gancho funciona, 100–300 suscriptores.
| Semana | Martes | Jueves | Sábado | Domingo |
|---|---|---|---|---|
| 1 | Ep. 01 La llegada | Expediente: la regla de las 3:33 | Ep. 02 (rama ganadora) | Revisión de analíticas (30 min) |
| 2 | Ep. 03 | Leyenda corta: La Llorona (Short) | Ep. 04 | Revisión |
| 3 | Ep. 05 | Expediente: ¿Quién es la figura? | Ep. 06 | **Largo nº 1: recopilatorio Ep. 1–6 (~10 min)** |
| 4 | Ep. 07 | «Tú decidiste»: resultados de las votaciones | Ep. 08 | Revisión mensual (ver 07) |

### Fase 2 · Tracción (semanas 5–12)
Meta: 500 suscriptores, 1.000 horas, una serie de 16 episodios cerrando la temporada 1.
- Mantén la cadencia de 3 Shorts por semana.
- Un largo cada 2 semanas, alternando recopilatorio y leyenda animada (La Llorona, El Charro Negro, La Mujer de Blanco, El Nahual).
- A partir de la semana 6, una prueba A/B de miniatura en cada largo («Probar y comparar»).
- Semana 8: revisa qué episodio retuvo mejor y duplica ese tipo de gancho.
- Semana 12: final de temporada en un largo de 15–20 min con un final que se decide en directo en el chat (estreno con chat).

### Fase 3 · Escala (semanas 13–26)
Meta: 1.000 suscriptores + 4.000 h → solicitar el YPP.
- Temporada 2 («El otro pueblo») + una serie corta de leyendas de 5 capítulos.
- Sube a 4 Shorts por semana si los datos lo justifican (vistos vs. deslizados ≥ 70 %).
- Largo semanal si la producción lo permite.
- Primer estreno en vivo con votación en el chat.
- Al llegar a 500 suscriptores: activa el nivel de apoyo de fans.

### Fase 4 · Monetización y sistema (semanas 27–52)
- Revisión del YPP (puede tardar ~1 mes). Mientras tanto, nada de cambios bruscos de nicho.
- Producto digital, merch y primeros patrocinios.
- Contrata o automatiza la edición de los recopilatorios y la reutilización en TikTok/Reels.

### Rutina semanal fija (~12 h)
| Bloque | Tiempo | Tarea |
|-------|--------|-------|
| Lunes | 2 h | Escribir 2 guiones de episodio + 1 Expediente (con la plantilla JSON) |
| Martes | 2 h | Generar voces + renderizar el Ep. A; publicar a las 21:00; responder 30 min |
| Miércoles | 1,5 h | Miniaturas + revisión de comentarios y votos |
| Jueves | 2 h | Producir el Expediente o la leyenda; publicar |
| Viernes | 2 h | Producir el episodio ganador del voto |
| Sábado | 1 h | Publicar + comunidad |
| Domingo | 1,5 h | Revisión semanal de analíticas + planificar la semana; ensamblar el largo cada 2–3 semanas |
