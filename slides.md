---
layout: none
theme: default
title: Fundamentos de Linux - Clase 5
drawings:
  persist: false
transition: fade
fonts:
  sans: Inter
  mono: JetBrains Mono
---

<div class="deck-frame">
  <div class="red-title-bar"><img class="title-bar-icon" src="/img/RocketGirlsLogo.png" alt="Rocket Girls" />Clase 5 - Fundamentos de Linux</div>
  <div class="course-tag">Rocket Tech Academy</div>
  <div class="hero-row">
    <div class="hero-main">
      <h1 class="hero-title">Sistema y <span>procesamiento</span> de entradas y salidas</h1>
      <p class="subtitle">Explorar la estructura de Linux y combinar comandos desde la terminal.</p>
      <div class="agenda">
        <div class="agenda-item">Sistema de archivos y directorios principales</div>
        <div class="agenda-item">Redirecciones con <code class="cmd-pill">&gt;</code>, <code class="cmd-pill">&gt;&gt;</code> y <code class="cmd-pill">&lt;</code></div>
        <div class="agenda-item">Pipes y composición de comandos</div>
        <div class="agenda-item">Búsquedas con <code class="cmd-pill">grep</code></div>
        <div class="agenda-item">Introducción a expresiones regulares</div>
      </div>
    </div>
  </div>
  <div class="corner-cut"></div>
  <div class="footer-line"></div>
</div>

---
layout: none
---

<div class="content-slide">
  <div class="mini-corner"></div>
  <div class="mini-footer"></div>
  <div class="kicker">Sistema de archivos</div>
  <h2 class="slide-title">¿Dónde viven los archivos en Linux?</h2>
  <div class="term-window">
    <div class="term-header">
      <div class="term-title">bash - Konsole</div>
      <div class="term-controls"><div class="term-btn">−</div><div class="term-btn">▢</div><div class="term-btn close">×</div></div>
    </div>
    <div class="term-body">
      <div class="term-line"><span class="term-prompt">❯</span> <span class="term-cmd">ls</span> <span class="term-flag">/</span></div>
      <div class="term-line term-out">bin  boot  dev  etc  home  opt  root  tmp  usr  var</div>
    </div>
  </div>
  <p class="mini-note"><strong>Nota</strong> Todo parte del directorio raíz <code class="code-pill">/</code>. La lista mostrada es un ejemplo abreviado.</p>
</div>

---
layout: none
---

<div class="content-slide">
  <div class="mini-corner"></div>
  <div class="mini-footer"></div>
  <div class="kicker">Directorios</div>
  <h2 class="slide-title">Directorios importantes</h2>
  <div class="topic-list">
    <div class="topic-item"><code class="code-pill">/home</code><span class="note">Carpetas personales de los usuarios habituales.</span></div>
    <div class="topic-item"><code class="code-pill">/etc</code><span class="note">Configuración del sistema y de muchos servicios.</span></div>
    <div class="topic-item"><code class="code-pill">/var</code><span class="note">Registros y datos que cambian con frecuencia.</span></div>
    <div class="topic-item"><code class="code-pill">/usr/bin</code><span class="note">Gran parte de los comandos y programas del sistema.</span></div>
    <div class="topic-item"><code class="code-pill">/tmp</code><span class="note">Archivos temporales. Su contenido puede eliminarse automáticamente.</span></div>
  </div>
</div>

---
layout: none
---

<div class="content-slide">
  <div class="mini-corner"></div>
  <div class="mini-footer"></div>
  <div class="kicker">Entradas y salidas</div>
  <h2 class="slide-title">Tres canales estándar</h2>
  <div class="topic-list">
    <div class="topic-item"><code class="cmd-pill">stdin</code><span class="note">Entrada estándar. Normalmente llega desde el teclado o desde otro comando.</span></div>
    <div class="topic-item"><code class="cmd-pill">stdout</code><span class="note">Salida estándar. Normalmente aparece en la terminal.</span></div>
    <div class="topic-item"><code class="cmd-pill">stderr</code><span class="note">Salida de errores. Normalmente también aparece en la terminal.</span></div>
  </div>
</div>

---
layout: none
---

<div class="content-slide">
  <div class="mini-corner"></div>
  <div class="mini-footer"></div>
  <div class="kicker">Redirecciones</div>
  <h2 class="slide-title">Redireccionar entradas y salidas</h2>
  <div class="term-window">
    <div class="term-header">
      <div class="term-title">bash - Konsole</div>
      <div class="term-controls"><div class="term-btn">−</div><div class="term-btn">▢</div><div class="term-btn close">×</div></div>
    </div>
    <div class="term-body">
      <div class="term-line"><span class="term-prompt">❯</span> <span class="term-cmd">ls</span> <span class="term-flag">-l &gt; archivos.txt</span></div>
      <div class="term-explain">Crea el archivo o reemplaza su contenido.</div>
      <div class="term-line" style="margin-top:9px"><span class="term-prompt">❯</span> <span class="term-cmd">echo</span> <span class="term-flag">"nuevo" &gt;&gt; archivos.txt</span></div>
      <div class="term-explain">Agrega contenido al final del archivo.</div>
      <div class="term-line" style="margin-top:9px"><span class="term-prompt">❯</span> <span class="term-cmd">wc</span> <span class="term-flag">-l &lt; archivos.txt</span></div>
      <div class="term-explain">Cuenta las líneas leyendo la entrada desde el archivo.</div>
    </div>
  </div>
</div>

---
layout: none
---

<div class="content-slide">
  <div class="mini-corner"></div>
  <div class="mini-footer"></div>
  <div class="kicker">Pipes</div>
  <h2 class="slide-title">Conectar comandos con <span>|</span></h2>
  <div class="term-window">
    <div class="term-header">
      <div class="term-title">bash - Konsole</div>
      <div class="term-controls"><div class="term-btn">−</div><div class="term-btn">▢</div><div class="term-btn close">×</div></div>
    </div>
    <div class="term-body">
      <div class="term-line"><span class="term-prompt">❯</span> <span class="term-cmd">ls</span> <span class="term-flag">-l | grep reporte</span></div>
      <div class="term-explain">Filtra las líneas del listado que contienen "reporte".</div>
      <div class="term-line" style="margin-top:11px"><span class="term-prompt">❯</span> <span class="term-cmd">cat</span> <span class="term-flag">usuarios.txt | sort | uniq</span></div>
      <div class="term-explain">Ordena las líneas y elimina repeticiones consecutivas.</div>
    </div>
  </div>
  <p class="mini-note"><strong>Nota</strong> El pipe <code class="code-pill">|</code> conecta la salida estándar de un comando con la entrada del siguiente.</p>
</div>

---
layout: none
---

<div class="content-slide">
  <div class="mini-corner"></div>
  <div class="mini-footer"></div>
  <div class="kicker">Búsqueda</div>
  <h2 class="slide-title">Buscar texto con <code class="cmd-pill">grep</code></h2>
  <div class="term-window">
    <div class="term-header">
      <div class="term-title">bash - Konsole</div>
      <div class="term-controls"><div class="term-btn">−</div><div class="term-btn">▢</div><div class="term-btn close">×</div></div>
    </div>
    <div class="term-body">
      <div class="term-line"><span class="term-prompt">❯</span> <span class="term-cmd">grep</span> <span class="term-flag">"error" reporte.txt</span></div>
      <div class="term-explain">Muestra las líneas que contienen "error".</div>
      <div class="term-line" style="margin-top:9px"><span class="term-prompt">❯</span> <span class="term-cmd">grep</span> <span class="term-flag">-i "error" reporte.txt</span></div>
      <div class="term-explain">Ignora mayúsculas y minúsculas.</div>
      <div class="term-line" style="margin-top:9px"><span class="term-prompt">❯</span> <span class="term-cmd">grep</span> <span class="term-flag">-n "error" reporte.txt</span></div>
      <div class="term-explain">Indica el número de línea de cada coincidencia.</div>
    </div>
  </div>
</div>

---
layout: none
---

<div class="content-slide">
  <div class="mini-corner"></div>
  <div class="mini-footer"></div>
  <div class="kicker">Expresiones regulares</div>
  <h2 class="slide-title">Patrones básicos con <code class="cmd-pill">grep</code></h2>
  <div class="topic-list">
    <div class="topic-item"><code class="code-pill">grep '^reporte' *.txt</code><span class="note">Busca líneas que empiezan con "reporte".</span></div>
    <div class="topic-item"><code class="code-pill">grep '12$' *.txt</code><span class="note">Busca líneas que terminan en "12".</span></div>
    <div class="topic-item"><code class="code-pill">grep 'reporte[0-9]' *.txt</code><span class="note">Busca "reporte" seguido de un dígito.</span></div>
    <div class="topic-item"><code class="code-pill">grep -E 'error|warning' log.txt</code><span class="note">Busca "error" o "warning" con expresiones extendidas.</span></div>
  </div>
</div>

---
layout: none
---

<div class="content-slide">
  <div class="mini-corner"></div>
  <div class="mini-footer"></div>
  <div class="kicker">Composición</div>
  <h2 class="slide-title">Ejemplos útiles de composición</h2>
  <div class="term-window">
    <div class="term-header">
      <div class="term-title">bash - Konsole</div>
      <div class="term-controls"><div class="term-btn">−</div><div class="term-btn">▢</div><div class="term-btn close">×</div></div>
    </div>
    <div class="term-body">
      <div class="term-line"><span class="term-prompt">❯</span> <span class="term-cmd">ls</span> <span class="term-flag">*.txt | wc -l</span></div>
      <div class="term-explain">Cuenta las líneas del listado de archivos .txt.</div>
      <div class="term-line" style="margin-top:11px"><span class="term-prompt">❯</span> <span class="term-cmd">grep</span> <span class="term-flag">-r "error" /var/log | less</span></div>
      <div class="term-explain">Busca texto dentro de los logs y permite leerlo por páginas.</div>
    </div>
  </div>
</div>

---
layout: none
---

<div class="closing-slide">
  <div class="closing-title">¿<span>Preguntas</span>?</div>
  <div class="closing-sub">Rocket Tech Academy - Fundamentos de Linux - Clase 5</div>
</div>
