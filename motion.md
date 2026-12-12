# MOTION — guía visual y de movimiento de Aprueba tu examen

Sitio: https://apruebatuexamen.cl

Lee este archivo **antes de diseñar, generar o animar** cualquier cosa: pantallas, correos,
videos (HyperFrames) o piezas para redes.

Esta es la dirección del rediseño del 2026-12-12. **El frontend desplegado todavía no la
aplica.** La fuente de verdad de los valores ya implementados es
`frontend/src/app/globals.css`; lo que aquí se marca como *nuevo* aún no existe en el código.

Sistema de diseño en Claude Design (tokens, componentes y Apruvi):
https://claude.ai/artifact/D6wfgvY3dMWnBsL73CsTZm (privado; hay que pedir acceso).

## Personalidad

Amigable, cálida y clara. Tema claro único (nunca modo oscuro). Nada agresivo ni "dark".
Nunca prometer que el estudiante aprobará el examen: se anima, no se garantiza.

## Principios

- **Simple antes que completo.** Cinco modos de estudio y nada más: interrogación con IA,
  flashcards, alternativas, definiciones y plazos de Procesal.
- **Una acción principal por pantalla.** Una segunda opción va como botón secundario o enlace.
- **La IA propone, el estudiante responde.** Antes de agregar un menú, filtro o ajuste, revisa
  si la IA puede resolverlo.
- **Ante la duda, quita.** Sin paneles de métricas, rachas, mapas de niveles, rankings ni XP.

## Colores

| Token | Hex | Uso |
| --- | --- | --- |
| `background` | `#fbf8f3` | Fondo general (crema cálido) |
| `foreground` | `#1f2430` | Texto principal |
| `surface` | `#ffffff` | Tarjetas, encabezado, diálogos |
| `muted` | `#5d6474` | Texto secundario |
| `line` | `#e7e1d6` | Bordes y divisores (decorativo: contrasta solo 1,2:1) |
| `brand` | `#2f5bd3` | Azul de marca: botón principal, enlaces, foco, cuerpo de Apruvi |
| `brand-strong` | `#2448ad` | Hover de botones, pies de Apruvi |
| `brand-soft` | `#e8eefc` | Relleno suave y plano |
| `on-brand` | `#ffffff` | Texto sobre azul |
| `accent` | `#f5a524` | Acento de Apruvi (borla, destellos); **nunca para texto** |
| `accent-soft` | `#fdf1dc` | Relleno ámbar plano |
| `success` | `#067647` | Respuesta correcta, acción completada |
| `danger` | `#b42318` | Errores y acciones destructivas |
| `warning` (*nuevo*) | `#8a5a00` | Tiempo por agotarse, pausa; sobre `accent-soft` |
| `info` (*nuevo*) | `#2f5bd3` | Avisos informativos; sobre `brand-soft` |

`success` y `danger` tienen casi la misma luminosidad: todo estado lleva además palabras o un
ícono.

Colores que solo usa Apruvi: birrete `#1f2a4d` (copa) y `#2b3864` (base), mejillas `#f7a8b8`.

**Sin degradados** ni manchas de color difuminadas en los fondos.

## Tipografía

- Familia única: **Geist** (Google Fonts, variable `--font-geist-sans`), con respaldo
  `-apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif` (correos).
- Títulos: `font-semibold` (600) con `tracking-tight`. H1 de pantalla 24–30 px; números
  grandes (nota, precio, porcentaje) 30–36 px.
- Texto: 16 px, interlineado 1,5–1,6. Secundario 14 px en `muted`. Etiquetas pequeñas 12 px.
- Botones: 16 px, `font-semibold`. Cronómetros en monoespaciada.
- Un título por pantalla y no más de tres tamaños de letra.
- Idioma: español de Chile, trato de "tú", sin lenguaje de género innecesario. Sin emoji.

## Formas y layout

- Radios: botones 12 px, tarjetas 16–24 px, campos y alertas 8 px, píldoras `rounded-full`.
- Tarjetas con borde de 1 px y sin sombra. `shadow-sm` en el botón principal, `shadow-xl`
  solo en diálogos.
- Sin tarjetas dentro de tarjetas, sin íconos dentro de cuadros de color y sin nodos estilo
  juego.
- Íconos: trazo de 2 px, puntas redondeadas, 24×24 (SVG propios, sin librerías).
- **Se diseña primero para escritorio** (1280 px) y se revisa en 768 y 390 px, sin
  desplazamiento horizontal.
- La zona de estudio es una columna centrada de unos 672 px; la portada y el encabezado llegan
  a 1152 px. Mucho aire: 24 px entre bloques y 40 px entre secciones.

## Apruvi (mascota)

Bolita azul (`brand`) con guatita blanca, ojos grandes con brillo, mejillas rosadas, sonrisa
pequeña, bracitos y birrete azul marino con borla `accent`. Componente:
`frontend/src/components/apruvi.tsx` (viewBox 120×130). Personaje original: no imitar
mascotas de otras marcas.

**En el producto es la cara de la IA:** aparece solo donde la IA interroga, explica o corrige.
No va de adorno, en estados vacíos ni en fondos, y hay a lo más uno visible a la vez.

| Expresión | Cuándo | En el código |
| --- | --- | --- |
| Neutral | Al preguntar o presentarse | Sí |
| Piensa | Mientras evalúa | *Nueva* (en el sistema de diseño) |
| Celebra | Respuesta correcta | *Nueva* |
| Anima | Error o invitación a seguir | *Nueva* |

48 px junto a un mensaje; 96 px cuando protagoniza un momento.

## Reglas de timing

| Movimiento | Duración | Curva | Detalle |
| --- | --- | --- | --- |
| Respiración de Apruvi | 3,8 s, infinito | ease-in-out | escala (0,985 ; 1,035) desde los pies, pico al 45 % |
| Sombra de Apruvi | 3,8 s | ease-in-out | se achica a 0,94 al inhalar |
| Parpadeo | 5,2 s | ease-in-out | ojos a scaleY 0,1 entre el 92 % y el 95 % |
| Borla del birrete | 3,8 s | ease-in-out | rota de −5° a 6° desde arriba |
| Puntos de carga | 0,9 s, desfase 150 ms | ease-in-out | suben 5 px |
| Frase de carga | 0,4 s | ease-out | entra subiendo 4 px; cambia cada 1,8 s |
| Entrada de diálogo (pop-in) | 0,45 s | cubic-bezier(0.2, 0.9, 0.3, 1.3) | de 0,85 y +12 px a su lugar, con rebote |
| Hover y foco | ~150 ms | por defecto | |

Dentro del producto nada se mueve en bucle salvo Apruvi y los puntos de carga. Siempre
respetar `prefers-reduced-motion`: sin animaciones en loop.

El salto de carga, la llama de la racha y el avance por el mapa siguen en el código
(`globals.css`), pero salen con el rediseño: no los uses en piezas nuevas.

## Para video y redes

- Usa estos colores y Geist; Apruvi como protagonista (aquí sí, es la marca hablando); fondos
  crema o de color plano.
- Movimiento con rebote suave (como el pop-in), nunca brusco ni oscuro.
- Cierre con la marca: logo (birrete en cuadrado azul) + "Aprueba tu examen" +
  apruebatuexamen.cl.
