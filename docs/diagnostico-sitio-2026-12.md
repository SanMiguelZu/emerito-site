# Diagnóstico del sitio emerito.co (10 dic 2026)

## Qué pasó

El 10 de diciembre el sitio dejó de responder (`503 usage_exceeded`) porque el equipo **Wolfoxies** de Netlify gastó los 300 créditos del plan gratis.

- La causa fue el **ancho de banda**. Netlify cobra 20 créditos por GB desde abril de 2026, así que 300 créditos equivalen a unos 15 GB al mes.
- No fueron los despliegues: ninguno ese ciclo. El sitio tampoco usa formularios ni funciones de Netlify.
- Cada visita descargaba todos los videos de la página, porque usaban `autoplay`. El home pesaba 15,7 MB y Bacano Go 45 MB.

## Lo que se corrigió (rama `perf/media-optimization`)

| Cambio | Detalle |
|---|---|
| Videos recomprimidos | Los 20 mp4 del sitio, en H.264, con un máximo de 960–1280 px y sin pista de audio (todos se reproducen en silencio). En total pasan de 84,6 MB a 23,5 MB. Turntable de la rana: 10,7 → 0,7 MB. |
| Carga diferida de videos | `autoplay` se cambió por `preload="none"` y un script en `BaseLayout` que reproduce cada video al acercarse a la pantalla y lo pausa al salir. Al abrir una página no se descarga ningún video que no esté a la vista. |
| PNG a WebP (Zero Risk Zone y proceso 3D) | UniformScene_Storyboard 8,1 → 0,28 MB; 3DCharacters 6,5 → 0,04 MB; TheProblem 3,1 → 0,32 MB; Sticker_Luisa 2,2 → 0,16 MB; Opciones 0,38 → 0,07 MB. |
| `loading="lazy"` | Se añadió a las imágenes debajo del pliegue que no lo tenían: footer, tarjetas del home, personajes del caso ES y turnarounds de Palmódromo. |
| `public/_headers` | Caché de 7 días para `/images/*` y caché inmutable para `/_astro/*`. Antes Netlify obligaba a revalidar en cada visita. |

**Peso total de medios por página, si se recorre completa:**

| Página | Antes | Ahora | Al abrir |
|---|---|---|---|
| Home | 15,7 MB | 2,1 MB | ~0,9 MB |
| Bacano Go | 45,3 MB | 19,0 MB | ~2,4 MB |
| Palmódromo | 27,3 MB | 9,1 MB | depende del scroll |
| Zero Risk Zone | 20,1 MB | < 1 MB | < 1 MB |
| Proceso personaje 3D | 12,6 MB | 2,3 MB | — |

El PNG `Opciones.png` se conservó porque la versión pendiente de la página de proceso 3D (en `blog/prospectiva-empresas-foresight`) todavía lo usa. Cuando se publique esa versión, conviene apuntarla a `Opciones.webp`.

## Mejoras recomendadas

### Prioridad alta: costo y estabilidad

1. **Hosting.** Aun optimizado, el plan gratis de Netlify da unos 15 GB al mes y cada despliegue a producción cuesta 15 créditos.
   - Opción A: mudar a **Cloudflare Pages**, que tiene ancho de banda ilimitado gratis y un límite de 25 MB por archivo (el sitio cumple).
   - Opción B: Netlify Personal (USD 9 al mes, unos 50 GB).
   - En cualquier caso, agrupar cambios en pocos despliegues.
2. **Borrar 107 MB de medios sin usar en `public/`** (45 archivos). Se publican y cualquiera que tenga el enlace los puede descargar. Los más grandes:
   - `carnaval_icons_2023 (1080p).mp4` (15,6 MB)
   - `LaMotomami_Presentacion.mp4` (14,8 MB)
   - `Interiores HALA.mp4` (9,7 MB)
   - `Mocap.mp4` (7,3 MB)
   - `Banano (2).png` (7 MB)

   Los originales quedan en el historial de git.
3. **`Twitter_Reel_Web.mp4` (6,2 MB, 30 s).** Es lo más pesado que queda. Conviene recortarlo o reemplazarlo por un embed de YouTube o Vimeo, que no cuesta ancho de banda.
4. **Turnarounds animados de Palmódromo** (3 WebP animados de 1,7–1,9 MB cada uno). Ya cargan en diferido; se podrían bajar los cuadros o la resolución.
5. **Regla para medios nuevos:** imágenes en WebP de menos de 300 KB y videos de menos de 2 MB. Por ejemplo, `ConceptosBasicosProspectiva.png`, que está pendiente, debería subirse como WebP.

### Prioridad media: experiencia y rendimiento

6. **Posters en los videos.** Mientras el video carga se ve una caja vacía. Hay que generar un `poster` (primer cuadro en WebP de unos 30 KB) para cada uno.
7. **Google Fonts.** Se cargan 3 familias con unos 25 pesos en total (Fraunces 10, Hanken Grotesk 6, Spline Sans Mono 4). Conviene dejar solo los pesos que se usan y servirlas desde el propio sitio (sin el dominio de Google).
8. **Scripts de terceros.** GTM carga Meta Pixel (unos 220 KB de JS) y Microsoft Clarity en todas las páginas. Ambos están declarados en la política de privacidad nueva, pero no hay banner de consentimiento. Se podría cargarlos solo tras aceptar o cuando la página ya terminó de cargar.
9. **Página 404 propia.** No existe `404.html`, así que Netlify muestra la suya.
10. **165 enlaces a `/#contacto`.** El punch list prevé apuntarlos a `/contact/` cuando exista el quiz.
11. **`prefers-reduced-motion`.** Los videos en bucle no respetan esta preferencia. Se podrían dejar en pausa con un botón de reproducir.

### Prioridad media: SEO (coincide con el ítem 9 del punch list)

12. **Datos estructurados.** Ninguna página tiene JSON-LD. Faltan Organization o LocalBusiness (Medellín) en todo el sitio, Article en los blogs y VideoObject en los proyectos.
13. **Imagen OG por página.** Las 42 páginas comparten `og-default.png`. Los proyectos y blogs deberían tener la suya.
14. **Títulos de proyectos genéricos e iguales en EN y ES**, como "Bacano Go! | Emerito". Conviene añadir la palabra clave, por ejemplo "Bacano Go!: 3D character animation & mocap | Emerito".
15. **Títulos y descripciones largos.**
    - Títulos de blogs de 100–104 caracteres: Google corta en unos 60.
    - Unas 12 meta descripciones de 170–215 caracteres: Google corta en unos 160.

### Lo que está bien

- Cada página tiene un solo H1, canonical y hreflang (EN, ES y x-default).
- Todas las imágenes tienen alt.
- No hay enlaces internos rotos.
- `robots.txt` y el sitemap están correctos.
- Elemento LCP del home (la rana): unos 650 ms en local, sin saltos de diseño (CLS 0).
