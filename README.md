# Aprendiendo Checo 🇨🇿

Curso autodidacta e interactivo de **checo para hispanohablantes**, inspirado en
la metodología **Assimil**. Diálogos cotidianos, pronunciación figurada en español,
notas gramaticales y actividades de fijación — todo en HTML+CSS puro, sin
dependencias ni build.

**🌐 Sitio en vivo:** https://projects.rolandoandrade.me/aprendiendo-checo/

## Características

- 📖 **Lecciones tipo Assimil** con 10–15 frases reales por capítulo.
- 🔊 **Botón de pronunciación** por frase usando la Web Speech API del navegador
  (voz `cs-CZ` cuando el sistema la tiene instalada).
- 🎨 **Colores por género gramatical** para fijar visualmente masculino animado /
  inanimado, femenino y neutro.
- ✍️ **Tres actividades por lección:** comprensión pasiva, traducción activa y
  gramática con huecos, con soluciones ocultables.
- 🌙 **Modo claro/oscuro** automático según el sistema.
- 📱 Diseño responsive, tipografía Lora.

## Estructura del curso

| Bloque | Lecciones | Tema |
| ------ | --------- | ---- |
| 1 · Supervivencia    | 1–7   | Saludos, ser/estar, procedencia, números, familia, gustos |
| 2 · La ciudad        | 8–14  | Direcciones, compras, horas, rutina, precios, adjetivos |
| 3 · Vida social      | 15–21 | Tabernas, futuro, ocio, negación, clima |
| 4 · Pasado e inmersión | 22–28 | Pasado, aspecto verbal, profesiones, los 7 casos |

Estado actual: **Lecciones 1 y 2 disponibles**; el resto en preparación.

## Estructura del repositorio

```
index.html                       Página índice / hoja de ruta del curso
lecci_n_1_hola_en_praga.html     Lección 1 — ¡Hola en Praga!
lecci_n_2_de_d_nde_eres.html     Lección 2 — ¿De dónde eres?
PROMPT.md                        Prompt de generación con la plantilla fija
TEMPLATE-pronunciacion.md        Snippet del botón TTS para reutilizar
```

## Cómo añadir una lección

1. Genera el HTML con el prompt de [`PROMPT.md`](PROMPT.md) (ya incluye el botón de
   pronunciación en la plantilla).
2. Guarda el archivo como `lecci_n_N_titulo.html` en la raíz.
3. Enlázalo en `index.html` y cambia su badge de *Próximamente* a *Disponible*.
4. `git add . && git commit && git push` — GitHub Pages republica automáticamente.

## Desarrollo local

No requiere build. Abre `index.html` en el navegador, o sirve la carpeta:

```bash
python3 -m http.server 8000   # luego abre http://localhost:8000
```

## Licencia

[MIT](LICENSE) © 2026 Rolando Andrade
