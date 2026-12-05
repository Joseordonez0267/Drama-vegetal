# 4. Cómo crece un canal: el algoritmo explicado y aplicado

## 4.1 El modelo mental correcto

El «algoritmo» no es un juez que premia canales: es un sistema que intenta predecir **qué vídeo va a satisfacer más a cada persona concreta en ese momento**. No compites contra otros canales; compites por la siguiente media hora de Ale. Las señales principales:

1. **¿Hace clic?** (CTR sobre impresiones).
2. **¿Se queda?** (duración media, % visto; en Shorts, «vistos vs. deslizados»).
3. **¿Le gustó?** (encuestas de satisfacción, me gusta, comentarios, compartidos y que *no* pulse «No me interesa»).
4. **¿Vuelve?** (espectadores recurrentes, sesiones que continúan en YouTube después de tu vídeo).

Ninguna métrica se interpreta sola: un CTR del 12 % con una retención del 20 % le dice a YouTube que la miniatura engaña.

## 4.2 Los conceptos, uno a uno

| Concepto | Qué es | Cómo moverlo en este canal |
|---|---|---|
| **Impresiones** | Veces que tu miniatura o tu Short se mostraron en YouTube | No las controlas directamente: llegan cuando las demás métricas son buenas. Más vídeos buenos significan más oportunidades |
| **CTR** | Clics ÷ impresiones (largos) | Miniatura con cara + amenaza + 3:33, y un título con curiosidad. Un 4–10 % es sano; baja de forma natural cuando el vídeo llega a público frío, y es normal |
| **Duración media / % visto** | Cuánto se ve de cada vídeo | Gancho en 3 s, reinicios cada 2–3 min, sin relleno |
| **Gráfico de retención** | Curva segundo a segundo | Una caída inicial menor del 30 % en los primeros 30 s de un largo es buena; las subidas indican partes que se vuelven a ver (repítelas) |
| **Vistos vs. deslizados** (Shorts) | % de gente que no desliza al aparecer el Short | El factor nº 1 en Shorts: el primer fotograma tiene que tener movimiento y texto, ya |
| **Espectadores recurrentes** | Personas que ya te han visto antes | La serie y la votación existen precisamente para esto |
| **Tráfico de vídeos sugeridos** | Te recomiendan junto a otros vídeos | Largos relacionados con lo que ve tu público: leyendas, terror animado. Pantallas finales y listas que encadenan vídeos |
| **Tráfico de búsqueda** | Te encuentran buscando | Leyendas con el nombre exacto en el título y en las primeras 2 líneas de la descripción |
| **Inicio / Explorar** | Te recomiendan en la portada | Se gana con satisfacción alta sostenida: CTR y retención por encima de los vídeos de tu mismo público |
| **Feed de Shorts** | Recomendación vertical | Cada Short se prueba con un pequeño grupo; si retiene, se amplía en oleadas. Por eso un Short puede despegar días o semanas después |

## 4.3 Shorts y largos: cómo combinarlos

- **Shorts** = descubrimiento barato y suscriptores. Sus visualizaciones **no** cuentan para las 4.000 horas (solo para la vía de 10 M de vistas en 90 días).
- **Largos** = horas de reproducción, ingresos por anuncio más altos y relación profunda con el espectador.
- **Puente**: cada Short de episodio enlaza como «vídeo relacionado» al recopilatorio largo. Cada largo de leyenda termina en la lista de la serie. Así el tráfico de los Shorts se convierte en horas.
- YouTube evalúa los Shorts y los largos de un mismo canal con públicos distintos: que fracase un Short no «penaliza» tus largos.

## 4.4 Frecuencia de publicación

- **La consistencia gana a la cantidad**, porque entrena al espectador recurrente. Aun así, publicar más da más oportunidades, siempre que la calidad no caiga.
- Recomendado: **3 Shorts por semana + 1 largo cada 2 semanas** (ver `01`). Sube a 4–5 Shorts solo si vistos vs. deslizados se mantiene ≥ 70 %.
- No borres vídeos flojos; ocúltalos solo si confunden la identidad del canal (por ejemplo, La Tuna mezclada con el terror).
- Publicar a una hora fija ayuda a la comunidad, no al algoritmo. Elige la hora pensando en tus espectadores, no en un «truco».

## 4.5 Métodos de prueba (método científico)

**Regla**: cambia **una variable** cada vez y mide durante el tiempo suficiente.

| Prueba | Cómo | Cuánto esperar | Decide por |
|---|---|---|---|
| Miniatura | «Probar y comparar» de YouTube (hasta 3 variantes) | Hasta que YouTube declare ganadora (1–2 semanas) | Tiempo de reproducción (es el criterio de YouTube) |
| Título | Cambio manual a las 48–72 h si el CTR es menor del 3 % | 72 h tras el cambio | CTR + vistas por hora |
| Gancho del Short | Dos Shorts del mismo tipo con ganchos de fórmula distinta (regla vs. resultado del voto) | 7 días | Vistos vs. deslizados |
| Duración del Short | Episodios de 60 s vs. 85 s | 4 pares de episodios | % visto + suscriptores ganados |
| Hora | Bloques de 3 semanas a las 19:00 vs. 21:00 | 3 semanas cada uno | Vistas en las primeras 24 h |
| Voz del narrador | TTS actual vs. voz diseñada de mayor calidad | 4 episodios cada una | Retención en los primeros 15 s |

Lleva un registro en `canal/registro-pruebas.csv`: fecha, vídeo, variable, A, B, resultado y decisión (plantilla en `07`).

## 4.6 Tácticas de optimización (checklist al publicar)

**Largos**
- [ ] Palabra clave al principio del título (en las leyendas).
- [ ] Las 2 primeras líneas de la descripción repiten la promesa y la palabra clave.
- [ ] Capítulos con marcas de tiempo (mejora la búsqueda y la navegación).
- [ ] 3–5 hashtags relevantes como mucho.
- [ ] Subtítulos SRT subidos (ya tienes los `.ass`: conviértelos). Añade subtítulos en inglés para ampliar el público.
- [ ] Pantalla final con un vídeo concreto + suscripción; tarjeta en el pico de retención.
- [ ] Añadido a la lista correcta.
- [ ] Comentario fijado con pregunta o votación.
- [ ] Declarado el «contenido alterado o sintético» solo cuando muestres personas o hechos reales de forma realista (en la animación ficticia no hace falta, pero revísalo en cada vídeo).

**Shorts**
- [ ] Primer fotograma con movimiento + texto + sonido de marca.
- [ ] Título con emoción + `#terror #historiasdeterror` (#shorts no es necesario).
- [ ] «Vídeo relacionado» apuntando al largo.
- [ ] Final en bucle.
- [ ] Comentario de votación fijado en el primer minuto.
- [ ] Música o efectos sin derechos (biblioteca de audio de YouTube o generados).

**Primera hora tras publicar**
- Responde a todos los comentarios (con el tono del narrador o de los personajes, como Daniel o la Abuela, que suma fidelidad).
- Comparte en la Comunidad (con una encuesta A/B cuando esté disponible) y en TikTok/Reels.
- No compres vistas ni pidas «sub por sub»: arruinan las señales de satisfacción.

## 4.7 Convertir espectadores en suscriptores

La gente se suscribe cuando cree que **el próximo vídeo** también le va a gustar. Por eso:
1. **Dale un motivo con fecha**: «La parte 3 sale el sábado y se decide con tu voto.»
2. **Hazlo serie**: numeración visible y lista de reproducción. Quien ve el Ep. 3 sin haber visto el Ep. 1 se suscribe para no perderse el resto.
3. **Pídelo después de dar valor**: en el minuto 2–3 del largo o en el pico emocional, nunca en el segundo 5.
4. **Identidad compartida**: «vecinos del pueblo». La gente se suscribe a una comunidad, no a un canal.
5. **Página de canal que convierte**: tráiler del canal para no suscriptores (el Ep. 01 o un tráiler de 45 s) y secciones con «Empieza aquí», la lista en orden y las leyendas.
6. **Mira «Suscriptores por vídeo»** en Analytics y haz más de lo que convierte (probablemente los episodios con cliffhanger fuerte).

**Metas de conversión**: 1 suscriptor por cada 100–300 vistas de Short y 1 por cada 50–150 vistas de largo. Si lo superas, lo estás haciendo muy bien.

## 4.8 Errores que frenan el crecimiento

- Cambiar de nicho cada pocas semanas: el algoritmo deja de saber a quién mostrarte.
- Miniaturas que no cumplen lo que prometen: suben el CTR, hunden la retención y la satisfacción.
- Introducciones con logo, «hola a todos» o recapitulaciones de 20 s.
- Juzgar un vídeo en 2 horas: los Shorts se evalúan en oleadas durante días.
- Seguir publicando más de lo que la calidad aguanta.
- Producir en masa vídeos casi idénticos (el riesgo de contenido no auténtico para el YPP).
