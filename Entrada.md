<h1>Wiki del Proyecto: Slots & Potatoes</h1>

<h2>Secciones Generales</h2>

<h3>1. Título y Descripción Breve</h3>
<p><strong>Título:</strong> Slots & Potatoes[cite: 75].</p>
<p><strong>Descripción:</strong> Videojuego tipo roguelite de supervivencia por oleadas, donde el arsenal y las habilidades del personaje se gestionan a través de una mecánica central de máquina tragaperras (slot)[cite: 75].</p>

<h3>2. Sobre el proyecto</h3>
<ul>
    <li><strong>Objetivos:</strong> Desarrollar una demo funcional (vertical slice) para validar el bucle jugable que incluye un menú, selección de pasivas/símbolos, combate con oleadas, tienda y progresión mínima[cite: 69].</li>
    <li><strong>Scope:</strong> El alcance inicial prioriza un núcleo jugable con tres armas básicas, un conjunto reducido de símbolos (escudo, monedas, daño, estadística) y enemigos simples antes de escalar la complejidad de los sistemas[cite: 70, 71].</li>
    <li><strong>Referencias e Inspiración:</strong> 
        <ul>
            <li><em>Brotato:</em> Inspiración directa para la jugabilidad de supervivencia y arenas[cite: 91].</li>
            <li><em>Slots & Daggers:</em> Referencia principal para las mecánicas de itemización mediante tragaperras[cite: 91].</li>
            <li><em>Clover Pit:</em> Referencia para la integración del menú de selección y equipamiento de pasivas[cite: 85].</li>
        </ul>
    </li>
</ul>

<hr>

<h1>GDD: Game Design Document</h1>

<h2>1. Overview</h2>
<p>Slots & Potatoes se plantea como un juego dinámico de acción en el que el jugador se enfrenta a hordas de enemigos en arenas cerradas. La innovación principal radica en sustituir la recolección tradicional de objetos por una tragaperras (slot) que gira y otorga efectos, estadísticas temporales o habilidades en medio del combate[cite: 75, 76]. Se busca que el progreso se base en la adaptación y la correcta construcción de combinaciones (builds) entre oleadas[cite: 91].</p>

<h2>2. Project pillars</h2>
<ul>
    <li><strong>Evolución dinámica de Builds:</strong> Las builds no deben ser estáticas; se fomenta que el jugador deba replantear sus estrategias y combinaciones a medida que avanza la partida hacia el <em>lategame</em>[cite: 91, 92].</li>
    <li><strong>Claridad Visual y Repetición:</strong> Los efectos de los símbolos deben basarse en resultados claros, frecuentes y fáciles de leer durante la acción, evitando efectos excesivamente complejos en una sola activación[cite: 82].</li>
    <li><strong>Sinergia entre Sistemas:</strong> Las armas base (fusil, boomerang, cuerpo a cuerpo) y la tragaperras deben retroalimentarse para potenciar estilos de juego únicos definidos por las estadísticas[cite: 81].</li>
</ul>

<h2>3. Project flow</h2>
<p>El flujo del juego se define por el siguiente ciclo (bucle jugable)[cite: 75]:</p>
<ol>
    <li><strong>Menú Principal:</strong> Selección de símbolos y pasivas iniciales[cite: 75].</li>
    <li><strong>Gameplay (Oleada):</strong> Supervivencia temporal frente a hordas secuenciadas. Se obtiene carga para la slot y se recolectan monedas de los enemigos eliminados[cite: 75, 76].</li>
    <li><strong>Transición:</strong> Al finalizar la oleada, se otorga un vale de oleada y se transiciona a la tienda[cite: 76].</li>
    <li><strong>Tienda:</strong> Compra de nuevos símbolos o mejoras (con monedas) y adquisición de pasivas o capacidad máxima (con vales)[cite: 76].</li>
    <li>El ciclo se repite con un incremento progresivo de dificultad[cite: 90].</li>
</ol>

<h2>4. Features y sistemas</h2>

<h3>4.1 Sistema de Slot (Tragaperras)</h3>
<ul>
    <li><strong>Descripción y Reglas:</strong> La slot se carga de forma pasiva a lo largo del tiempo o mediante daño (según pasivas). Al llenarse, rueda automáticamente[cite: 76, 77].</li>
    <li><strong>Activación:</strong> Los aumentos de estadística se aplican instantáneamente; los símbolos activos quedan pendientes de un <em>input</em> del jugador. La máquina puede entrar en "sobrecarga" para almacenar otra tirada si hay símbolos sin activar[cite: 77].</li>
    <li><strong>Jackpot:</strong> Si aparecen tres símbolos iguales, se genera una versión potenciada y más eficiente del efecto[cite: 77, 84].</li>
</ul>

<h3>4.2 Arsenal y Estadísticas</h3>
<ul>
    <li><strong>Estadísticas Base:</strong> Daño, Cadencia, Crítico, Reducción de daño, Regeneración, Velocidad de movimiento, Vida máxima y Velocidad de carga.</li>
    <li><strong>Armas:</strong> Atacan automáticamente al objetivo más cercano. Existen perfiles diferenciados: Fusil de asalto (proyectiles), Boomerang (daño de área y rebote) y Cuerpo a cuerpo (barridos). Escalan según el nivel y las estadísticas activas[cite: 81].</li>
</ul>

<h3>4.3 Símbolos y Pasivas</h3>
<ul>
    <li><strong>Símbolos:</strong> Elementos equipables que caen en la slot. Se dividen en: Estadísticas, Efecto frecuente/Activos, Conversión y Símbolos de slot (que alteran la máquina misma)[cite: 83, 84].</li>
    <li><strong>Pasivas (Modificadores de Mecánica):</strong> Mejoras estructurales y permanentes compradas con vales. Alteran reglas profundas (ej. disparo doble, añadir una ruleta extra, drops en área)[cite: 85, 86, 87].</li>
</ul>

<h3>4.4 Enemigos y Eventos</h3>
<ul>
    <li><strong>Enemigos:</strong> Se incluyen varios arquetipos: Básico, Perseguidores (hordas), Escupidores (ataque a distancia), Escupidores de anillas y Corredores (dashes)[cite: 89].</li>
    <li><strong>Oleadas:</strong> Cada 5 oleadas se introduce un evento especial o jefe como <em>hardgate</em> para poner a prueba la build del usuario[cite: 90].</li>
</ul>

<h2>5. Tutorialización + Accesibilidad</h2>
<ul>
    <li>Se introducirán los símbolos progresivamente (bloqueados al inicio) para que el jugador comprenda la lógica base antes de tener acceso a combinaciones complejas[cite: 88].</li>
    <li>A nivel de interfaz, se incluirá retroalimentación visual clara, como temporizadores en pantalla para los efectos temporales (ej. modo berserk), facilitando la lectura del estado del personaje[cite: 92].</li>
</ul>

<h2>6. Objetivos usuario</h2>
<ul>
    <li>El objetivo principal del jugador durante el combate es <strong>sobrevivir</strong> el tiempo estipulado de la oleada; eliminar enemigos no es un requisito de victoria, sino un medio para conseguir recursos y evitar ser abrumado[cite: 75].</li>
    <li>A largo plazo, el objetivo es escalar matemáticamente los efectos de la tragaperras y construir combinaciones sinérgicas para superar los eventos de jefes de cada 5 rondas[cite: 90, 91].</li>
</ul>

<h2>7. Controles</h2>
<p>El esquema de controles se diseña para ser minimalista, favoreciendo el posicionamiento estratégico. Las armas atacan de forma automática[cite: 81]. El jugador se centrará en el movimiento (desplazamiento por la arena) y en pulsar un botón específico (input) para activar los efectos de los símbolos activos que queden almacenados en la slot[cite: 77].</p>

<hr>

<h1>TDD: Technical Design Document</h1>

<h2>1. Objetivos técnicos</h2>
<ul>
    <li>Alcanzar rápidamente una <em>vertical slice</em> funcional y fiel al GDD para validar el núcleo jugable, reduciendo el riesgo de refactorizaciones futuras[cite: 69].</li>
    <li>Desacoplar el contenido (estadísticas, comportamiento de símbolos) de la base de código dura, basando la arquitectura de los ítems en datos (Data-driven design)[cite: 69, 72].</li>
</ul>

<h2>2. Riesgos técnicos</h2>
<ul>
    <li><strong>Rendimiento:</strong> La aparición masiva de entidades enemigas simultáneas puede afectar a los <em>frames</em>. Se establecerá un límite de enemigos activos por ronda[cite: 90].</li>
    <li><strong>Acoplamiento:</strong> Dado el número de sistemas simultáneos (slot, armas, enemigos, economía), el riesgo de crear clases monolíticas es alto. Se atajará delegando responsabilidades estrictas a sistemas aislados[cite: 72].</li>
</ul>

<h2>3. Guías de estilo</h2>
<p>Se aplicarán los principios SOLID, manteniendo una única responsabilidad por clase. Las dependencias apuntarán siempre hacia interfaces o datos y no hacia implementaciones concretas. La comunicación entre módulos se realizará exclusivamente mediante eventos o <em>callbacks</em> para evitar referencias cruzadas innecesarias[cite: 72].</p>

<h2>4. Librerías externas</h2>
<p><em>(Sección reservada para documentar librerías de terceros, por ejemplo, frameworks de UI, herramientas de analíticas o bibliotecas de físicas a medida que se defina la producción).</em></p>

<h2>5. Organización de código (Arquitectura y Sistemas)</h2>
<p>La estructura del código se dividirá en módulos independientes que actuarán como gestores (Managers)[cite: 69]:</p>
<ul>
    <li><strong>GameManager / RunManager:</strong> Control del estado global (menú, tienda, pausa, fin) sin intervenir en la lógica de combate[cite: 72].</li>
    <li><strong>WaveManager:</strong> Secuenciación de oleadas y transición a la tienda[cite: 69].</li>
    <li><strong>PlayerStats:</strong> Punto único de consulta para estadísticas base y modificadores[cite: 72].</li>
    <li><strong>WeaponSystem:</strong> Gestión del disparo, escalado y dependencias a estadísticas[cite: 73].</li>
    <li><strong>SlotSystem:</strong> Control de carga, generación de tiradas, activación y sobrecarga, desconectado de qué hace cada símbolo en particular[cite: 70, 73].</li>
    <li><strong>SymbolSystem:</strong> Resolución matemática y lógica de los efectos y jackpots[cite: 73].</li>
    <li><strong>EnemySystem:</strong> Gestión básica de vida, daño y recompensas[cite: 73].</li>
    <li><strong>ShopSystem y PassiveSystem:</strong> Gestión de compras e inyección de reglas permanentes de la partida[cite: 73].</li>
</ul>

<h2>6. Política de ramas (Git)</h2>
<p><em>(Se establecerá flujo de ramas basado en GitFlow o Trunk-based development para separar ramas de experimentación de features de las ramas de desarrollo y Master/Main).</em></p>

<h2>7. Presupuesto de performance</h2>
<p><em>(Se establecerá un máximo de polígonos, límite de draw calls y techo de instanciación de entidades/proyectiles para garantizar una correcta ejecución del límite de enemigos por oleada[cite: 90]).</em></p>

<h2>8. Método de entrega de builds</h2>
<p><em>(Sección reservada para indicar el uso de integración continua o métodos de despliegue en plataformas para testeos de la demo funcional).</em></p>

<h2>9. Versionado</h2>
<p><em>(Se definirán aquí los saltos de versión (v0.1, v0.2, etc.) vinculados al cumplimiento de las fases de desarrollo del pipeline técnico).</em></p>

<h2>10. Plataforma y requisitos</h2>
<p>Se orientará inicialmente al desarrollo para PC, siendo una demo controlada, aunque escalable a móviles y consolas debido a su minimalismo en inputs[cite: 75, 81].</p>

<h2>11. Elección de engine</h2>
<p>Se utilizará <strong>Unity</strong> (inferido por el uso arquitectónico explícito de <code>ScriptableObjects</code> en la planificación de datos de mejoras, símbolos y contenido modular[cite: 69, 72]).</p>

<h2>12. Pipeline de Producción (Secciones específicas)</h2>
<p>El desarrollo técnico se planifica en las siguientes fases secuenciales para evitar construir sobre bases inestables[cite: 74]:</p>
<ol>
    <li><strong>Fase 1: Base jugable.</strong> Esqueleto del juego (movimiento, vida, daño básico, spawn)[cite: 69].</li>
    <li><strong>Fase 2: Sistema de estadísticas.</strong> Lectura e implementación de los modificadores de PlayerStats aplicados en datos[cite: 70].</li>
    <li><strong>Fase 3: Armas.</strong> Armado de comportamiento base y escalados[cite: 70].</li>
    <li><strong>Fase 4: Slot funcional.</strong> Máquina básica aislada (sin depender del sistema de símbolos aún)[cite: 70].</li>
    <li><strong>Fase 5: Símbolos (Data-driven).</strong> ScriptableObjects para efectos, niveles y jackpots iniciales[cite: 71].</li>
    <li><strong>Fase 6 y 7: Oleadas, Tienda y Pasivas.</strong> Ciclo completo de final de ronda, economía y alteración de reglas[cite: 71].</li>
    <li><strong>Fase 8: Progresión.</strong> Persistencia y desbloqueos para la versión demo[cite: 72].</li>
</ol>