---
theme: default
layout: none
title: Fundamentos de Linux - Clase 6
colorSchema: dark
transition: fade
drawings:
  persist: false
fonts:
  sans: Inter
  mono: JetBrains Mono
---

<div class="deck-frame">
  <div class="cover-bar"><div class="cover-course"><img src="/img/RocketGirlsLogo.png" alt="Rocket Girls" />Clase 6 - Fundamentos de Linux</div><div class="academy">Rocket Tech Academy</div></div>
  <div class="cover-content">
    <div class="cover-kicker">AUTOMATIZACIÓN BÁSICA</div>
    <h1>Scripts sencillos<br />con <span>Bash</span></h1>
    <p class="cover-subtitle">Variables, argumentos y decisiones para automatizar tareas desde la terminal.</p>
    <div class="cover-agenda">
      <div>Qué es un script y cómo ejecutarlo</div><div>Variables, argumentos y sintaxis</div>
      <div>Condiciones y reporte del proyecto</div><div>Bucles, recursión y enlaces <code>ln</code></div>
    </div>
  </div>
  <div class="corner-cut"></div><div class="footer-line"></div>
</div>

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">AUTOMATIZACIÓN</div><h2 class="slide-title">¿Qué es un <span>script</span>?</h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="card-stack "><div class="info-card "><div class="info-name">Un archivo con comandos</div><div class="info-desc">Guarda instrucciones que normalmente escribiríamos en la terminal.</div></div><div class="info-card "><div class="info-name">Se ejecuta en orden</div><div class="info-desc">Bash lee los comandos y los va ejecutando.</div></div><div class="info-card "><div class="info-name">Sirve para repetir tareas</div><div class="info-desc">Crear archivos, revisar registros y generar reportes.</div></div></div></div><div class="col-aside"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>hola.sh</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code normal">#!/bin/bash
printf <span class="code-str">&#x27;Hola desde un script\n&#x27;</span></pre></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: El shebang indica el interprete previsto. Un script Bash se puede ejecutar con bash hola.sh, aun sin permiso de ejecucion. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">PERMISOS</div><h2 class="slide-title">Dos formas de ejecutar un <span>script</span></h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - bash</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code normal">nano hola.sh
bash hola.sh
chmod u+x hola.sh
./hola.sh</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>bash hola.sh</code></div><div class="info-desc">Pide a Bash que lea el archivo. No necesita <code>+x</code>.</div></div><div class="info-card "><div class="info-name"><code>./hola.sh</code></div><div class="info-desc">Ejecuta el archivo desde el directorio actual. Necesita permiso de ejecución.</div></div><div class="info-card "><div class="info-name"><code>#!/bin/bash</code></div><div class="info-desc">Señala qué intérprete debe usar el sistema.</div></div></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: No hay que escribir punto y coma al final de cada linea. El permiso de ejecucion importa para ./archivo.sh. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">SALIDA</div><h2 class="slide-title">Usar <span>echo</span> y <span>printf</span></h2>
      <div class="slide-main"><div class="two-col half"><div class="col-main"><div class="info-card "><div class="info-name"><code>echo</code></div><div class="info-desc">Imprime texto de forma sencilla.</div></div><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code large">echo <span class="code-str">&quot;Hola Linux&quot;</span>
echo <span class="code-str">&quot;$USER&quot;</span></pre></div></div><div class="col-aside"><div class="info-card "><div class="info-name"><code>printf</code></div><div class="info-desc">Permite indicar el formato y el salto de línea.</div></div><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code large">printf <span class="code-str">&#x27;Hola %s\n&#x27;</span> <span class="code-str">&quot;Ana&quot;</span>
printf <span class="code-str">&#x27;Total: %s\n&#x27;</span> 5</pre></div></div></div><div class="slide-note ">En <code>printf</code>, <code>%s</code> recibe un valor y <code>\n</code> agrega un salto de línea.</div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: Se usa printf en el proyecto para escribir reportes con un formato controlado. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">VARIABLES</div><h2 class="slide-title">Guardar valores para <span>reutilizarlos</span></h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>variables.sh</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">#!/bin/bash
nombre=<span class="code-str">&quot;Ana&quot;</span>
curso=<span class="code-str">&quot;Fundamentos de Linux&quot;</span>
fecha=$(date +%F)
printf <span class="code-str">&#x27;%s estudia %s\n&#x27;</span> <span class="code-str">&quot;$nombre&quot;</span> <span class="code-str">&quot;$curso&quot;</span>
printf <span class="code-str">&#x27;Fecha: %s\n&#x27;</span> <span class="code-str">&quot;$fecha&quot;</span></pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name">Asignación</div><div class="info-desc"><code>nombre="Ana"</code> - sin espacios alrededor de <code>=</code>.</div></div><div class="info-card "><div class="info-name">Utilizar el valor</div><div class="info-desc"><code>"$nombre"</code> - las comillas ayudan a conservar espacios.</div></div><div class="info-card "><div class="info-name">Guardar la salida</div><div class="info-desc"><code>fecha=$(date +%F)</code> - guarda el resultado de un comando.</div></div></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: Para asignar variables no se dejan espacios en =. Las comillas dobles son una practica recomendable al expandir rutas o texto. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">ARGUMENTOS</div><h2 class="slide-title">Recibir datos <span>desde la terminal</span></h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>saludar.sh</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code large">#!/bin/bash
nombre=<span class="code-str">&quot;$1&quot;</span>
tema=<span class="code-str">&quot;$2&quot;</span>
printf <span class="code-str">&#x27;Hola %s\n&#x27;</span> <span class="code-str">&quot;$nombre&quot;</span>
printf <span class="code-str">&#x27;Tema: %s\n&#x27;</span> <span class="code-str">&quot;$tema&quot;</span></pre></div></div><div class="col-aside"><div><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code large">bash saludar.sh Ana Linux</pre></div><div class="card-stack "><div class="info-card "><div class="info-name"><code>$1</code> y <code>$2</code></div><div class="info-desc">Primer y segundo argumento.</div></div><div class="info-card "><div class="info-name"><code>$#</code></div><div class="info-desc">Cantidad de argumentos recibidos.</div></div><div class="info-card "><div class="info-name"><code>"$@"</code></div><div class="info-desc">Todos los argumentos, conservando su separación.</div></div></div></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: El script no adivina los datos: recibe $1, $2 desde quien lo ejecuta. Dentro de funciones $1 hace referencia al argumento propio de esa llamada. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">SINTAXIS</div><h2 class="slide-title">No todos los <span>paréntesis</span> sirven para lo mismo</h2>
      <div class="slide-main"><div class="syntax-grid">
      <div class="syntax-card"><div class="syntax-token">[ ... ]</div><div class="syntax-desc">Prueba clásica</div><code>[ "$n" -gt 0 ]</code></div>
      <div class="syntax-card"><div class="syntax-token">[[ ... ]]</div><div class="syntax-desc">Condición de Bash</div><code>[[ -f "$archivo" ]]</code></div>
      <div class="syntax-card"><div class="syntax-token">(( ... ))</div><div class="syntax-desc">Compara números</div><code>(( n &gt; 0 ))</code></div>
      <div class="syntax-card"><div class="syntax-token">$(( ... ))</div><div class="syntax-desc">Calcula un resultado</div><code>total=$(( 2 + 3 ))</code></div>
    </div><div class="slide-note "><strong>Importante:</strong> <code>[ ]</code> y <code>[[ ]]</code> necesitan espacios internos. No son intercambiables con <code>(( ))</code>.</div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: Dentro de [ ] comparacion numerica -gt y -eq; dentro de [[ ]] las condiciones de Bash permiten -f y comparaciones de texto. (( )) evalua aritmetica; $(( )) produce un valor. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">SINTAXIS</div><h2 class="slide-title">Comillas y punto y <span>coma</span></h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - bash</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">nombre=<span class="code-str">&quot;Ana&quot;</span>
echo <span class="code-str">&quot;$nombre&quot;</span>   # Muestra Ana
echo <span class="code-str">&#x27;$nombre&#x27;</span>   # Muestra <span class="code-var">$nombre</span>
<span class="code-key">if</span> [[ <span class="code-str">&quot;$nombre&quot;</span> == <span class="code-str">&quot;Ana&quot;</span> ]]; <span class="code-key">then</span>
  echo <span class="code-str">&quot;Hola, Ana&quot;</span>
<span class="code-key">fi</span></pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name">Comillas dobles <code>" "</code></div><div class="info-desc">Permiten expandir variables como <code>$nombre</code>.</div></div><div class="info-card "><div class="info-name">Comillas simples <code>' '</code></div><div class="info-desc">Mantienen el texto literal, sin expandir variables.</div></div><div class="info-card "><div class="info-name"><code>;</code> no es obligatorio al final</div><div class="info-desc">Se usa para separar comandos en una misma línea, por ejemplo antes de <code>then</code>.</div></div></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: Para if [[ condicion ]]; then, el ; separa la condicion de then en esa misma linea. Si then va en linea nueva, no hace falta ;. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">CONDICIONALES</div><h2 class="slide-title">Tomar decisiones con <span>if</span></h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>revisar_archivo.sh</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">#!/bin/bash
archivo=<span class="code-str">&quot;$1&quot;</span>
<span class="code-key">if</span> [[ -f <span class="code-str">&quot;$archivo&quot;</span> ]]; <span class="code-key">then</span>
  printf <span class="code-str">&#x27;Archivo encontrado\n&#x27;</span>
<span class="code-key">else</span>
  printf <span class="code-str">&#x27;No existe\n&#x27;</span>
<span class="code-key">fi</span></pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>-f</code></div><div class="info-desc">Comprueba si existe un archivo normal.</div></div><div class="info-card "><div class="info-name"><code>-d</code></div><div class="info-desc">Comprueba si existe un directorio.</div></div><div class="info-card "><div class="info-name"><code>-e</code></div><div class="info-desc">Comprueba si existe una ruta.</div></div><div class="info-card "><div class="info-name">Para números</div><div class="info-desc"><code>(( n &gt; 0 ))</code> o <code>[ "$n" -gt 0 ]</code>.</div></div></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: El if del PDF antiguo tenia comillas alrededor de [[ condicion ]], lo que lo volvia incorrecto. El ejemplo ahora es ejecutable y prueba el argumento. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">APLICACIÓN</div><h2 class="slide-title">Ejemplo para <span>el proyecto</span></h2>
      <div class="slide-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>reporte.sh - ejemplo breve</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code project">#!/bin/bash
archivo=<span class="code-str">&quot;$1&quot;</span>
fecha=$(date +%F)
printf <span class="code-str">&#x27;Fecha: %s\n&#x27;</span> <span class="code-str">&quot;$fecha&quot;</span> &gt; reporte_final.txt
printf <span class="code-str">&#x27;Usuario: %s\n&#x27;</span> <span class="code-str">&quot;$(whoami)&quot;</span> &gt;&gt; reporte_final.txt
ls -ld publico privado equipo &gt;&gt; reporte_final.txt
grep <span class="code-str">&#x27;Soporte&#x27;</span> <span class="code-str">&quot;$archivo&quot;</span> &gt;&gt; reporte_final.txt
grep <span class="code-str">&#x27;Activo&#x27;</span> <span class="code-str">&quot;$archivo&quot;</span> | wc -l &gt;&gt; reporte_final.txt</pre></div><div class="project-foot"><span><strong>Ejecutar:</strong> <code>bash reporte.sh publico/registros.txt</code></span><span>Variables + argumentos + redirecciones + pipe</span></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: Ejemplo orientativo, no solucion exacta del proyecto. Debe ejecutarse desde la carpeta que contiene publico privado equipo. A diferencia de un reporte final completo, aqui solo se muestran las herramientas. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">REVISIÓN</div><h2 class="slide-title">Comprobar el script <span>antes de ejecutarlo</span></h2>
      <div class="slide-main"><div class="card-stack review-stack"><div class="info-card "><div class="info-name"><code>bash -n reporte.sh</code></div><div class="info-desc">Revisa la sintaxis sin ejecutar el script.</div></div><div class="info-card "><div class="info-name"><code>bash -x reporte.sh datos.txt</code></div><div class="info-desc">Muestra los comandos conforme se ejecutan. Ayuda a encontrar errores.</div></div><div class="info-card "><div class="info-name"><code>shellcheck reporte.sh</code></div><div class="info-desc">Revisa problemas comunes y buenas prácticas. Se instala por separado.</div></div></div><div class="slide-note ">En el proyecto conviene verificar la ruta del archivo de entrada y revisar si <code>reporte_final.txt</code> contiene los resultados esperados.</div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: bash -n revisa sintaxis, bash -x SI ejecuta el script. shellcheck puede necesitar instalacion. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">DEMOSTRACIÓN</div><h2 class="slide-title">Tres formas de calcular un <span>factorial</span></h2>
      <div class="slide-main"><div class="factorial-hero"><div class="factorial-n">4!</div><div class="factorial-eq">4 &times; 3 &times; 2 &times; 1 = <strong>24</strong></div></div><div class="card-stack factorial-cards"><div class="info-card "><div class="info-name"><code>for</code></div><div class="info-desc">Repite un bloque un número conocido de veces.</div></div><div class="info-card "><div class="info-name"><code>while</code></div><div class="info-desc">Repite mientras una condición sea verdadera.</div></div><div class="info-card "><div class="info-name">Recursión</div><div class="info-desc">Una función se llama a sí misma hasta llegar a un caso base.</div></div></div><div class="slide-note ">Los tres ejemplos dan el mismo resultado. <strong>Son demostrativos</strong>; no se piden para el proyecto.</div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: 4 factorial es 4 por 3 por 2 por 1 = 24. El caso cero factorial es 1. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">CICLOS - FOR</div><h2 class="slide-title">Factorial con <span>for</span></h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>factorial_for.sh</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">#!/bin/bash
n=4
resultado=1
<span class="code-key">for</span> (( i=1; i&lt;=n; i++ )); <span class="code-key">do</span>
  resultado=$(( resultado * i ))
<span class="code-key">done</span>
printf <span class="code-str">&#x27;%s\n&#x27;</span> <span class="code-str">&quot;$resultado&quot;</span></pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>for</code></div><div class="info-desc">El contador <code>i</code> toma los valores 1, 2, 3 y 4.</div></div><div class="info-card "><div class="info-name"><code>resultado</code></div><div class="info-desc">Empieza en 1 y se multiplica por cada valor.</div></div><div class="info-card "><div class="info-name"><code>done</code></div><div class="info-desc">Indica el final del bloque del ciclo.</div></div></div><div class="result-chip" v-click>Resultado: <strong>24</strong></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: El contador i avanza automaticamente dentro de for (( inicial; condicion; incremento )). -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">CICLOS - WHILE</div><h2 class="slide-title">Factorial con <span>while</span></h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>factorial_while.sh</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">#!/bin/bash
n=4
resultado=1
i=1
<span class="code-key">while</span> (( i &lt;= n )); <span class="code-key">do</span>
  resultado=$(( resultado * i ))
  i=$(( i + 1 ))
<span class="code-key">done</span>
printf <span class="code-str">&#x27;%s\n&#x27;</span> <span class="code-str">&quot;$resultado&quot;</span></pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>while</code></div><div class="info-desc">Repite el bloque mientras <code>i &lt;= n</code>.</div></div><div class="info-card "><div class="info-name"><code>i = i + 1</code></div><div class="info-desc">Hay que actualizar la variable para avanzar.</div></div><div class="info-card "><div class="info-name"><code>done</code></div><div class="info-desc">Termina el bloque de repetición.</div></div></div><div class="result-chip" v-click>Resultado: <strong>24</strong></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: Si i no cambia, while podria repetirse indefinidamente. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">FUNCIONES - RECURSIÓN</div><h2 class="slide-title">Factorial con <span>recursión</span></h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>factorial_recursivo.sh</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code compact">#!/bin/bash
factorial() {
  <span class="code-key">local</span> n=<span class="code-str">&quot;$1&quot;</span>
  <span class="code-key">if</span> (( n &lt;= 1 )); <span class="code-key">then</span>
    printf <span class="code-str">&#x27;1\n&#x27;</span>
    <span class="code-key">return</span>
  <span class="code-key">fi</span>
  <span class="code-key">local</span> anterior
  anterior=$(factorial <span class="code-str">&quot;$((n - 1))&quot;</span>)
  printf <span class="code-str">&#x27;%s\n&#x27;</span> <span class="code-str">&quot;$((n * anterior))&quot;</span>
}
factorial 4</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>factorial()</code></div><div class="info-desc">Define una función.</div></div><div class="info-card "><div class="info-name"><code>$1</code></div><div class="info-desc">Argumento recibido por la función.</div></div><div class="info-card "><div class="info-name">Caso base</div><div class="info-desc">Cuando <code>n &lt;= 1</code>, devuelve 1 y termina.</div></div><div class="info-card "><div class="info-name">Llamada recursiva</div><div class="info-desc">Se llama de nuevo con <code>n - 1</code>.</div></div></div><div class="result-chip" v-click>Resultado: <strong>24</strong></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: No es requisito del proyecto. La funcion emite el valor con printf; return en Bash maneja estado de salida y no el factorial numerico. No hay optimizacion de cola automatica. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">ENLACES SIMBÓLICOS</div><h2 class="slide-title">Enlace con <span>ln -s</span> entre carpetas</h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - dentro de practica/</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">mkdir -p A B
printf <span class="code-str">&#x27;Hola\n&#x27;</span> &gt; A/hola.txt
ln -s ../A/hola.txt B/acceso.txt
cat B/acceso.txt</pre></div></div><div class="col-aside"><div class="file-tree"><div class="tree-root">practica/</div><div class="tree-dir">A/</div><div class="tree-file">hola.txt <span>archivo real</span></div><div class="tree-dir">B/</div><div class="tree-file">acceso.txt <strong>&rarr; ../A/hola.txt</strong></div></div><div class="card-stack compact-cards"><div class="info-card "><div class="info-name">La ruta parte de <code>B/</code></div><div class="info-desc"><code>../A/hola.txt</code> se interpreta desde donde queda el enlace.</div></div><div class="info-card "><div class="info-name">Si eliminas el original</div><div class="info-desc"><code>acceso.txt</code> queda como enlace roto.</div></div></div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: Con ln -s, el primer argumento puede ser una ruta relativa o absoluta. La relativa se interpreta desde la carpeta que contiene el enlace. Si editas a traves del enlace, editas el mismo contenido. -->

---
layout: none
---

<div class="content-slide ">
      <div class="mini-corner"></div><div class="mini-footer"></div>
      <div class="kicker">ENLACES DUROS</div><h2 class="slide-title">Enlace con <span>ln</span> sin <code>-s</code></h2>
      <div class="slide-main"><div class="two-col wide "><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - dentro de practica/</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">ln A/hola.txt B/duro.txt
echo <span class="code-str">&quot;Otra linea&quot;</span> &gt;&gt; B/duro.txt
cat A/hola.txt
rm A/hola.txt
cat B/duro.txt</pre></div></div><div class="col-aside"><div class="file-tree hard"><div class="tree-root">practica/</div><div class="tree-dir">A/</div><div class="tree-file">hola.txt <span>(se borra)</span></div><div class="tree-dir">B/</div><div class="tree-file">duro.txt <strong>(sigue funcionando)</strong></div></div><div class="card-stack compact-cards"><div class="info-card "><div class="info-name">Mismo archivo, dos nombres</div><div class="info-desc"><code>A/hola.txt</code> y <code>B/duro.txt</code> comparten el mismo inode.</div></div><div class="info-card "><div class="info-name">Diferencia clave</div><div class="info-desc">En <code>ln</code>, ambas rutas se resuelven desde la ubicación actual de la terminal.</div></div></div><div class="slide-note thin-note">No puede cruzar sistemas de archivos y normalmente no se usa con directorios. <code>ls -li</code> muestra los inodes.</div></div></div></div>
    </div>
<!-- NOTAS PARA EL DOCENTE: Enlace duro comparte el mismo inode y al borrar el nombre original queda el archivo si existe otro nombre. Los dos argumentos son rutas normales evaluadas desde el pwd; tambien sirven rutas absolutas. -->

---
layout: none
---

<div class="closing-slide"><div class="closing-title">¿<span>Preguntas</span>?</div><div class="closing-sub">Rocket Tech Academy - Fundamentos de Linux - Clase 6</div></div>
