<h1>TDD (Technical Design Document)</h1>



<h3>1. Objetivos T&eacute;cnicos y Arquitect&oacute;nicos</h3>

<p>El prop&oacute;sito principal del pipeline t&eacute;cnico no es programar un c&oacute;digo r&iacute;gido, sino llegar r&aacute;pido a una <em>Vertical Slice</em> fiel al dise&ntilde;o[cite: 85]. Esto se logra desacoplando por completo el contenido duro (estad&iacute;sticas de armas, valores de s&iacute;mbolos) de la l&oacute;gica de programaci&oacute;n[cite: 85]. Todo el contenido deber&aacute; vivir en datos configurables mediante <code>ScriptableObjects</code> o <em>Data Assets</em>, previniendo que a&ntilde;adir o modificar s&iacute;mbolos exija tocar los <em>scripts</em> base constantemente[cite: 85, 88].</p>



<h3>2. Organizaci&oacute;n de Sistemas y Responsabilidad &Uacute;nica (SOLID)</h3>

<p>El juego se estructurar&aacute; mediante gestores independientes que asumen una sola responsabilidad[cite: 85, 88]:</p>

<ul>

    <li><strong><code>GameManager / RunManager</code>:</strong> El orquestador de estado. Controla los estados generales de la partida (men&uacute;, run, tienda, pausa y fin) sin contener l&oacute;gica de combate[cite: 85, 88].</li>

    <li><strong><code>PlayerStats</code>:</strong> Contenedor central. Guarda los stats del jugador (vida, da&ntilde;o, cadencia) y permite modificaciones. Funciona como punto &uacute;nico de consulta para armas y s&iacute;mbolos[cite: 85, 88].</li>

    <li><strong><code>WeaponSystem</code>:</strong> Administra el arma equipada, su disparo autom&aacute;tico, su escalado y su mejora de nivel[cite: 85, 89].</li>

    <li><strong><code>SlotSystem</code>:</strong> Controla la carga, tirada, activaci&oacute;n y sobrecarga. Su trabajo es transformar el combate en tiradas. No debe conocer la l&oacute;gica de cada s&iacute;mbolo[cite: 85, 86, 89].</li>

    <li><strong><code>SymbolSystem</code>:</strong> Resuelve los s&iacute;mbolos obtenidos, aplica sus efectos base, mejoras y maneja el comportamiento del <em>Jackpot</em>[cite: 85, 89].</li>

    <li><strong>M&oacute;dulos Perif&eacute;ricos:</strong> <code>WaveManager</code> (oleadas y transiciones), <code>ShopManager</code> (ofertas, refresco y compra) y <code>PassiveSystem</code> (aplicaci&oacute;n de modificadores de reglas)[cite: 85, 89].</li>

</ul>



<h3>3. Recomendaciones de Implementaci&oacute;n y Riesgos</h3>

<ul>

    <li><strong>Prevenci&oacute;n de Bloqueos:</strong> Para simplificar el desarrollo y no atascarse, se empezar&aacute; con un solo enemigo, un mapa y un disparo base[cite: 89]. No se implementar&aacute;n efectos complejos de jackpot o s&iacute;mbolos que modifiquen a otros s&iacute;mbolos al principio[cite: 89].</li>

    <li><strong>Comunicaci&oacute;n Desacoplada:</strong> La comunicaci&oacute;n entre sistemas (ej. UI, econom&iacute;a o combate) se ejecutar&aacute; mediante eventos o <em>callbacks</em>, no mediante referencias cruzadas innecesarias que rompan la arquitectura pronto[cite: 88].</li>

</ul> 

