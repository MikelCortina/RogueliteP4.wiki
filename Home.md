<h1>Wiki: Slots &amp; Potatoes</h1>

<p>Bienvenido a la documentaci&oacute;n oficial del proyecto <strong>Slots &amp; Potatoes</strong>. En este repositorio encontrar&aacute;s toda la informaci&oacute;n t&eacute;cnica, arquitect&oacute;nica y de dise&ntilde;o necesaria para el desarrollo de la Vertical Slice[cite: 67, 85].</p>

<h2>&Iacute;ndice</h2>
<ol>
    <li><a href="#informacion-general">Informaci&oacute;n General</a></li>
    <li><a href="#sobre-el-proyecto">Sobre el proyecto</a></li>
    <li><a href="#calendarizacion">Calendarizaci&oacute;n</a></li>
    <li><a href="Game-Design-Document">GDD (Game Design Document)</a></li>
    <li><a href="Technical-Design-Document">TDD (Technical Design Document)</a></li>
    <li><a href="Bibliografia">Bibliograf&iacute;a y referencias</a></li>
</ol>

<hr>

<h2 id="informacion-general">Informaci&oacute;n General</h2>
<ul>
    <li><strong>T&iacute;tulo del proyecto:</strong> Slots &amp; Potatoes[cite: 67].</li>
    <li><strong>Descripci&oacute;n breve:</strong> Un videojuego <em>roguelite</em> de supervivencia por oleadas (<em>auto-battler</em>) donde el flujo del combate, la econom&iacute;a y la obtenci&oacute;n de habilidades est&aacute;n dictados por una m&aacute;quina tragaperras (slot) integrada directamente en la acci&oacute;n[cite: 67, 83].</li>
    <li><strong>G&eacute;nero:</strong> Supervivencia / Auto-battler / Roguelite[cite: 67, 83].</li>
    <li><strong>Motor y Plataforma:</strong> Unity (C#) enfocado inicialmente a PC[cite: 85].</li>
</ul>

<hr>

<h2 id="sobre-el-proyecto">Sobre el proyecto</h2>
<ul>
    <li><strong>Objetivos de la experiencia:</strong> Conseguir un bucle jugable fren&eacute;tico donde el jugador no tenga que preocuparse de apuntar o disparar, sino de esquivar multitudes de enemigos mientras toma decisiones estrat&eacute;gicas r&aacute;pidas sobre qu&eacute; s&iacute;mbolos activar y c&oacute;mo hacer evolucionar su <em>build</em> a trav&eacute;s de la tienda y la tragaperras[cite: 67, 68, 73].</li>
    <li><strong>Origen de la idea:</strong> Surge de la intenci&oacute;n de integrar la aleatoriedad controlada de los juegos de apuestas y <em>deckbuilders</em> en un entorno de acci&oacute;n en tiempo real, inspir&aacute;ndose en din&aacute;micas de itemizaci&oacute;n por azar[cite: 83].</li>
    <li><strong>Scope de la Vertical Slice:</strong> El objetivo no es programar el juego entero, sino alcanzar r&aacute;pido una versi&oacute;n fiel al GDD: una <em>run</em> completa con men&uacute;, selecci&oacute;n de s&iacute;mbolos y pasivas, un par de armas funcionales, oleadas simples de enemigos, tienda y la m&aacute;quina tragaperras totalmente operativa[cite: 85].</li>
</ul>

<hr>

<h2 id="calendarizacion">Calendarizaci&oacute;n y Pipeline</h2>
<p>El plan de desarrollo se divide en un <em>pipeline</em> estricto dise&ntilde;ado para validar los sistemas independientes antes de acoplarlos[cite: 85, 90]:</p>
<ul>
    <li><strong>Fase 1 - Base Jugable y Entorno:</strong> Desarrollo del movimiento del jugador, c&aacute;mara, sistema de vida, recibir da&ntilde;o, y creaci&oacute;n del enemigo b&aacute;sico con l&oacute;gica de persecuci&oacute;n y muerte[cite: 85, 90].</li>
    <li><strong>Fase 2 - Sistema de Estad&iacute;sticas y Armas:</strong> Implementaci&oacute;n del gestor de estad&iacute;sticas (da&ntilde;o, cadencia, cr&iacute;tico, velocidad, etc.) y desarrollo de los m&oacute;dulos de armamento (fusil, boomerang y cuerpo a cuerpo) que escalan en base a dichos atributos[cite: 86, 90].</li>
    <li><strong>Fase 3 - El N&uacute;cleo (Slot y S&iacute;mbolos):</strong> Creaci&oacute;n del sistema de la m&aacute;quina tragaperras (carga por tiempo, tiradas, sobrecarga) separado estructuralmente del sistema de resoluci&oacute;n de s&iacute;mbolos y detecci&oacute;n de <em>Jackpots</em>[cite: 86, 87].</li>
    <li><strong>Fase 4 - Bucle, Econom&iacute;a y Pulido:</strong> Conexi&oacute;n del sistema de oleadas secuenciadas con la transici&oacute;n a la tienda, integraci&oacute;n de las pasivas inmutables y persistencia ligera de desbloqueos en el men&uacute; principal[cite: 87, 88].</li>
</ul>