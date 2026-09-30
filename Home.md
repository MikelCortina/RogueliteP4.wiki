<h1>Wiki del Equipo</h1>

<p>Bienvenido a la documentaci&oacute;n oficial del repositorio. Aqu&iacute; encontrar&aacute;s toda la informaci&oacute;n t&eacute;cnica, arquitect&oacute;nica y de dise&ntilde;o de nuestros proyectos activos.</p>

<hr>

<h1>Proyecto 1: Slots &amp; Potatoes</h1>

<h2>1. Informaci&oacute;n General</h2>
<ul>
    <li><strong>T&iacute;tulo del proyecto:</strong> Slots &amp; Potatoes.</li>
    <li><strong>Descripci&oacute;n breve:</strong> Un videojuego <em>roguelite</em> de supervivencia por oleadas (<em>auto-battler</em>) donde el flujo del combate, la econom&iacute;a y la obtenci&oacute;n de habilidades est&aacute;n dictados por una m&aacute;quina tragaperras (slot) integrada directamente en la acci&oacute;n.</li>
    <li><strong>G&eacute;nero:</strong> Supervivencia / Auto-battler / Roguelite.</li>
    <li><strong>Motor y Plataforma:</strong> Unity (C#) enfocado inicialmente a PC.</li>
</ul>

<h2>2. Estructura T&eacute;cnica y Arquitectura (TDD)</h2>
<p>El prop&oacute;sito principal del pipeline t&eacute;cnico no es programar un c&oacute;digo r&iacute;gido, sino llegar r&aacute;pido a una <em>Vertical Slice</em> fiel al dise&ntilde;o. Para ello, aplicamos principios SOLID, comunicaci&oacute;n por eventos o callbacks (evitando referencias cruzadas innecesarias), dependencias hacia interfaces y desacoplamiento de l&oacute;gica y presentaci&oacute;n. Todo el contenido vive en datos configurables (<code>ScriptableObjects</code> o <em>Data Assets</em>).</p>

<p>El juego se estructura mediante los siguientes m&oacute;dulos:</p>
<ul>
    <li><strong><code>GameManager / RunManager</code>:</strong> Controla el estado global (men&uacute;, run, tienda, pausa, fin). No contiene l&oacute;gica de armas ni enemigos.</li>
    <li><strong><code>WaveManager</code>:</strong> Gestiona la duraci&oacute;n de oleadas, generaci&oacute;n de enemigos y transici&oacute;n a la tienda.</li>
    <li><strong><code>ShopManager</code>:</strong> Administra las ofertas, compras, refrescos y restricciones de desbloqueo mediante cat&aacute;logos de datos.</li>
    <li><strong><code>PlayerStats</code>:</strong> Contenedor central de los atributos (vida, da&ntilde;o, cadencia, cr&iacute;tico, reducci&oacute;n, regeneraci&oacute;n, movimiento). Punto &uacute;nico de consulta.</li>
    <li><strong><code>WeaponSystem</code>:</strong> Gestiona el arma equipada, su disparo autom&aacute;tico, escalado con las stats del jugador y nivel de mejora.</li>
    <li><strong><code>SlotSystem</code>:</strong> Controla la carga, tirada, activaci&oacute;n y sobrecarga. Est&aacute; separada completamente de las armas y s&iacute;mbolos.</li>
    <li><strong><code>SymbolSystem</code>:</strong> Resuelve los s&iacute;mbolos obtenidos, aplica efectos base, mejoras y jackpot. Basado puramente en datos.</li>
    <li><strong><code>PassiveSystem</code>:</strong> Aplica modificadores permanentes de reglas globales de forma controlada.</li>
    <li><strong><code>EnemySystem</code>:</strong> Controla vida, da&ntilde;o recibido, muerte y drop de recompensas.</li>
    <li><strong><code>CurrencySystem</code>:</strong> Administra monedas, combos y vales de oleada.</li>
</ul>

<h2>3. Calendarizaci&oacute;n y Pipeline de Producci&oacute;n</h2>
<p>El plan de desarrollo se divide en 8 fases y un orden de entrega recomendado para no construir sobre bases inestables:</p>
<ol>
    <li><strong>Fase 1 - Base Jugable:</strong> Escena de gameplay, movimiento y c&aacute;mara del jugador, sistema de vida/da&ntilde;o, spawns sencillos y enemigo b&aacute;sico.</li>
    <li><strong>Fase 2 - Sistema de Estad&iacute;sticas:</strong> Modificar y aplicar stats al jugador desde datos (da&ntilde;o, cadencia, cr&iacute;tico, etc.) y mostrarlos en UI/debug.</li>
    <li><strong>Fase 3 - Armas:</strong> M&oacute;dulos b&aacute;sicos de fusil de asalto, boomerang y cuerpo a cuerpo, con comportamiento base y escalado de stats.</li>
    <li><strong>Fase 4 - El N&uacute;cleo (Slot):</strong> Sistema que se carga al golpear, genera tiradas al umbral, maneja sobrecargas y pierde carga al recibir da&ntilde;o.</li>
    <li><strong>Fase 5 - S&iacute;mbolos:</strong> Implementaci&oacute;n en datos (escudo, monedas, ofensivo, stat plana) con sus efectos base, escalado y comportamiento jackpot.</li>
    <li><strong>Fase 6 - Oleadas y Tienda:</strong> Secuencia de enemigos, generaci&oacute;n de econom&iacute;a en combate y transici&oacute;n a tienda para comprar/mejorar objetos.</li>
    <li><strong>Fase 7 - Pasivas:</strong> Modificadores de la <em>run</em> que cambian reglas espec&iacute;ficas separadas de los s&iacute;mbolos.</li>
    <li><strong>Fase 8 - Progresi&oacute;n y Desbloqueos:</strong> Persistencia ligera desde el men&uacute;, desbloqueo de armas y s&iacute;mbolos, y semialeatoriedad de tienda.</li>
</ol>

<hr>
<br>

<h1>Proyecto 2: Pastor del Caser&iacute;o (GDD)</h1>

<h2>1. Visi&oacute;n General del Juego</h2>
<ul>
    <li><strong>Descripci&oacute;n breve:</strong> Juego en el que empiezas con un peque&ntilde;o reba&ntilde;o de ovejas y debes hacerlo crecer mientras reparas tu viejo caser&iacute;o. Cuidas de tu ganado, lo llevas a pastar a fincas alejadas y peligrosas, y desbloqueas gadgets para nuevas adversidades.</li>
    <li><strong>G&eacute;nero:</strong> Simulaci&oacute;n / Aventura / Gesti&oacute;n.</li>
    <li><strong>Motor y Plataforma:</strong> Unity (C#). Plataforma por definir.</li>
</ul>

<h2>2. Estructura y Mundo</h2>
<p>Existen dos enfoques en evaluaci&oacute;n: Mundo Abierto (Metroidvania con zonas persistentes) vs Bucle Cerrado (niveles lineales con inicio y fin). Actualmente se prefiere el Mundo Abierto si los tiempos de desarrollo lo permiten. El mapa se divide en tres capas:</p>
<ul>
    <li><strong>Caser&iacute;o (HUB):</strong> Granja apartada, centro de operaciones. Entrar avanza el tiempo 12 horas. Permite mejoras (nuevas vallas, caseta del perro, cobertizo, huerto).</li>
    <li><strong>Pueblo:</strong> Nodo central. Se compran suministros, recogen misiones (retos) y se vende lana y leche.</li>
    <li><strong>Caminos y Fincas:</strong> Zonas de juego activo. Las fincas tienen hierba que las ovejas deben consumir al 100% como condici&oacute;n de completado.</li>
</ul>

<h2>3. Game Loop y Econom&iacute;a</h2>
<p><strong>Bucle:</strong> Caser&iacute;o &rarr; Pueblo &rarr; Viaje a la finca (encuentros/misiones) &rarr; Estancia y pastoreo &rarr; Vuelta (opcional, recolecci&oacute;n y venta).</p>
<p><strong>Recursos:</strong></p>
<ul>
    <li><strong>Felicidad / Estr&eacute;s:</strong> Barra global del reba&ntilde;o afectada por el clima, lobos y comida (tienen una barra de comida oculta). Modifica la calidad de los recursos.</li>
    <li><strong>Lana:</strong> Se genera pasivamente, su calidad depende de la felicidad, y sirve para saltos grandes en progreso.</li>
    <li><strong>Leche:</strong> Recolecci&oacute;n diaria basada en la cantidad de hierba consumida. Sirve para comprar herramientas y objetos peque&ntilde;os.</li>
</ul>

<h2>4. Sistema de IA (Flocking: Ovejas y Lobos)</h2>
<p>El coraz&oacute;n t&eacute;cnico del juego. Est&aacute; dividido en <code>FlockManager</code> (cerebro colectivo) y <code>SheepAgent</code> (l&oacute;gica individual).</p>
<ul>
    <li><strong>M&aacute;quina de Estados (FSM):</strong> Tres estados principales: <em>Grazing</em> (pastando pac&iacute;ficamente), <em>Flocking</em> (agrupadas al acercarse el jugador o con estr&eacute;s moderado) y <em>Fleeing</em> (huyendo del peligro). Posee hist&eacute;resis para evitar parpadeos de estado.</li>
    <li><strong>Sistema de Arousal:</strong> Variable emocional que dicta el miedo. Sube r&aacute;pido al asustarse y baja lentamente. El estr&eacute;s se contagia socialmente entre las ovejas cercanas.</li>
    <li><strong>Fuerzas Boids Extendidas:</strong> Incluye Separaci&oacute;n, Alineaci&oacute;n, Cohesi&oacute;n, adem&aacute;s de <em>DensityStress</em> (rechazo al exceso de agrupaci&oacute;n), atracci&oacute;n magn&eacute;tica <em>Anti-Split</em> (emergencia si una se separa mucho) y <em>Flower Attraction</em> para guiar al reba&ntilde;o.</li>
    <li><strong>Lobos:</strong> Spawnean desde bordes de forma programable. Buscan aislar a una oveja. Si entran en el campo de visi&oacute;n, disparan el p&aacute;nico.</li>
    <li><strong>Integraci&oacute;n NavMesh:</strong> Todo movimiento se proyecta sobre el NavMesh para evitar bloqueos.</li>
</ul>

<h2>5. Misiones, Clima y Detalles Extra</h2>
<ul>
    <li><strong>Misiones:</strong> <em>Retos</em> dados por NPCs en el tabl&oacute;n, y <em>Coleccionables</em> escondidos en el mundo.</li>
    <li><strong>Clima:</strong> El viento empuja din&aacute;micamente al reba&ntilde;o. La lluvia obliga a las ovejas a buscar refugio para pastar. Queda pendiente decidir si es un clima fijo por nivel o din&aacute;mico entre visitas.</li>
    <li><strong>Mejoras T&eacute;cnicas (Backlog):</strong> Resolver cuellos de botella $O(n^2)$ en el c&aacute;lculo de Boids usando Spatial Hashing si el n&uacute;mero de ovejas sube de 60, y arreglar sesgos en el contagio del <em>arousal</em>.</li>
</ul>