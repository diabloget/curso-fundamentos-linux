---
theme: default
layout: none
title: Fundamentos de Linux - Clase 7
colorSchema: dark
transition: fade
drawings:
  persist: false
fonts:
  sans: Inter
  mono: JetBrains Mono
---

<div class="deck-frame">
<div class="cover-bar"><div class="cover-course"><img src="/img/RocketGirlsLogo.png" alt="Rocket Girls" />Clase 7 - Fundamentos de Linux</div><div class="academy">Rocket Tech Academy</div></div>
<div class="cover-content"><div class="cover-kicker">REDES Y ADMINISTRACIÓN REMOTA</div>
<h1>Conexiones y <span>redes</span><br />desde Linux</h1>
<p class="cover-subtitle">Acceso remoto, transferencia de archivos, diagnóstico de red y control de puertos.</p>
<div class="cover-agenda"><div>TCP/IP, HTTP y HTTPS</div><div>Comandos para diagnosticar la red</div><div>Acceso remoto con SSH y SCP</div><div>Puertos, servicios y firewall</div></div>
</div><div class="corner-cut"></div><div class="footer-line"></div></div>
<!-- NOTAS PARA EL DOCENTE: Presentar la clase como cierre práctico. Los comandos se ejecutan mientras avanzamos; no hay una tarea nueva. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">CONTEXTO</div><h2 class="slide-title">Unix, BSD y las <span>redes modernas</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="card-stack "><div class="info-card "><div class="info-name">Unix</div><div class="info-desc">Estableció muchas ideas de los sistemas actuales: procesos, usuarios, herramientas y comunicación.</div></div><div class="info-card "><div class="info-name">BSD</div><div class="info-desc">Difundió TCP/IP y popularizó la interfaz de programación <em>sockets</em>.</div></div><div class="info-card "><div class="info-name">Linux y otros sistemas</div><div class="info-desc">Código propio basado en estándares impulsados por Linux y BSD.</div></div></div></div><div class="col-aside"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>conceptos</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code medium">TCP/IP   - Protocolos de comunicación
sockets  - Interfaz para usar la red
SSH      - Acceso remoto seguro</pre></div><div class="slide-note thin-note">Los estándares de Internet son abiertos y no pertenecen exclusivamente a un sistema operativo.</div></div></div></div></div>
<!-- NOTAS PARA EL DOCENTE: BSD tuvo un papel histórico importante, pero no afirmar que todo Internet deriva de Linux/BSD. TCP/IP surge de investigación colectiva, RFC e IETF. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">FUNDAMENTOS</div><h2 class="slide-title">IP, dominio y <span>puerto</span></h2><div class="slide-main"><div class="flow-chain"><div class="flow-node"><div class="flow-title">Dominio</div><div class="flow-sub">example.com<br/>Nombre fácil de recordar</div></div><div class="flow-arrow">→</div><div class="flow-node"><div class="flow-title">Dirección IP</div><div class="flow-sub">Identifica la máquina<br/>en la red</div></div><div class="flow-arrow">→</div><div class="flow-node"><div class="flow-title">Puerto</div><div class="flow-sub">Identifica un servicio<br/>en esa máquina</div></div></div><div class="tag-row"><span class="mini-tag"><strong>DNS</strong> traduce el nombre a una IP.</span><span class="mini-tag"><strong>22</strong> SSH</span><span class="mini-tag"><strong>80</strong> HTTP</span><span class="mini-tag"><strong>443</strong> HTTPS</span></div><div class="slide-note ">Una IP identifica un destino de red. El puerto ayuda a encontrar el servicio correcto. Puerto y protocolo van juntos.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: Preguntar: una misma computadora puede ejecutar varios servicios, ¿cómo sabe a cuál entrar? Usar la analogía edificio=IP, puerta=puerto. DNS devuelve registros según configuración, puede haber varias IP. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">PROTOCOLOS</div><h2 class="slide-title">TCP y UDP, <span>¿en qué se diferencian?</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="card-stack "><div class="info-card "><div class="info-name">TCP - Comunicación fiable</div><div class="info-desc">Establece una conexión y entrega los datos en orden. Lo usan SSH y HTTP/1.1 o HTTP/2 habitualmente.</div></div><div class="info-card "><div class="info-name">UDP - Datagramas</div><div class="info-desc">Envía mensajes sin establecer esa conexión ni garantizar entrega. Se usa, por ejemplo, en consultas DNS y QUIC.</div></div></div></div><div class="col-aside"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>puerto y transporte</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">22/tcp   SSH
53/udp   Consulta DNS típica
443/tcp  HTTPS con HTTP/1.1 o HTTP/2
443/udp  HTTPS con HTTP/3</pre></div><div class="slide-note thin-note">TCP/UDP transportan datos. HTTP/SSH son protocolos de aplicación que usan ese transporte.</div></div></div></div></div>
<!-- NOTAS PARA EL DOCENTE: Diferencia de capas. TCP garantiza entrega en orden a la aplicación, UDP no, pero QUIC implementa fiabilidad sobre UDP. DNS puede usar TCP, no decir que es siempre UDP. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">CAPAS DE RED</div><h2 class="slide-title">HTTP, HTTPS, TCP y UDP</h2><div class="slide-main"><div class="protocol-rows">
<div class="protocol-stack"><div class="protocol-top">HTTP</div><div class="protocol-mid">Sin cifrado</div><div class="protocol-bottom">TCP - 80</div><div class="protocol-caption">Ejemplo: web HTTP/1.1.</div></div>
<div class="protocol-stack"><div class="protocol-top">HTTPS</div><div class="protocol-mid">HTTP + TLS</div><div class="protocol-bottom">TCP - 443</div><div class="protocol-caption">HTTP/1.1 y HTTP/2 habituales.</div></div>
<div class="protocol-stack"><div class="protocol-top">HTTPS</div><div class="protocol-mid">HTTP/3 + QUIC</div><div class="protocol-bottom">UDP - 443</div><div class="protocol-caption">QUIC incorpora cifrado TLS.</div></div>
</div><div class="slide-note "><strong>Idea clave:</strong> HTTP describe la conversación web. HTTPS es HTTP protegido con cifrado. TCP/UDP transportan datos.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: Importante: HTTPS no significa TCP; HTTP/3 usa QUIC sobre UDP y seguridad TLS integrada. El ejemplo con python3 http.server es HTTP sin TLS, solo laboratorio local. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">DIAGNÓSTICO 1</div><h2 class="slide-title">Consultar la <span>red local</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - diagnóstico</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code large">ip -br addr
ip route</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>ip -br addr</code></div><div class="info-desc">Muestra interfaces y direcciones IP en formato breve.</div></div><div class="info-card "><div class="info-name"><code>ip route</code></div><div class="info-desc">Muestra cómo Linux decide por dónde enviar paquetes.</div></div><div class="info-card "><div class="info-name">Ruta predeterminada</div><div class="info-desc">Suele aparecer como <code>default via ...</code>. Indica la puerta de enlace de salida.</div></div></div></div></div><div class="slide-note thin-note">No confundir la IP de nuestra computadora con la IP pública del proveedor de Internet.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: NOTA EN PC: mostrar interfaces, IP privada y la ruta default. No inventar nombres de interfaces; wlan0, enp*, wlp* dependen del equipo. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">DIAGNÓSTICO 2</div><h2 class="slide-title">Dominio, conectividad y <span>ruta</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - diagnóstico</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">getent ahostsv4 example.com
ping -c 4 1.1.1.1
traceroute example.com</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>getent ahostsv4</code></div><div class="info-desc">Consulta las IPv4 de un nombre usando la resolución del sistema.</div></div><div class="info-card "><div class="info-name"><code>ping -c 4</code></div><div class="info-desc">Envía cuatro pruebas ICMP. No mide la velocidad de Internet.</div></div><div class="info-card "><div class="info-name"><code>traceroute</code></div><div class="info-desc">Muestra saltos de la ruta. En Windows se usa <code>tracert</code>.</div></div></div></div></div><div class="slide-note thin-note">Alternativas: <code>dig +short example.com A</code> para consultar DNS. <code>tracepath example.com</code> para explorar la ruta. Algunas herramientas requieren instalación.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: Probar primero getent; puede devolver varias líneas IPv4. traceroute puede no estar instalado y ciertos routers no responden. ping sin respuesta no prueba que no haya conexión. En Windows se llama tracert. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">DIAGNÓSTICO 3</div><h2 class="slide-title">Consultar servicios y <span>respuestas</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - diagnóstico</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code medium">ss -tuln
curl -I https://example.com</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>ss -tuln</code></div><div class="info-desc">Muestra puertos TCP y UDP que están a la escucha.</div></div><div class="info-card "><div class="info-name"><code>curl -I</code></div><div class="info-desc">Pide solo los encabezados HTTP. Permite comprobar que una web responde.</div></div><div class="info-card "><div class="info-name">Más adelante: <code>-p</code></div><div class="info-desc">Con <code>ss -tulnp</code> también podemos consultar qué programa utiliza cada puerto.</div></div></div></div></div><div class="slide-note thin-note">Un puerto abierto en el firewall no garantiza que exista un servicio escuchando.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: ss: -t TCP, -u UDP, -l escuchando, -n números, -p procesos. No hacer una interpretación excesiva de puertos; curl HTTPS muestra respuesta HTTP, no la apertura de firewall. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">ACCESO REMOTO</div><h2 class="slide-title">Conectarnos con <span>SSH</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - PC local / servidor</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code large">ssh usuario@192.0.2.10
whoami
hostname
exit</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name">SSH</div><div class="info-desc">Permite abrir una terminal cifrada en otro equipo.</div></div><div class="info-card "><div class="info-name">Usuario y dirección</div><div class="info-desc"><code>usuario@IP</code> indica con qué cuenta y a qué servidor conectarnos.</div></div><div class="info-card "><div class="info-name"><code>exit</code></div><div class="info-desc">Termina la sesión remota y regresa a la terminal local.</div></div></div></div></div></div></div>
<!-- NOTAS PARA EL DOCENTE: NOTA: desde una terminal local, conectar al servidor de práctica con cuenta real. Verificar con whoami y hostname que se cambió de equipo. exit. No utilizar la IP ejemplo como IP real. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">OPCIONES SSH</div><h2 class="slide-title">Cambiar puerto y usar <span>llaves</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - SSH</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">ssh -p 2222 usuario@192.0.2.10
ssh -i ~/.ssh/id_ed25519 usuario@192.0.2.10
ssh -v usuario@192.0.2.10</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>-p</code></div><div class="info-desc">Indica un puerto SSH diferente del 22 predeterminado.</div></div><div class="info-card "><div class="info-name"><code>-i</code></div><div class="info-desc">Selecciona una llave privada de autenticación, si existe.</div></div><div class="info-card "><div class="info-name"><code>-v</code></div><div class="info-desc">Muestra más detalles para diagnosticar una conexión.</div></div></div></div></div></div></div>
<!-- NOTAS PARA EL DOCENTE: SSH -p minúscula. La clave -i es un archivo de identidad existente, no genera claves. -v diagnóstico opcional. No copiar ni mostrar claves privadas. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">COPIAR ARCHIVOS</div><h2 class="slide-title">Subir un archivo con <span>scp</span></h2><div class="slide-main"><div class="transfer-flow"><div class="transfer-end"><b>PC local</b><code>archivo1.txt</code></div><div class="transfer-middle">→</div><div class="transfer-end"><b>Servidor</b><code>~/archivo1.txt</code></div></div><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - ejecutar en la PC local</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code large">scp archivo1.txt usuario@192.0.2.10:~/</pre></div><div class="slide-note "><strong>Origen:</strong> archivo de la computadora. <strong>Destino:</strong> usuario y carpeta del servidor. Los dos puntos <code>:</code> separan equipo y ruta.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: NOTA: Desde PC local, en directorio con archivo1.txt, ejecutar scp y luego ssh al servidor para comprobar ls -l. No ejecutar scp dentro de la terminal SSH cuando origen es PC local. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">COPIAR ARCHIVOS</div><h2 class="slide-title">Descargar y copiar <span>carpetas</span></h2><div class="slide-main"><div class="transfer-flow"><div class="transfer-end"><b>Servidor</b><code>~/archivo1.txt</code></div><div class="transfer-middle">→</div><div class="transfer-end"><b>PC local</b><code>./descargado.txt</code></div></div><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - ejecutar en la PC local</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">scp usuario@192.0.2.10:~/archivo1.txt ./descargado.txt
scp -r carpeta/ usuario@192.0.2.10:~/
scp -P 2222 archivo1.txt usuario@192.0.2.10:~/</pre></div><div class="slide-note "><code>-r</code> copia directorios. En <code>scp</code>, <code>-P</code> mayúscula cambia el puerto. En <code>ssh</code> es <code>-p</code> minúscula.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: Primera línea descargar. Segunda solo demostrar si existe carpeta local. Tercera solo ilustrativa si servidor tiene puerto 2222. Indicar que SCP moderno habitualmente transfiere usando SFTP sobre SSH. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">ALTERNATIVA</div><h2 class="slide-title">Transferencias con <span>sftp</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - sesión interactiva</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code medium">sftp usuario@192.0.2.10
sftp&gt; put archivo1.txt
sftp&gt; get archivo1.txt copia.txt
sftp&gt; bye</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>sftp</code></div><div class="info-desc">Abre una sesión interactiva para transferir archivos usando SSH.</div></div><div class="info-card "><div class="info-name"><code>put</code></div><div class="info-desc">Sube un archivo local al servidor.</div></div><div class="info-card "><div class="info-name"><code>get</code></div><div class="info-desc">Descarga un archivo del servidor.</div></div><div class="info-card "><div class="info-name"><code>bye</code></div><div class="info-desc">Cierra la sesión SFTP.</div></div></div></div></div></div></div>
<!-- NOTAS PARA EL DOCENTE: Opcional: si el tiempo es limitado, mostrar solo idea. Los comandos put/get se escriben dentro del prompt sftp>, no en bash. copia.txt evita sobrescribir el original local. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">DESCARGA DE ARCHIVOS</div><h2 class="slide-title">Descargar recursos de <span>Internet</span></h2><div class="slide-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - descargar una imagen</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">curl -L -o logo-curl.png \
  https://www.python.org/static/img/python-logo.png
wget -O logo-wget.png \
  https://www.python.org/static/img/python-logo.png
file logo-*.png</pre></div><div class="two-col" style="margin-top:15px"><div class="info-card"><div class="info-name"><code>curl -L -o</code></div><div class="info-desc">Sigue redirecciones y guarda la descarga con el nombre indicado.</div></div><div class="info-card"><div class="info-name"><code>wget -O</code></div><div class="info-desc">Descarga el recurso y permite elegir su nombre local.</div></div></div><div class="slide-note thin-note">Los dos comandos descargan la misma imagen. <code>file</code> permite comprobar el tipo real del archivo.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: URL comprobada (logo oficial de Python). Ejecutar cualquiera de los dos comandos. La barra invertida permite continuar el comando en la siguiente línea. En wget la O de salida es mayúscula, mientras que curl usa o minúscula. file identifica el formato, no la seguridad del archivo. FUENTES: https://curl.se/docs/manpage.html ; https://www.gnu.org/software/wget/manual/wget.html -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">FIREWALL</div><h2 class="slide-title">Servicio, puerto y <span>firewall</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="card-stack "><div class="info-card "><div class="info-name">Programa o servicio</div><div class="info-desc">Es quien escucha y responde en un puerto, por ejemplo un servidor web.</div></div><div class="info-card "><div class="info-name">Netfilter / nftables</div><div class="info-desc">Linux filtra paquetes mediante mecanismos del kernel. <code>nft</code> permite reglas detalladas.</div></div><div class="info-card "><div class="info-name">UFW</div><div class="info-desc">Una interfaz sencilla para administrar reglas. No es la única opción de Linux.</div></div></div></div><div class="col-aside"><div class="flow-chain" style="grid-template-columns:1fr 22px 1fr 22px 1fr"><div class="flow-node"><div class="flow-title">Cliente</div><div class="flow-sub">Solicita conexión</div></div><div class="flow-arrow">→</div><div class="flow-node"><div class="flow-title">Firewall</div><div class="flow-sub">Permite o bloquea</div></div><div class="flow-arrow">→</div><div class="flow-node"><div class="flow-title">Servicio</div><div class="flow-sub">Escucha un puerto</div></div></div><div class="slide-note thin-note">Permitir el puerto no inicia el programa. Iniciar el programa no modifica las reglas del firewall.</div></div></div></div></div>
<!-- NOTAS PARA EL DOCENTE: Distinguir escuchar de permitir. UFW predeterminado en Ubuntu; en Debian puede no estar instalado. nftables usa tablas y cadenas, no hay nombres predefinidos universales. No manejar UFW y nft sobre misma configuración real sin cuidado. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">SERVICIOS Y PUERTOS</div><h2 class="slide-title">¿Quién usa el <span>puerto 8000</span>?</h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - puertos en escucha</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">sudo ss -ltnp
sudo ss -ltnp '( sport = :8000 )'</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>ss -ltnp</code></div><div class="info-desc">Muestra puertos TCP en escucha y los procesos asociados.</div></div><div class="info-card "><div class="info-name"><code>-p</code></div><div class="info-desc">Muestra el programa y su identificador (PID) cuando tenemos permisos.</div></div><div class="info-card "><div class="info-name"><code>sport = :8000</code></div><div class="info-desc">Filtra por el puerto local 8000. Si no aparece nada, prueba otro puerto.</div></div><div class="info-card "><div class="info-name">¿Usas Docker?</div><div class="info-desc"><code>docker ps</code> muestra los puertos publicados de los contenedores.</div></div></div></div></div></div></div>
<!-- NOTAS PARA EL DOCENTE: Usar un puerto ya existente, como 8000 o 22. -l sockets en escucha, -t TCP, -n no resolver nombres, -p proceso/PID, sudo para procesos de otros usuarios. Si Docker publica por NAT, ss no siempre identifica el contenedor. docker ps es otra pista y es opcional. No iniciar un servidor temporal. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">FIREWALL - REVISIÓN</div><h2 class="slide-title">Comprobar las <span>reglas</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - Linux con UFW</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code large">sudo ufw status verbose
sudo ufw status numbered</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>status verbose</code></div><div class="info-desc">Indica si está activo, reglas y políticas predeterminadas.</div></div><div class="info-card "><div class="info-name"><code>status numbered</code></div><div class="info-desc">Enumera reglas para identificarlas y revisarlas.</div></div><div class="info-card "><div class="info-name">Antes de habilitar</div><div class="info-desc">En un servidor remoto, se debe permitir SSH y contar con acceso de recuperación.</div></div></div></div></div><div class="slide-note thin-note">Si aparece <code>Status: inactive</code>, las reglas se pueden registrar, pero no bloquean tráfico hasta que UFW esté activo. No activarlo en el VPS de clase.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: IMPORTANTE: si ufw está inactivo en tu PC, no activar por sorpresa. Revisar primero qué sistema de firewall maneja el equipo. En VPS/CT no activar/cambiar sin acceso de recuperación ni permiso. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">FIREWALL - REGLAS</div><h2 class="slide-title">Abrir, bloquear y <span>eliminar</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - UFW</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code small">sudo ufw allow 8000/tcp
sudo ufw delete allow 8000/tcp
sudo ufw deny 8000/tcp
sudo ufw delete deny 8000/tcp</pre></div></div><div class="col-aside"><div class="step-label">COMPARACIÓN, NO EJECUTAR</div><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>nftables - ejemplo equivalente</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code extra-small">sudo nft add rule inet filter input \
  tcp dport 8000 accept</pre></div><div class="card-stack compact-cards"><div class="info-card "><div class="info-name"><code>allow</code></div><div class="info-desc">Agrega una regla que permite el puerto.</div></div><div class="info-card "><div class="info-name"><code>deny</code></div><div class="info-desc">Agrega una regla que bloquea el puerto.</div></div><div class="info-card "><div class="info-name"><code>delete</code></div><div class="info-desc">Elimina la regla indicada. No es lo mismo que bloquear.</div></div></div><div class="slide-note thin-note"><code>nft</code> requiere una tabla y una cadena creadas previamente.</div></div></div><div class="slide-note thin-note">Comprueba cada paso con <code>sudo ufw status numbered</code>. Usaremos solo UFW.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: Secuencia en PC de prueba, SIEMPRE consultar estado; permite, observa, elimina regla allow, agrega deny, observa y elimina deny. nftables ilustrativo requiere tabla/cadena, no universal ni ejecutar. En UFW activo, reglas de precedencia/conflictos importan. localhost loopback no sirve como prueba de bloqueo externo. -->

---
layout: none
---

<div class="content-slide"><div class="mini-corner"></div><div class="mini-footer"></div><div class="kicker">FIREWALL - OPCIONES</div><h2 class="slide-title">Protocolos, rangos y <span>origen</span></h2><div class="slide-main"><div class="two-col wide"><div class="col-main"><div class="code-window"><div class="code-titlebar"><span class="code-dot"></span><span>terminal - ejemplos de UFW</span><span class="window-buttons">- &nbsp; &#9633; &nbsp; x</span></div><pre class="shell-code compact">sudo ufw allow 53/udp
sudo ufw allow 8000:8010/tcp
sudo ufw allow from 192.168.1.10 \
  to any port 22 proto tcp</pre></div></div><div class="col-aside"><div class="card-stack "><div class="info-card "><div class="info-name"><code>53/udp</code></div><div class="info-desc">Permitiría solicitudes entrantes a un servicio DNS que use UDP.</div></div><div class="info-card "><div class="info-name"><code>8000:8010/tcp</code></div><div class="info-desc">Permite un rango de puertos TCP, del 8000 al 8010.</div></div><div class="info-card "><div class="info-name"><code>from 192.168.1.10</code></div><div class="info-desc">Limita una regla a esa IP de origen (si otras reglas no dan acceso).</div></div></div></div></div><div class="slide-note thin-note">Ejemplos ilustrativos: no dejar puertos abiertos innecesariamente. Para practicar sin aplicar cambios: <code>sudo ufw --dry-run allow 8000:8010/tcp</code>.</div></div></div>
<!-- NOTAS PARA EL DOCENTE: No ejecutar los tres de forma indiscriminada. Mostrar dry-run como demo de rango. Protocolos: 53 UDP DNS es ejemplo de servicio ENTRANTE, no es necesario para resolver dominios como cliente. Restricción por IP no garantiza exclusividad si ya hay regla más permisiva. Mencionar limpieza con delete. -->

---
layout: none
---

<div class="closing-slide"><h2 class="closing-title">¿<span>Preguntas</span>?</h2><p class="closing-sub">Fundamentos de Linux - Clase 7</p></div>
<!-- NOTAS PARA EL DOCENTE: Cierre del curso. Pedir que expliquen: un puerto en escucha, una regla de firewall y cómo subir/descargar un archivo por SSH. -->
