# Botón de pronunciación (Text-to-Speech)

Para que cada lección incluya el botón de reproducir pronunciación, añade este
bloque **justo antes de `</body>`** en la plantilla del prompt de generación.

No requiere editar cada frase: el script detecta automáticamente cada `.czech-text`,
le antepone un botón 🔊 y lo reproduce con la voz checa (`cs-CZ`) del navegador.

```html
<!-- Pronunciación (Text-to-Speech del navegador) -->
<style>
    .tts-btn { font-family: sans-serif; cursor: pointer; border: none; background: transparent; color: var(--accent-color); font-size: 0.95rem; padding: 0; margin-right: 6px; vertical-align: middle; line-height: 1; opacity: 0.7; transition: opacity 0.15s, transform 0.15s; }
    .tts-btn:hover { opacity: 1; transform: scale(1.15); }
    .tts-btn.speaking { opacity: 1; color: var(--neutral); }
    .tts-btn[disabled] { opacity: 0.3; cursor: not-allowed; }
</style>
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
```

> **Nota:** la calidad y disponibilidad de la voz checa depende del sistema operativo
> del usuario. macOS, Windows y Android suelen incluir `cs-CZ`; si no está instalada,
> el navegador usa una voz por defecto con el idioma marcado como checo.
