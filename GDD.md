<h1>GDD (Game Design Document)</h1>

<h3>1. Overview del Juego</h3>
<p>En <em>Slots &amp; Potatoes</em>, el jugador se enfrenta a incontables hordas de enemigos en arenas cerradas. Antes de lanzarse al combate, personaliza su estilo de juego seleccionando pasivas y los s&iacute;mbolos que alimentar&aacute;n su tragaperras. Una vez en la arena, el armamento dispara autom&aacute;ticamente, por lo que el jugador debe concentrarse en el posicionamiento, en recoger las monedas que dejan los enemigos ca&iacute;dos y en decidir el momento &oacute;ptimo para activar los s&iacute;mbolos generados por la tragaperras que se carga pasivamente con el tiempo. Al finalizar la oleada, se invierten los recursos en una tienda semi-aleatoria para escalar en poder.</p>

<h3>2. Project pillars</h3>
<ul>
    <li><strong>Sinergia Evolutiva:</strong> Las <em>builds</em> no son est&aacute;ticas. El jugador debe pivotar constantemente su estrategia dependiendo de las armas que ofrezca la tienda y los s&iacute;mbolos que haya equipado, descartando habilidades tempranas por otras orientadas al <em>lategame</em>.</li>
    <li><strong>Acci&oacute;n Directa y Lectura Clara:</strong> Dado el caos visual de la arena, los efectos de los s&iacute;mbolos y armas deben fundamentarse en una repetici&oacute;n constante pero legible, evitando mec&aacute;nicas excesivamente complejas que saturen la pantalla.</li>
    <li><strong>Crecimiento Basado en Riesgo:</strong> Elegir construcciones (<em>builds</em>) centradas en <em>Jackpots</em> o en armas de corto alcance recompensa enormemente al jugador asumiendo un alto riesgo posicional.</li>
</ul>

<h3>3. Estad&iacute;sticas y Econom&iacute;a</h3>
<p>El juego se apoya en un robusto sistema de atributos que define la especializaci&oacute;n del personaje:</p>
<ul>
    <li><strong>Estad&iacute;sticas Ofensivas:</strong> <em>Da&ntilde;o</em> (poder general), <em>Cadencia</em> (frecuencia de impactos) y <em>Cr&iacute;tico</em> (picos de da&ntilde;o explosivo).</li>
    <li><strong>Estad&iacute;sticas Defensivas y Utilidad:</strong> <em>Reducci&oacute;n de Da&ntilde;o</em> (resiliencia para <em>builds</em> a mel&eacute;), <em>Regeneraci&oacute;n</em>, <em>Vida M&aacute;xima</em>, <em>Velocidad de Movimiento</em> (vital para el control del espacio) y <em>Velocidad de Carga</em> (determina la frecuencia de las tiradas de la slot).</li>
    <li><strong>Divisas:</strong>
        <ul>
            <li><em>Monedas:</em> Obtenidas en combate, se gastan en la tienda entre oleadas para comprar y mejorar s&iacute;mbolos y armas.</li>
            <li><em>Vales de oleada:</em> Recompensas por sobrevivir, empleadas para comprar pasivas estructurales o aumentar la capacidad de equipamiento.</li>
        </ul>
    </li>
</ul>

<h3>4. Sistemas de Combate (Armas y Slot)</h3>
<ul>
    <li><strong>Armas:</strong> Son m&oacute;dulos de disparo autom&aacute;tico. El fusil de asalto es ideal para ataques sostenidos, el boomerang premia la aglomeraci&oacute;n de enemigos, y el cuerpo a cuerpo (barridos) recompensa jugar cerca del peligro. Escalan con las estad&iacute;sticas base y mejoran su porcentaje de escalado al subir de nivel.</li>
    <li><strong>La M&aacute;quina Tragaperras:</strong> Se carga progresivamente por tiempo. Al llenarse, rueda sola generando s&iacute;mbolos. Los s&iacute;mbolos pasivos aplican su efecto de inmediato, mientras que los activos quedan a la espera del <em>input</em> del jugador. Si la slot se llena mientras hay s&iacute;mbolos pendientes, entra en "sobrecarga", acumulando la carga para una siguiente tirada.</li>
</ul>

<h3>5. S&iacute;mbolos y Pasivas</h3>
<ul>
    <li><strong>Tipos de S&iacute;mbolos:</strong> 
        <ul>
            <li><em>De Estad&iacute;sticas:</em> Mejoras planas y acumulables.</li>
            <li><em>Frecuentes/Activos:</em> Efectos menores pero muy repetibles (escudos breves, curas, empujes).</li>
            <li><em>De Conversi&oacute;n:</em> Alteran el estilo de juego (ej. transforman curaci&oacute;n en da&ntilde;o adicional).</li>
            <li><em>De Slot:</em> Rarísimos, alteran a la m&aacute;quina en s&iacute; (guardar s&iacute;mbolos, duplicarlos).</li>
        </ul>
    </li>
    <li><strong>El Jackpot:</strong> Alinear tres s&iacute;mbolos id&eacute;nticos en un giro desencadena una versi&oacute;n mejorada de su efecto, m&aacute;s potente o duradera.</li>
    <li><strong>Pasivas:</strong> A diferencia de los s&iacute;mbolos iterativos, las pasivas producen cambios permanentes en las reglas de la <em>run</em> desde que se adquieren (ej. agregar un cuarto carrete a la tragaperras, o recoger el bot&iacute;n magn&eacute;ticamente).</li>
</ul>

<h3>6. Enemigos y Progresi&oacute;n de Oleadas</h3>
<p>Las oleadas aumentan su dificultad escalando la vida y da&ntilde;o enemigo, adem&aacute;s del <em>spawn rate</em> (frecuencia de aparici&oacute;n). Los arquetipos var&iacute;an desde el enemigo b&aacute;sico y las hordas perseguidoras, hasta los <em>Escupidores</em> de proyectiles circulares y <em>Corredores</em> que realizan ataques en l&iacute;nea recta tras marcar un &aacute;rea. Cada 5 rondas, la partida presenta un evento especial o jefe que funciona como <em>hardgate</em>.</p>