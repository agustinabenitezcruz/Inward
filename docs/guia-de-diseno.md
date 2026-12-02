# INWARD · Guía de diseño para Claude

> **Para quién es este archivo.** Subilo a un Proyecto de Claude (o pegalo como instrucciones). Le explica a Claude cómo está diseñado el sitio **inwardpro.com**, para que cualquier landing, sección, mail o pieza nueva que le pidas siga el mismo diseño y no se aleje de lo que ya está publicado.
>
> **Cómo usarlo.** Pedí lo que necesites con normalidad, por ejemplo: *"Armá una landing para el visa Talent con los servicios incluidos, reseñas y un FAQ"*. Claude va a usar los colores, tipografías y componentes de esta guía.

---

## 1. Instrucciones para Claude

Cuando trabajes para INWARD:

1. **Usá sólo los elementos de este documento.** Antes de inventar un componente nuevo, fijate si alguno de la sección 5 resuelve lo mismo.
2. **Respetá los tokens tal cual** (sección 3). No inventes colores, sombras, tipografías ni radios nuevos.
3. **Nunca inventes datos.** Cifras, notas de Google, testimonios, plazos, precios, requisitos legales y logos de clientes son siempre reales y los da INWARD. Si falta un dato, dejá un marcador visible tipo `[DATO A CONFIRMAR]` y avisalo.
4. **Idioma:** el sitio es en francés (con versiones EN y ES). Escribí en el idioma que se te pida, con acentos correctos.
5. **Si algo de lo que te piden contradice esta guía**, hacelo igual si te lo confirman, pero avisá qué regla rompe y proponé la alternativa dentro del sistema.
6. **Entregá código simple:** HTML + CSS + un poco de JavaScript, sin frameworks ni librerías, igual que el sitio actual. Todo color sale de una variable CSS.

---

## 2. Personalidad de la marca

INWARD es una consultora de inmigración y movilidad internacional en Francia. Habla a dos públicos:

- **Empresas (B2B):** responsables de RRHH y movilidad. Buscan seriedad, cumplimiento y rapidez.
- **Particulares (B2C):** expatriados que se instalan en Francia. Buscan claridad, cercanía y tranquilidad.

El diseño tiene que transmitir: **experto pero humano, claro, ordenado, contemporáneo.** Mucho aire, pocas cosas por pantalla, fotografía real del equipo, color usado con disciplina.

Tono de los textos: directo, cálido, sin jerga legal innecesaria. Frases cortas. Verbos de acción en los botones ("Demander un devis", "Évaluer mon dossier").

---

## 3. Tokens (copiar tal cual)

```css
:root{
  /* Fondos */
  --ground:#ffffff;      /* fondo principal */
  --surface:#eeeeee;     /* fondo alterno de sección */
  --surface-2:#e3e3e6;   /* pistas, placeholders */

  /* Texto */
  --text:#101010;        /* texto principal */
  --text-2:#3d3d5c;      /* texto secundario */
  --text-3:#71718f;      /* notas, fechas, etiquetas */

  /* Acento: azul noche. Único color de acento */
  --accent:#202045;
  --accent-soft:rgba(32,32,69,.09);
  --fill:#202045;        /* relleno oscuro: botón secundario, footer, etiquetas */
  --fill-hi:#15152e;     /* hover del relleno oscuro */

  /* Tintes: SOLO como relleno de piezas chicas, con texto #101010 encima */
  --tint-1:#55ffd2;      /* menta: botón principal */
  --tint-2:#ebff76;      /* amarillo: sólo excepciones claras */
  --tint-3:#d2d2ff;      /* lila: EL color de acento para números, íconos, barras, estados */

  /* Líneas y sombras */
  --line:rgba(32,32,69,.15);
  --line-strong:rgba(32,32,69,.3);
  --shadow:rgba(32,32,69,.24);
  --error:#b3261e;

  /* Tipografía */
  --font-display:"Outfit","Figerona","Helvetica Neue",Arial,sans-serif;
  --font-body:"Jost","Walkway","Helvetica Neue",Arial,sans-serif;

  /* Movimiento */
  --ease-out:cubic-bezier(.23,1,.32,1);
  --ease-soft:cubic-bezier(.33,0,.18,1);
  --ease-io:cubic-bezier(.77,0,.175,1);

  /* Layout y formas */
  --max:1360px;                  /* ancho máximo de contenido */
  --pad:clamp(20px,4.5vw,64px);  /* margen lateral */
  --nav-h:72px;                  /* alto del header */
  --band-gap:65px;
  --r:18px;        /* tarjetas, imágenes, paneles */
  --r-sm:10px;     /* campos de formulario */
  --r-band:28px;   /* bandas grandes */
}
```

### Tipografía

| Uso | Fuente | Tamaño | Peso | Interletrado |
|---|---|---|---|---|
| H1 | Outfit | `clamp(2.15rem,3.9vw,3.55rem)` | 500 | -0.032em |
| H2 | Outfit | `clamp(1.95rem,3.4vw,3rem)` | 500 | -0.026em |
| H3 | Outfit | `clamp(1.1rem,1.45vw,1.3rem)` | 500 | -0.012em |
| Cifras grandes | Outfit | `clamp(2rem,3.1vw,2.75rem)` | 500 | números tabulares |
| Texto | Jost | 17px, interlineado 1.62 | 400 | normal |
| Etiqueta (eyebrow) | Jost | 0.7rem, mayúsculas | 500 | 0.19em |

Outfit y Jost reemplazan en la web a las tipografías del brand book (Figerona y Walkway). Las fuentes se sirven desde el propio servidor (.woff2), **no desde Google Fonts**, por la normativa de privacidad francesa (CNIL).

---

## 4. Reglas de oro

**Color**
- **Un solo acento: azul noche `#202045`.** Para títulos destacados, links activos, botón secundario, footer.
- **Fondos de sección: sólo blanco y gris `#eeeeee`, alternando.** Nunca una sección entera de color saturado. Excepciones: el hero y el footer, que van en azul noche.
- **Los tintes (menta, amarillo, lila) son relleno de piezas chicas**: un botón, un número en píldora, un ícono, una celda. Siempre con texto negro `#101010` encima. Nunca como color de texto sobre blanco.
- El verde digital `#00ff5e` del brand book **no se usa** en la web (ilegible sobre blanco).
- **Lila es el acento de color por defecto**: números, íconos, círculos, barras, estados abiertos y categorías. Todos los números de una misma lista van en lila, no se alternan colores.
- **Menta es sólo para la acción principal (CTA)**: el botón principal y nada más. Nunca en números, íconos ni decoración.
- **Amarillo sólo cuando hace falta un color más**, como excepción clara y justificada (por ejemplo, la tarjeta que resume la nota de Google). Como mucho uno por pantalla.
- **Única excepción a lo anterior:** cuando hay exactamente 3 elementos iguales uno al lado del otro (como las 3 tarjetas del blog), se puede usar un tinte en cada uno: verde agua, lila y amarillo.

**Formas**
- Esquinas redondeadas con una escala única: 18 px tarjetas e imágenes, 10 px campos, 28 px bandas grandes, píldora (999px) botones y etiquetas.
- Excepción ya establecida: el footer corta recto.

**Marca**
- El logo aparece **dos veces por página**: header y footer. No usar el isotipo como viñeta, marca de agua ni decoración.

**Composición**
- Mucho aire. Densidad baja: pocas cosas por pantalla.
- Contenido centrado a 1360px máximo con márgenes laterales fluidos.
- Grillas con separación de 14px entre tarjetas.
- Fotografía real del equipo y la oficina (shooting de INWARD). No usar fotos de stock ni ilustraciones genéricas.

**Movimiento**
- Sutil y con intención: aparecer con un leve desplazamiento hacia arriba, elevar tarjetas 6px al hover, acercar fotos un 4,5% al hover.
- Usar siempre `--ease-out`. Duraciones entre 0,25 y 0,6 s.
- Todo respeta `prefers-reduced-motion` (sin animaciones si el usuario lo pide).
- Animaciones con CSS o `IntersectionObserver`, nunca con listeners de scroll.

---

## 5. Componentes que ya existen en el sitio

Cuando armes una sección nueva, combiná estos bloques.

### Botones
- **Principal:** píldora, fondo menta `--tint-1`, texto `#101010`, padding `.86em 1.5em`, 0.94rem, peso 500. Uno por bloque como máximo.
- **Secundario:** píldora azul noche `--fill`, texto blanco; hover `--fill-hi`.
- **Terciario (ghost):** transparente con borde `1px var(--line-strong)`.
- **Sobre el hero azul:** menta translúcido `rgba(85,255,210,.1)`, borde y texto menta.
- Los botones que llevan a otra página terminan en ` ›`.
- Hover: se elevan 2px con sombra suave. Al presionar se achican un 3%.

### Etiqueta (eyebrow)
Píldora chica azul noche con texto blanco en mayúsculas espaciadas. Va arriba del H2 para nombrar la sección.

### Header y mega menú
- Fijo, 72px. Logo INWARD (isotipo + palabra) a la izquierda, menús Entreprises · Particuliers · Ressources con chevron, selector FR | EN | ES y botón "Prendre rendez-vous".
- Sobre el hero: transparente, logo y textos en blanco, botón blanco. Al hacer scroll: blanco translúcido (`rgba(255,255,255,.82)` + blur), logo en azul noche y botón verde agua.
- Mega menú: panel blanco a todo el ancho, columnas de links con título en mayúsculas grises y una caja gris a la derecha con un texto corto y botón.

### Rail lateral
En escritorio ancho (más de 1240px), una columna de rayitas fija a la izquierda, una por sección; la de la sección visible se engrosa en azul noche. Se oculta sobre el hero.

### Heroes (siempre azul noche, nunca foto)
Todos con fondo azul noche `#202045`, H1 blanco y botones translúcidos (fondo `rgba(85,255,210,.1)`, borde y texto verde agua). La sección siguiente monta sobre el hero con esquinas superiores redondeadas de 28px.
- **Home:** 6 hexágonos de línea fina (lila y verde agua alternados) que se agrandan y desvanecen en loop lento, resplandor azul al centro, texto centrado, dos botones (uno por público).
- **Landing de visa / Qui sommes-nous:** resplandores difusos verde agua y lila muy suaves, texto centrado, un solo botón.
- **Particuliers:** texto a la izquierda; a la derecha órbitas concéntricas con el isotipo en un círculo blanco y etiquetas blancas flotando.
- **Entreprises:** texto centrado, dos círculos grandes de línea tenue e íconos en círculos que flotan alrededor.

### Métricas
Tres columnas separadas por líneas finas. Cifra grande en azul noche, descripción corta, barra fina lila. Siempre una nota debajo con la fuente de la cifra.

### Reseñas
Bloque con la nota grande (ej. 5/5), estrellas y link a Google, y al lado un carril horizontal de tarjetas grises con avatar, nombre, fecha, estrellas y texto cortado. **Sólo reseñas reales.**

### Texto + foto
Dos columnas: etiqueta, H2, uno o dos párrafos y botón principal a la izquierda; foto real con radio 18px a la derecha. Se usa como intro de landings de visa, "S'installer en France" y "L'histoire d'Inward".

### Servicios para empresas (lista con íconos)
Filas, no cajas: ícono de línea azul noche, título, chevron › y una descripción gris debajo. Al hover: fondo azul muy suave, línea de acento a la izquierda y la fila se corre. Al lado, etiqueta + H2 + texto + botón principal.

### Franja de logos de clientes
Fondo gris, etiqueta "Références" + H2 centrados, logos en fila que se desliza (marquesina) con los bordes desvanecidos. Gris al reposo, color al hover.

### Acordeón con foto (particulares)
Acordeón compacto en caja blanca con borde; la fila abierta toma fondo gris, texto azul y una línea lila abajo, el + gira. A la derecha, una foto grande que cambia según la fila abierta. Variante sin foto: título grande a la izquierda y acordeón a la derecha ("Vos démarches").

### Catálogo de visas
Grilla de tarjetas con foto, radio 18px, degradé oscuro abajo, etiqueta chica "VISA / TITRE DE SÉJOUR" y el nombre del visa en blanco. Hover: sube y la foto hace zoom. Debajo, botón "Je ne sais pas lequel me correspond ›".

### Tarjetas numeradas
Grilla de 4 columnas de tarjetas grises con borde y radio 18px, número en círculo lila arriba, título (y opcional texto) abajo. Para "Types de cartes Talent" y "Comment nous travaillons".

### Lista + foto (ventajas)
Lista numerada a la izquierda que avanza sola cada 4 s (barra azul que se llena bajo el ítem activo); foto grande a la derecha con el texto activo en blanco encima. "Caractéristiques du visa" cuando hay una sola lista.

### Características en pestañas
Cuando hay dos títulos o visas: selector en píldora con dos opciones (la elegida en azul noche), y debajo una caja blanca con el nombre a la izquierda y una lista con tildes en círculo lila a la derecha.

### Etapas del trámite
Caja blanca: a la izquierda un hexágono de trazo grueso que se dibuja en azul noche con el plazo en el centro; a la derecha las etapas con número en círculo lila que se iluminan una por una (la última, el resultado, en amarillo). Si hay dos procedimientos, selector en píldora arriba. Título siempre "Les étapes de la procédure".

### Checklist de servicios
"Ce que nous prenons en charge": caja blanca con la lista en dos columnas, cada ítem con tilde en círculo lila y separado por líneas finas.

### Beneficios + foto
Panel partido en dos: a la izquierda fondo gris con una lista de beneficios con tildes lila; a la derecha una foto real. Arriba, H2 y párrafo centrados.

### Índice de servicios
Lista numerada a la izquierda (el elegido con fondo azul noche y texto blanco) y a la derecha un panel con el número grande en lila, título, texto y botón principal.

### Dos formas de trabajar
Selector en píldora gris con dos opciones (la elegida en blanco con sombra) y debajo un panel blanco con título, texto y tarjetas internas numeradas. Para "Nos formules" y "Nos services".

### Celdas desplegables
"Soutien au nouvel arrivant": caja con etiqueta + H2 arriba y 4 columnas; cada celda con un + que gira y se pone lila al abrir, mostrando un texto corto.

### Equipo
Tarjetas blancas por persona: foto cuadrada en blanco y negro con botón de LinkedIn, nombre y rol en píldora lila, párrafo de presentación.

### Vídeo
Recuadro 16:9 con radio 18px sobre azul noche y botón de play redondo verde agua. El video de YouTube se carga sólo al hacer clic.

### Compromisos en pestañas
Seis pestañas numeradas; la elegida toma fondo gris y número lila, con una línea azul que se desliza. Debajo, la frase en Outfit azul noche y un número grande decorativo en lila. Botón "L'histoire d'Inward ›".

### Tarjetas de blog
Radio 18px, foto completa con degradé oscuro, categoría en mayúsculas de color, título blanco, extracto y "Lecture X min ›". Como son 3 tarjetas una al lado de la otra, cada categoría lleva un tinte: verde agua, lila y amarillo, en ese orden. Al hover se elevan con un brillo del color de su categoría. Arriba a la derecha, botón ghost "Tous les articles ›".

### FAQ
Acordeón dentro de un panel blanco con borde. Cada pregunta con número en píldora lila. La abierta: fondo gris, pregunta en azul, línea lila a la izquierda, chevron girado. Debajo, botón "Contactez une experte ›" y el aviso legal: las decisiones finales son de las autoridades.

### Formulario de contacto
- Selector Entreprise / Particulier en píldora (el elegido en azul noche).
- Campos con borde fino, radio 10px, foco con anillo azul suave. Error en rojo `#b3261e` con mensaje debajo.
- Opciones como píldoras seleccionables (la elegida en lila).
- Casilla de consentimiento obligatoria (RGPD). Botón de envío azul noche.

### Footer
Azul noche, logo + descripción corta + selector de idioma, cuatro columnas de links con títulos en mayúsculas grises, links que se vuelven lila al hover. Barra legal abajo: Mentions légales, Politique de confidentialité, Politique de cookies, Gérer mes cookies, Conditions générales, Réclamations.

---

## 6. Receta de una landing nueva

Orden recomendado (adaptar según el contenido, no agregar bloques por agregar):

1. **Header** (el mismo del sitio).
2. **Hero** azul noche (variante landing de visa): H1 con el servicio, una línea de subtítulo y un botón.
3. **Reseñas** de Google (sólo opiniones reales).
4. **Texto + foto** de introducción.
5. *(Si aplica)* **Tarjetas numeradas** con los tipos o categorías.
6. **Lista + foto** o **Características en pestañas**.
7. **Etapas del trámite** con el hexágono.
8. **Checklist de servicios**.
9. **Compromisos** (igual que la home).
10. **FAQ** propia del servicio.
11. **Contacto**: formulario.
12. **Footer** (el mismo del sitio).

Esta es la estructura de las landings de visa ya publicadas (por ejemplo /visas/talent/ y /visas/famille/).

Reglas: las secciones alternan blanco y gris. Un solo botón principal (menta) por sección. Cada sección empieza con etiqueta + H2.

---

## 7. Lo que NO hay que hacer

- ❌ Secciones enteras con fondo menta, amarillo o lila. El azul noche a sangre es sólo para el hero y el footer.
- ❌ Texto en menta, amarillo o lila sobre fondo blanco.
- ❌ Colores nuevos, degradados de colores, sombras fuertes o neones.
- ❌ Tipografías distintas a Outfit y Jost.
- ❌ Esquinas rectas en tarjetas o radios fuera de la escala.
- ❌ Logo repetido como decoración.
- ❌ Fotos de stock, ilustraciones genéricas o emojis como íconos.
- ❌ Cifras, reseñas, testimonios, precios o logos inventados.
- ❌ Menta en cualquier cosa que no sea el botón principal (números, íconos, etiquetas, decoración).
- ❌ Alternar colores en una misma lista de números o íconos: todos en lila (salvo la excepción de 3 elementos lado a lado).
- ❌ Muchos botones menta juntos: pierde fuerza la acción principal.
- ❌ Animaciones exageradas, rebotes, carruseles automáticos.
- ❌ Cargar fuentes desde Google Fonts en producción.

---

## 8. Antes de entregar, verificar

- [ ] Todos los colores salen de las variables de la sección 3.
- [ ] Secciones alternadas blanco / gris.
- [ ] Un botón principal por sección.
- [ ] Textos con acentos correctos y en el idioma pedido.
- [ ] Ningún dato inventado; los faltantes marcados como `[DATO A CONFIRMAR]`.
- [ ] Se ve bien en móvil (390px), tablet y escritorio, sin scroll horizontal.
- [ ] Contraste legible; campos y botones de al menos 44px de alto.
- [ ] Funciona sin animaciones (`prefers-reduced-motion`).
- [ ] Formularios con casilla de consentimiento RGPD.

---

**Referencias visuales:** el sitio publicado en https://www.inwardpro.com y el catálogo de elementos de INWARD (pedir el link a quien administra el sitio).
