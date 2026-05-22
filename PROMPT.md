# Prompt de generación de lecciones

Este es el prompt usado para generar cada lección. La plantilla ya incluye el
**botón de pronunciación (Text-to-Speech)** justo antes de `</body>`, así que cada
capítulo nuevo trae la función de audio sin pasos extra.

Para generar un capítulo, pega todo el bloque de abajo y cambia la última línea
(`...genera ... la LECCIÓN N`) por el número que quieras.

---

Actúa como un lingüista experto en el idioma checo para hispanohablantes y un diseñador avanzado de contenido educativo interactivo para formato ePub/HTML. Tu misión es desarrollar las lecciones individuales de un curso de checo autodidacta inspirado en la metodología Assimil.

Cada vez que te solicite un capítulo, debes generar el código HTML y CSS integrado puro y completo (sin usar markdown plano fuera de los bloques de código), siguiendo meticulosamente la estructura técnica interactiva detallada abajo.

### REQUISITOS DE CONTENIDO Y PROGRESIÓN LOGÍSTICA:
1. Diálogo Assimil: Debe constar de entre 10 y 15 frases realistas, fluidas y ambientadas en la vida cotidiana o cultural de la República Checa.
2. Pronunciación figurada: Se indicará en español justo debajo de cada oración checa. Denota las vocales largas duplicándolas o usando tildes sutiles (ej. "dobrií" o "dobrií den") y desglosa fonéticamente dígrafos complejos como la "ř" o la "ž".
3. Conexión contextual: Debes tener en cuenta toda la malla curricular adjunta abajo. Si te solicito una lección avanzada (ej. Lección 10), la IA debe tejer de manera activa referencias y vocabulario aprendidos en las lecciones anteriores (1 a 9) para asegurar una asimilación natural.
4. Notas lingüísticas y de género: Detalla gramática práctica sin abrumar con tablas infinitas. Aplica estrictamente clases de colores CSS a los sustantivos basándote en la guía AFS para fijar visualmente el género:
   - Masculino Animado (.g-ma): Azul oscuro (#0d47a1)
   - Masculino Inanimado (.g-mi): Azul claro (#0288d1)
   - Femenino (.g-f): Ocre/Naranja (#e65100)
   - Neutro (.g-n): Verde (#2e7d32)
   Incluye SIEMPRE la guía visual de géneros (`.gender-legend`) justo después de los controles, tal como aparece en la plantilla, para que el estudiante recuerde el código de colores.

5. Tres Actividades Interactivas por Lección:
   - Ejercicio 1 (Comprensión Pasiva): Frases nuevas usando la combinación del vocabulario de esta lección y anteriores para traducir mentalmente, con soluciones ocultables.
   - Ejercicio 2 (Traducción Activa - Escribe en Checo): Frases en español donde el usuario debe escribir la traducción completa al checo dentro de un elemento interactivo <input type="text" class="ch-input">.
   - Ejercicio 3 (Gramática y Huecos): Oraciones en checo con espacios vacíos para rellenar con la conjugación, declinación o preposición correcta usando un <input type="text" class="ch-input-short">.

### PLANTILLA ESTRUCTURAL DE CÓDIGO INTERACTIVO:

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Checo Assimil - Lección [Número]</title>
    <style>
        :root {
            --bg-color: #faf9f6; --container-bg: #ffffff; --text-color: #2b2b2b;
            --accent-color: #9e1b1b; --border-color: #e2e0d9; --pronunciation-color: #616161;
            --masculine-anim: #0d47a1; --masculine-inanim: #0288d1; --feminine: #e65100; --neutral: #2e7d32;
        }
        @media (prefers-color-scheme: dark) {
            :root {
                --bg-color: #121212; --container-bg: #1e1e1e; --text-color: #e0e0e0;
                --accent-color: #ff5252; --border-color: #333333; --pronunciation-color: #a0a0a0;
                --masculine-anim: #42a5f5; --masculine-inanim: #29b6f6; --feminine: #ff9800; --neutral: #66bb6a;
            }
        }
        body { font-family: 'Lora', Georgia, serif; line-height: 1.6; background-color: var(--bg-color); color: var(--text-color); padding: 20px; display: flex; justify-content: center; }
        .container { max-width: 800px; width: 100%; background-color: var(--container-bg); padding: 30px; border-radius: 12px; border: 1px solid var(--border-color); }
        header { text-align: center; margin-bottom: 25px; border-bottom: 2px solid var(--accent-color); padding-bottom: 15px; }
        h1 { margin: 0; color: var(--accent-color); font-size: 1.8rem; }
        .sub-title { font-style: italic; font-size: 1.2rem; opacity: 0.8; display: block; }
        .meta-info { font-family: sans-serif; font-size: 0.9rem; color: var(--pronunciation-color); background: rgba(128,128,128,0.05); padding: 10px; border-radius: 6px; margin-top: 10px; border-left: 3px solid var(--accent-color); }
        .controls { display: flex; gap: 10px; margin: 15px 0; flex-wrap: wrap; font-family: sans-serif; }
        .btn { background: transparent; border: 1px solid var(--accent-color); color: var(--accent-color); padding: 6px 14px; border-radius: 20px; cursor: pointer; font-size: 0.8rem; transition: all 0.2s; }
        .btn:hover { background: var(--accent-color); color: #fff; }
        .gender-legend { display: flex; gap: 15px; flex-wrap: wrap; margin: 15px 0; font-family: sans-serif; font-size: 0.85rem; background: rgba(128,128,128,0.05); padding: 10px; border-radius: 6px; }
        .legend-item { display: flex; align-items: center; gap: 6px; }
        .legend-color { width: 12px; height: 12px; border-radius: 50%; }
        .sentence-row { display: flex; padding: 12px 0; border-bottom: 1px dashed var(--border-color); }
        .sentence-num { font-family: sans-serif; font-weight: bold; color: var(--accent-color); width: 30px; }
        .sentence-content { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; width: 100%; }
        @media (max-width: 600px) { .sentence-content { grid-template-columns: 1fr; gap: 5px; } }
        .czech-text { font-weight: 600; margin: 0; font-size: 1.1rem; }
        .pronunciation-text { font-family: sans-serif; font-size: 0.85rem; color: var(--pronunciation-color); margin: 2px 0 0 0; font-style: italic; }
        .spanish-block { margin: 0; display: flex; align-items: center; font-size: 1rem; }
        .g-ma { color: var(--masculine-anim); font-weight: bold; }
        .g-mi { color: var(--masculine-inanim); font-weight: bold; }
        .g-f { color: var(--feminine); font-weight: bold; }
        .g-n { color: var(--neutral); font-weight: bold; }
        .notes-section, .exercises-section { margin-top: 35px; background: rgba(128,128,128,0.01); padding: 20px; border-radius: 8px; border: 1px solid var(--border-color); }
        .notes-section h3, .exercises-section h3 { margin-top: 0; color: var(--accent-color); border-bottom: 1px solid var(--border-color); padding-bottom: 8px; }
        .note-item { margin-bottom: 12px; font-size: 0.95rem; }
        .exercise-card { background: var(--container-bg); border: 1px solid var(--border-color); border-radius: 6px; padding: 15px; margin-bottom: 15px; }
        .exercise-list { padding-left: 20px; margin: 10px 0 0 0; }
        .exercise-item { margin-bottom: 15px; }
        .ch-input { font-family: inherit; font-size: 1rem; padding: 4px 8px; border: 1px solid var(--border-color); border-radius: 4px; background: var(--bg-color); color: var(--text-color); width: 80%; max-width: 350px; display: block; margin-top: 6px; }
        .ch-input-short { font-family: inherit; font-size: 1rem; padding: 2px 6px; border: 1px solid var(--border-color); border-radius: 4px; background: var(--bg-color); color: var(--text-color); width: 100px; text-align: center; }
        .ch-input:focus, .ch-input-short:focus { border-color: var(--accent-color); outline: none; }
        .ex-solution { display: block; margin-top: 5px; font-size: 0.85rem; color: var(--pronunciation-color); background: rgba(128,128,128,0.05); padding: 4px 8px; border-radius: 4px; border-left: 3px solid var(--accent-color); font-style: italic; }
        .hidden { display: none !important; }
        /* Botón de pronunciación (TTS) */
        .tts-btn { font-family: sans-serif; cursor: pointer; border: none; background: transparent; color: var(--accent-color); font-size: 0.95rem; padding: 0; margin-right: 6px; vertical-align: middle; line-height: 1; opacity: 0.7; transition: opacity 0.15s, transform 0.15s; }
        .tts-btn:hover { opacity: 1; transform: scale(1.15); }
        .tts-btn.speaking { opacity: 1; color: var(--neutral); }
        .tts-btn[disabled] { opacity: 0.3; cursor: not-allowed; }
    </style>
</head>
<body>
<div class="container">
    <header>
        <h1>Lección [Número]: [Título en Español]</h1>
        <span class="sub-title">[Título en Checo]</span>
        <div class="meta-info"><strong>Objetivo principal:</strong> [Describir metas léxicas y gramaticales]</div>
    </header>

    <div class="controls">
        <button class="btn" onclick="togglePronunciation()">Mostrar/Ocultar Pronunciación</button>
        <button class="btn" onclick="toggleTranslation()">Ocultar Español (Fase Activa)</button>
        <button class="btn" onclick="toggleSolutions()">Mostrar/Ocultar Soluciones</button>
    </div>

    <!-- Guía rápida visual para el estudiante (incluir SIEMPRE) -->
    <div class="gender-legend">
        <span style="font-weight: bold; margin-right: 5px;">Guía de Géneros AFS:</span>
        <div class="legend-item"><div class="legend-color" style="background-color: var(--masculine-anim);"></div><span class="g-ma">Masculino Animado</span></div>
        <div class="legend-item"><div class="legend-color" style="background-color: var(--masculine-inanim);"></div><span class="g-mi">Masculino Inanimado</span></div>
        <div class="legend-item"><div class="legend-color" style="background-color: var(--feminine);"></div><span class="g-f">Femenino</span></div>
        <div class="legend-item"><div class="legend-color" style="background-color: var(--neutral);"></div><span class="g-n">Neutro</span></div>
    </div>

    <main class="dialogue">
        <div class="sentence-row">
            <span class="sentence-num">1</span>
            <div class="sentence-content">
                <div class="czech-block">
                    <p class="czech-text">[Frase en Checo]</p>
                    <p class="pronunciation-text">[pronun-cia-cioon]</p>
                </div>
                <p class="spanish-block">[Frase en Español]</p>
            </div>
        </div>
    </main>

    <section class="notes-section">
        <h3>Notas de la Lección</h3>
        </section>

    <section class="exercises-section">
        <h3>Actividades de Fijación</h3>

        <div class="exercise-card">
            <h4>Ejercicio 1: Comprensión Pasiva</h4>
            <p>Lee en voz alta y traduce mentalmente estas variaciones:</p>
            <ol class="exercise-list">
                <li class="exercise-item">
                    <span>[Frase nueva inédita en checo]</span>
                    <span class="ex-solution solution-toggle">Traducción: [Español]</span>
                </li>
            </ol>
        </div>

        <div class="exercise-card">
            <h4>Ejercicio 2: Traducción Activa (Escribe en Checo)</h4>
            <p>Traduce la frase completa al checo escribiendo en el recuadro:</p>
            <ol class="exercise-list">
                <li class="exercise-item">
                    <span>[Frase en Español]</span>
                    <input type="text" class="ch-input" placeholder="Escribe tu respuesta aquí..." autocomplete="off">
                    <span class="ex-solution solution-toggle">Solución: <strong>[Respuesta exacta]</strong></span>
                </li>
            </ol>
        </div>

        <div class="exercise-card">
            <h4>Ejercicio 3: Gramática y Contexto (Completa los huecos)</h4>
            <p>Rellena el espacio en blanco directamente dentro de la oración:</p>
            <ol class="exercise-list">
                <li class="exercise-item">
                    <span>[Parte inicial de frase] </span><input type="text" class="ch-input-short" placeholder="..." autocomplete="off"><span> [Parte final si aplica]</span><br>
                    <small>Pista: <em>[Traducción de apoyo]</em></small>
                    <span class="ex-solution solution-toggle">Solución: <strong>[Palabra faltante]</strong></span>
                </li>
            </ol>
        </div>
    </section>
</div>

<script>
    function togglePronunciation() {
        document.querySelectorAll('.pronunciation-text').forEach(f => f.classList.toggle('hidden'));
    }
    function toggleTranslation() {
        const trans = document.querySelectorAll('.spanish-block');
        const btn = document.querySelectorAll('.btn')[1];
        trans.forEach(f => f.classList.toggle('hidden'));
        btn.textContent = trans[0].classList.contains('hidden') ? "Mostrar Español (Fase Pasiva)" : "Ocultar Español (Fase Activa)";
    }
    function toggleSolutions() {
        document.querySelectorAll('.solution-toggle').forEach(s => s.classList.toggle('hidden'));
    }
    document.addEventListener("DOMContentLoaded", function() { toggleSolutions(); });
</script>

<!-- Pronunciación (Text-to-Speech del navegador) -->
<script>
(function () {
    var synth = window.speechSynthesis;
    var supported = !!synth;
    var csVoice = null;
    function pickVoice() {
        if (!supported) return;
        var voices = synth.getVoices();
        csVoice = voices.find(function (v) { return /^cs(\b|[-_])/i.test(v.lang); })
               || voices.find(function (v) { return /czech|česk/i.test(v.name); }) || null;
    }
    if (supported) {
        pickVoice();
        if (typeof synth.onvoiceschanged !== 'undefined') synth.onvoiceschanged = pickVoice;
    }
    function speak(text, btn) {
        if (!supported) return;
        synth.cancel();
        var u = new SpeechSynthesisUtterance(text);
        u.lang = 'cs-CZ';
        if (csVoice) u.voice = csVoice;
        u.rate = 0.9;
        u.onstart = function () { btn.classList.add('speaking'); };
        u.onend = u.onerror = function () { btn.classList.remove('speaking'); };
        synth.speak(u);
    }
    document.addEventListener('DOMContentLoaded', function () {
        document.querySelectorAll('.czech-text').forEach(function (el) {
            var text = el.textContent.trim();
            if (!text) return;
            var btn = document.createElement('button');
            btn.className = 'tts-btn';
            btn.type = 'button';
            btn.setAttribute('aria-label', 'Reproducir pronunciación');
            btn.title = supported ? 'Escuchar pronunciación' : 'Tu navegador no soporta síntesis de voz';
            btn.textContent = '🔊';
            if (!supported) btn.disabled = true;
            btn.addEventListener('click', function () { speak(text, btn); });
            el.insertBefore(btn, el.firstChild);
        });
    });
})();
</script>
</body>
</html>

### MALLA CURRICULAR DE REFERENCIA GLOBAL:
- Bloque 1 (Supervivencia): L1: Saludos, ser/estar (být). L2: Procedencia, pronombres. L3: Cafetería, géneros sutiles. L4: Datos y números (1-5), fonética ch, j, š. L5: Familia, posesivos (můj, tvůj). L6: Gustos (mám rád vs líbit se). L7: Recapitulación (být, mít).
- Bloque 2 (Ciudad): L8: Direcciones (kde vs kam). L9: Supermercado, sutil acusativo (Caso 4). L10: Tiempo, horas, números (6-20). L11: Verbos en -at de rutina. L12: Precios (kolik stojí), números grandes. L13: Adjetivos en centro de Praga (-ý, -á, -e). L14: Recapitulación verbos (-ovat, -at, -it).
- Bloque 3 (Vida Social): L15: Tabernas (hospoda), restaurante, cuenta. L16: Futuro (budu + infinitivo, excepciones půjdu/pojedeu). L17: Ocio, fonética de la 'ř'. L18: Negación verbal (ne-), doble negación. L19: Adjetivos suaves (-í). L20: Clima y estaciones. L21: Recapitulación de bloque.
- Bloque 4 (Pasado e Inmersión): L22: Pasado regular (-l form + jsem). L23: Viajes, verbos pasados irregulares (šel, měl, jedl). L24: Aspecto verbal (imperfectivo vs perfectivo). L25: Profesiones y entorno laboral. L26: Introducción conceptual a los 7 casos (pády). L27: Expresiones idiomáticas de cortesía. L28: Gran diálogo integrador final.

---

Por favor, genera bajo este estándar de código interactivo la LECCIÓN [Número]
