<h1>Wiki: Slots &amp; Potatoes</h1>

<p>Bienvenido a la documentaci&oacute;n oficial del proyecto <strong>Slots &amp; Potatoes</strong>.</p>

<h2>&Iacute;ndice</h2>
<ol>
    <li><a href="#informacion-general">Informaci&oacute;n General</a></li>
    <li><a href="#sobre-el-proyecto">Sobre el proyecto</a></li>
    <li><a href="#calendarizacion">Calendarizaci&oacute;n</a></li>
    <li><a href="#gdd-game-design-document">GDD (Game Design Document)</a></li>
    <li><a href="#tdd-technical-design-document">TDD (Technical Design Document)</a></li>
    <li><a href="#bibliografia-y-referencias">Bibliograf&iacute;a y referencias</a></li>
</ol>

<hr>

<h2 id="informacion-general">Informaci&oacute;n General</h2>
<ul>
    <li><strong>T&iacute;tulo del proyecto:</strong> Slots &amp; Potatoes</li>
    <li><strong>Descripci&oacute;n breve:</strong> Un videojuego <em>roguelite</em> de supervivencia por oleadas (<em>auto-battler</em>) donde la construcci&oacute;n de builds, la econom&iacute;a y la obtenci&oacute;n de habilidades dependen de las tiradas y mec&aacute;nicas de una m&aacute;quina tragaperras (slot) integrada en el combate.</li>
</ul>

<hr>

<h2 id="sobre-el-proyecto">Sobre el proyecto</h2>
<ul>
    <li><strong>Objetivos:</strong> Crear una experiencia de supervivencia fren&eacute;tica en la que el jugador deba gestionar oleadas de enemigos, recoger monedas y optimizar una m&aacute;quina tragaperras para escalar en poder. El objetivo a nivel de desarrollo es lograr una <em>vertical slice</em> s&oacute;lida y funcional que demuestre el bucle principal.</li>
    <li><strong>Origen de la idea:</strong> La propuesta nace de la intenci&oacute;n de mezclar el g&eacute;nero <em>auto-battler</em> de arenas y supervivencia con sistemas de itemizaci&oacute;n basados en el azar, otorgando al jugador la agencia de hacer evolucionar su build a lo largo del tiempo de manera din&aacute;mica en lugar de tener configuraciones est&aacute;ticas.</li>
    <li><strong>Principales referencias e inspiraciones:</strong>
        <ul>
            <li><em>Brotato:</em> Para el bucle jugable, el sistema de arenas, oleadas y auto-ataque.</li>
            <li><em>Slots &amp; Daggers:</em> Como inspiraci&oacute;n central para la itemizaci&oacute;n y las mec&aacute;nicas de tragaperras integradas en el gameplay.</li>
        </ul>
    </li>
    <li><strong>Scope:</strong> El alcance de esta entrega (Vertical Slice) contempla una <em>run</em> completa funcional. Esto incluye: men&uacute; principal, selecci&oacute;n de s&iacute;mbolos y pasivas, 3 armas funcionales (fusil, boomerang, cuerpo a cuerpo), oleadas b&aacute;sicas de enemigos, sistema de econom&iacute;a/tienda, tragaperras operativa y una progresi&oacute;n m&iacute;nima. Quedan fuera del scope inicial el arte final, animaciones complejas y la narrativa.</li>
</ul>

<hr>

<h2 id="calendarizacion">Calendarizaci&oacute;n</h2>
<p>El plan de trabajo se organiza mediante un pipeline de producci&oacute;n enfocado en validar primero el n&uacute;cleo funcional:</p>
<ul>
    <li><strong>Semana 1 - Base Jugable y Estad&iacute;sticas:</strong>
        <ul>
            <li>Movimiento, c&aacute;mara, sistema de vida y da&ntilde;o.</li>
            <li>Enemigo b&aacute;sico y <em>spawns</em>.</li>
            <li>Sistema de estad&iacute;sticas base del jugador (da&ntilde;o, cadencia, cr&iacute;tico, reducci&oacute;n, regeneraci&oacute;n, velocidad).</li>
        </ul>
    </li>
    <li><strong>Semana 2 - Armamento, Slot y S&iacute;mbolos:</strong>
        <ul>
            <li><em>WeaponSystem</em> base con 3 armas y escalado.</li>
            <li><em>SlotSystem</em>: cargas, tiradas y sobrecargas.</li>
            <li><em>SymbolSystem</em>: dise&ntilde;o e implementaci&oacute;n de los primeros s&iacute;mbolos basados en datos.</li>
        </ul>
    </li>
    <li><strong>Semana 3 - Bucle completo y Pulido:</strong>
        <ul>
            <li><em>WaveManager</em> y <em>ShopSystem</em> (oleadas y tienda).</li>
            <li><em>PassiveSystem</em> (modificadores permanentes).</li>
            <li>Desbloqueos, persistencia ligera, men&uacute;s y testeo general de la <em>Vertical Slice</em>.</li>
        </ul>
    </li>
</ul>

<hr>

<h2 id="gdd-game-design-document">GDD (Game Design Document)</h2>

<h3>1. Overview</h3>
<p><em>Slots &amp; Potatoes</em> es un juego de acci&oacute;n y supervivencia donde el jugador se enfrenta a hordas incesantes de enemigos. Antes de iniciar una partida (<em>run</em>), se configuran los s&iacute;mbolos y pasivas. Durante el combate, el jugador no dispara manualmente; su arma ataca sola. El jugador debe moverse para esquivar y recoger monedas mientras una m&aacute;quina tragaperras se carga con el tiempo. Al activarse, la slot genera beneficios temporales, proyectiles o mejoras de estad&iacute;sticas. Tras cada oleada, se accede a una tienda para mejorar armas y s&iacute;mbolos.</p>

<h3>2. Project pillars</h3>
<ul>
    <li><strong>Sinergia Evolutiva:</strong> Las builds deben construirse de forma reactiva. Los s&iacute;mbolos y pasivas deben interaccionar entre s&iacute; para crear combinaciones poderosas.</li>
    <li><strong>Legibilidad en el Caos:</strong> Pese a la gran cantidad de enemigos y activaciones de la slot, los efectos deben ser claros, frecuentes y f&aacute;ciles de leer.</li>
    <li><strong>Acci&oacute;n Directa, Estrategia Indirecta:</strong> El combate mec&aacute;nico es sencillo (moverse y esquivar), pero la carga cognitiva reside en las decisiones de la tienda y la composici&oacute;n de la tragaperras.</li>
</ul>

<h3>3. Project flow</h3>
<ol>
    <li><strong>Men&uacute; Inicial:</strong> Selecci&oacute;n de s&iacute;mbolos iniciales y pasivas inmutables.</li>
    <li><strong>Arena (Fase de combate):</strong> Sobrevivir al tiempo de la oleada. Los enemigos sueltan monedas. La tragaperras se carga de forma pasiva y genera efectos.</li>
    <li><strong>Tienda (Fase de gesti&oacute;n):</strong> Gasto de monedas y vales de oleada para comprar o mejorar armas y s&iacute;mbolos.</li>
    <li><strong>Bucle:</strong> Regreso a la arena con mayor dificultad.</li>
</ol>

<h3>4. Features y sistemas</h3>

<h4>A. Sistema de Estad&iacute;sticas</h4>
<ul>
    <li><strong>Descripci&oacute;n general:</strong> Atributos base que definen el poder del jugador y c&oacute;mo escalan sus armas.</li>
    <li><strong>Objetivos:</strong> Permitir la personalizaci&oacute;n y definir roles (tanque, ca&ntilde;&oacute;n de cristal, regeneraci&oacute;n r&aacute;pida).</li>
    <li><strong>Reglas:</strong> Las estad&iacute;sticas incluyen Da&ntilde;o, Cadencia, Cr&iacute;tico, Reducci&oacute;n de Da&ntilde;o, Regeneraci&oacute;n, Velocidad de Movimiento, Vida M&aacute;xima y Velocidad de Carga. Todas interact&uacute;an directamente con los multiplicadores de las armas.</li>
</ul>

<h4>B. Sistema de Armas</h4>
<ul>
    <li><strong>Descripci&oacute;n general:</strong> Ataque b&aacute;sico del jugador. Se incluyen tipos como el Fusil de asalto, el Boomerang y el barrido Cuerpo a cuerpo.</li>
    <li><strong>Objetivos:</strong> Diferenciar estilos de juego primarios.</li>
    <li><strong>Reglas:</strong> Atacan autom&aacute;ticamente al enemigo m&aacute;s cercano. Escalan con da&ntilde;o, cadencia y cr&iacute;tico, sumando una estad&iacute;stica secundaria propia de cada arma. Mejorarlas en la tienda aumenta su porcentaje de escalado.</li>
</ul>

<h4>C. M&aacute;quina Tragaperras (Slot)</h4>
<ul>
    <li><strong>Descripci&oacute;n general:</strong> El n&uacute;cleo generador de ventajas del juego.</li>
    <li><strong>Objetivos:</strong> Inyectar un elemento de azar controlable que recompense la buena construcci&oacute;n de la build.</li>
    <li><strong>Reglas:</strong> Se carga por tiempo. Al llenarse, rueda autom&aacute;ticamente. Si quedan s&iacute;mbolos activos pendientes, entra en "sobrecarga" para guardar la siguiente tirada.</li>
</ul>

<h4>D. S&iacute;mbolos</h4>
<ul>
    <li><strong>Descripci&oacute;n general:</strong> Elementos que aparecen en la tragaperras al tirar.</li>
    <li><strong>Objetivos:</strong> Otorgar mejoras continuas y acumulables a lo largo del combate.</li>
    <li><strong>Reglas:</strong>
        <ul>
            <li><strong>Tipos:</strong> Estad&iacute;sticas (mejoras planas), Frecuentes/Activos (efectos breves, curas, proyectiles), Conversi&oacute;n (transforman una stat en otra), de Slot (alteran la propia m&aacute;quina).</li>
            <li><strong>Jackpot:</strong> Obtener tres s&iacute;mbolos iguales en una tirada activa una versi&oacute;n muy potenciada de su efecto.</li>
        </ul>
    </li>
</ul>

<h4>E. Modificadores de Mec&aacute;nica (Pasivas)</h4>
<ul>
    <li><strong>Descripci&oacute;n general:</strong> Mejoras estructurales compradas con Vales de oleada.</li>
    <li><strong>Objetivos:</strong> Alterar el funcionamiento base de la partida desde el minuto cero.</li>
    <li><strong>Reglas:</strong> Se equipan antes de empezar. Pueden modificar el comportamiento de las armas, la tragaperras (ej. a&ntilde;adir un 4&ordm; carrete), los s&iacute;mbolos o la econom&iacute;a.</li>
</ul>

<h4>F. Enemigos y Oleadas</h4>
<ul>
    <li><strong>Descripci&oacute;n general:</strong> Amenazas que escalan en n&uacute;mero y dificultad.</li>
    <li><strong>Objetivos:</strong> Poner a prueba la capacidad de supervivencia y el da&ntilde;o por segundo (DPS) de la build.</li>
    <li><strong>Reglas:</strong> Aparecen de manera secuenciada. Incluyen variaciones: B&aacute;sicos, Perseguidores en horda, Escupidores (proyectiles), Escupidores de anillas y Corredores (<em>dash</em>). Cada 5 oleadas ocurre un evento especial (pico de dificultad o jefe).</li>
</ul>

<h3>5. Tutorializaci&oacute;n + Accesibilidad</h3>
<p>La accesibilidad se basa en la automatizaci&oacute;n de la carga cognitiva motriz. Al ser los ataques autom&aacute;ticos, el jugador solo debe concentrarse en el movimiento. Los efectos visuales de los s&iacute;mbolos ser&aacute;n consistentes y f&aacute;ciles de identificar. La tutorializaci&oacute;n se integrar&aacute; de forma progresiva: las primeras rondas introducir&aacute;n mec&aacute;nicas de una en una (primero movimiento y disparo, luego uso de la tienda, y finalmente las interacciones complejas de la tragaperras).</p>

<h3>6. Objetivos usuario</h3>
<ul>
    <li><strong>Micro-objetivo:</strong> Sobrevivir al temporizador de cada oleada esquivando ataques y recolectando la mayor cantidad de oro posible.</li>
    <li><strong>Macro-objetivo:</strong> Construir una sinergia invencible gestionando los <em>rerolls</em> de la tienda y maximizando las probabilidades de obtener <em>Jackpots</em> &uacute;tiles.</li>
</ul>

<h3>7. Controles</h3>
<ul>
    <li><strong>Movimiento:</strong> Teclas WASD o Joystick izquierdo.</li>
    <li><strong>Activaci&oacute;n de s&iacute;mbolos activos:</strong> Bot&oacute;n dedicado (ej. Espacio o Bot&oacute;n A en mando) requerido para desencadenar los s&iacute;mbolos con efecto activo extra&iacute;dos por la slot.</li>
    <li><strong>Interacci&oacute;n UI/Tienda:</strong> Rat&oacute;n o navegaci&oacute;n con cruceta/botones del mando.</li>
</ul>

<hr>

<h2 id="tdd-technical-design-document">TDD (Technical Design Document)</h2>

<h3>1. Objetivos t&eacute;cnicos</h3>
<ul>
    <li>Implementar una arquitectura modular que separe estrictamente el contenido de la l&oacute;gica (empleando bases de datos de assets en lugar de valores duros en el c&oacute;digo).</li>
    <li>Desarrollar una base escalable donde a&ntilde;adir nuevas armas, pasivas o s&iacute;mbolos no requiera reescribir los <em>managers</em> principales.</li>
    <li>Conseguir una <em>Vertical Slice</em> jugable y sin <em>crasheos</em> cr&iacute;ticos como prueba de concepto funcional.</li>
</ul>

<h3>2. Riesgos t&eacute;cnicos</h3>
<ul>
    <li><strong>Problemas de rendimiento por cantidad de entidades:</strong> Al ser un juego de oleadas, un n&uacute;mero masivo de enemigos y proyectiles simult&aacute;neos puede saturar el hilo principal.
        <ul>
            <li><em>Soluci&oacute;n:</em> Implementar <em>Object Pooling</em> para enemigos, proyectiles y textos flotantes de da&ntilde;o, y establecer un l&iacute;mite duro de enemigos m&aacute;ximos activos en pantalla.</li>
        </ul>
    </li>
    <li><strong>Acoplamiento de sistemas (C&oacute;digo Espagueti):</strong> Riesgo de que la tragaperras, los atributos y la tienda est&eacute;n entrelazados de manera insalvable.
        <ul>
            <li><em>Soluci&oacute;n:</em> Seguir estrictamente el patr&oacute;n de responsabilidad &uacute;nica (SOLID).</li>
        </ul>
    </li>
</ul>

<h3>3. Gu&iacute;as de estilo</h3>
<ul>
    <li><strong>Lenguaje:</strong> C# est&aacute;ndar.</li>
    <li><strong>Nomenclatura:</strong>
        <ul>
            <li><code>PascalCase</code> para nombres de Clases, M&eacute;todos e Interfaces (ej. <code>GameManager</code>, <code>TakeDamage()</code>).</li>
            <li><code>camelCase</code> para variables locales y par&aacute;metros (ej. <code>currentHealth</code>, <code>damageAmount</code>).</li>
            <li><code>_camelCase</code> para campos privados de la clase.</li>
        </ul>
    </li>
    <li><strong>Estructuras:</strong> Uso de <code>{}</code> siempre, incluso en <em>if</em> de una sola l&iacute;nea. Preferencia por mantener m&eacute;todos cortos y modulares.</li>
    <li><strong>Variables:</strong> Inicializar todos los objetos y colecciones. Exponer a Inspector mediante <code>[SerializeField]</code> y mantener las variables estrictamente privadas.</li>
</ul>

<h3>4. Librer&iacute;as externas</h3>
<ul>
    <li>Se utilizar&aacute;n &uacute;nicamente las librer&iacute;as nativas del motor y paquetes est&aacute;ndar de f&iacute;sicas y UI.</li>
    <li>Se evaluar&aacute; la integraci&oacute;n de <em>DOTween</em> para la interpolaci&oacute;n de animaciones de UI (como la rotaci&oacute;n de la m&aacute;quina tragaperras o la aparici&oacute;n de da&ntilde;o).</li>
</ul>

<h3>5. Organizaci&oacute;n de c&oacute;digo (UML)</h3>
<p>La arquitectura se estructurar&aacute; en sistemas aislados que se comunican por eventos (<em>callbacks</em> o UnityEvents):</p>
<ul>
    <li><strong><code>RunManager</code></strong>: Controla el flujo global (Men&uacute; -&gt; Arena -&gt; Tienda -&gt; Muerte).</li>
    <li><strong><code>PlayerStats</code></strong>: Contenedor centralizado de datos (Da&ntilde;o, Cadencia, Vida).</li>
    <li><strong><code>WeaponSystem</code></strong>: Lee de <code>PlayerStats</code> y automatiza el disparo hacia los objetivos proporcionados por un detector de proximidad.</li>
    <li><strong><code>SlotSystem</code></strong>: Gestiona &uacute;nicamente la generaci&oacute;n matem&aacute;tica de tiradas y la recarga.</li>
    <li><strong><code>SymbolSystem</code></strong>: Se suscribe a los resultados del <code>SlotSystem</code> e invoca los efectos configurados en sus respectivos <em>ScriptableObjects</em>.</li>
    <li><strong><code>WaveManager</code> / <code>EnemySystem</code></strong>: Gestores de <em>spawns</em> y comportamientos de IA.</li>
</ul>

<h3>6. Pol&iacute;tica de ramas (git)</h3>
<p>Se aplicar&aacute; un flujo de trabajo <em>Feature Branch Workflow</em>:</p>
<ul>
    <li><strong><code>main</code></strong>: Contiene &uacute;nicamente c&oacute;digo estable y testeado, correspondiente a versiones entregables.</li>
    <li><strong><code>develop</code></strong>: Rama de integraci&oacute;n principal donde se unifican las caracter&iacute;sticas terminadas.</li>
    <li><strong>Ramas de funcionalidad (<code>feature/nombre-de-feature</code>)</strong>: Cada sistema nuevo (ej. <code>feature/slot-system</code>, <code>feature/basic-enemies</code>) se desarrolla en su propia rama saliendo de <code>develop</code> y se reintegra mediante <em>Pull Requests</em> / <em>Merge Commits</em>.</li>
</ul>

<h3>7. Presupuesto de performance</h3>
<ul>
    <li><strong>Framerate:</strong> 60 FPS estables.</li>
    <li><strong>Memoria:</strong> Mantener una asignaci&oacute;n de memoria controlada mediante el <em>Garbage Collector</em>, usando colecciones pre-dimensionadas y <em>Object Pooling</em> para evitar picos de recolecci&oacute;n de basura durante las oleadas.</li>
</ul>

<h3>8. M&eacute;todo de entrega de builds</h3>
<ul>
    <li>Las <em>builds</em> se compilar&aacute;n al cierre de cada hito importante de las fases de desarrollo.</li>
    <li>Se empaquetar&aacute;n en formato <code>.zip</code> e incluir&aacute;n un archivo <em>Readme</em> con los controles. Las entregas se subir&aacute;n a una plataforma de distribuci&oacute;n interna o repositorio designado para evaluaci&oacute;n docente.</li>
</ul>

<h3>9. Versionado</h3>
<ul>
    <li><strong>v0.1:</strong> Integraci&oacute;n de movimiento, c&aacute;mara y da&ntilde;o b&aacute;sico.</li>
    <li><strong>v0.3:</strong> Integraci&oacute;n del sistema de estad&iacute;sticas y <em>WeaponSystem</em> b&aacute;sico.</li>
    <li><strong>v0.6:</strong> Integraci&oacute;n completa de la Slot, S&iacute;mbolos y Oleadas.</li>
    <li><strong>v1.0:</strong> Versi&oacute;n candidata final (<em>Vertical Slice</em>) con Tienda, Pasivas, balanceo y men&uacute; operativo.</li>
</ul>

<h3>10. Plataforma y requisitos</h3>
<ul>
    <li><strong>Plataforma objetivo:</strong> PC (Windows).</li>
    <li><strong>Controles requeridos:</strong> Teclado y rat&oacute;n (con soporte base opcional para <em>Gamepad</em> gen&eacute;rico).</li>
    <li><strong>Hardware:</strong> Dise&ntilde;ado para funcionar de manera holgada en equipos de gama baja-media.</li>
</ul>

<h3>11. Elecci&oacute;n de engine</h3>
<ul>
    <li><strong>Motor:</strong> Unity Engine.</li>
    <li><strong>Motivo:</strong> Facilidad para iterar interfaces gr&aacute;ficas, robusto soporte de f&iacute;sicas 2D/3D (seg&uacute;n la perspectiva elegida) y la ventaja de usar <em>ScriptableObjects</em> para centralizar las inmensas bases de datos necesarias para las estad&iacute;sticas de los s&iacute;mbolos, armas y pasivas.</li>
</ul>

<h3>12. Secciones espec&iacute;ficas del proyecto</h3>
<ul>
    <li><strong>Uso de Data Assets (Scriptable Objects):</strong> Gran parte de la carga t&eacute;cnica reside en que ni las armas, ni los s&iacute;mbolos, ni las pasivas tendr&aacute;n c&oacute;digo <em>hardcodeado</em>. Todo operar&aacute; bajo clases base de datos (<code>SymbolData</code>, <code>WeaponData</code>, <code>PassiveData</code>) que permitir&aacute;n configurar el da&ntilde;o base, la estad&iacute;stica a escalar, la categor&iacute;a y el nivel directamente desde el Inspector, evitando que el c&oacute;digo se rompa al balancear el juego.</li>
</ul>

<hr>

<h2 id="bibliografia-y-referencias">Bibliograf&iacute;a y referencias</h2>
<p>Blobfish. (2022). <em>Brotato</em> [Videojuego]. Blobfish. Recuperado de https://store.steampowered.com/app/1942280/Brotato/ (Inspiraci&oacute;n para bucle jugable, oleadas y auto-ataque).</p>
<p>ChumiGames (2024). <em>Derrota bosses, pero tus armas est&aacute;n en una tragaperras | Slots &amp; Daggers Gameplay Espa&ntilde;ol</em> [Archivo de v&iacute;deo]. Recuperado como inspiraci&oacute;n para las mec&aacute;nicas de itemizaci&oacute;n mediante tragaperras y simbolog&iacute;a de habilidades.</p>