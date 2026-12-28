# LA HORA DE LOS FAROLES

### Wargame de escaramuzas nocturnas — Manual núcleo v1.1

> Integra el movimiento por elementos, «la ciudad se revela», el disparo por cartas sin marcadores sobre figuras y las decisiones de Ithmn del 25 de diciembre de 2026, validadas por simulación (ver §15). Listo para lanzar y probar en mesa.

*Partidas rápidas, vistosas y de escenas memorables. Dos bandas se disputan una ciudad que no existe hasta que la pisan: la mesa empieza casi vacía, cada banda despliega en su barrio y los elementos van apareciendo según avanzan o según la luz revela la niebla. No se mide ninguna distancia. El daño no mata de golpe, te desaloja: solo muere quien se queda sin terreno al que retroceder. Y el reloj corre: el Gremio quiere resolver en la oscuridad; la Guardia, aguantar hasta el amanecer.*

**Jugadores:** 2 · **Duración:** 30-60 minutos · **Mesa:** 60-90 cm por lado · **Miniaturas:** 5-7 unidades por bando

La partida tiene dos fases que emergen solas: primero **cautela**, construyendo el mapa; después, cuando los barrios se tocan, una fase **frenética** de cadenas acrobáticas sobre los tejados que vosotros mismos habéis colocado. Al final de la cuarta ronda **amanece de golpe** y se juega una ronda final con todo iluminado: ya no hay donde esconderse.

---

## 1. Componentes y preparación

Cada jugador necesita:

- Su **banda** de miniaturas (ver §11), algunas en grupos de 2 o 3 figuras iguales.
- Su **reserva de elementos**: las piezas, losetas o cartas de escenografía que ha elegido llevar a la mesa (ver §3 y §11). La reserva es parte de su lista, como la banda.
- Dados de seis caras (d6), unos 6 por jugador.

Comunes a la mesa:

- Una **baraja de póker compartida**.
- Sin fichas sobre las figuras: el disparo se resuelve con cartas (§8), Expuesto se recuerda girando la miniatura de espaldas y activada girando la peana 180°. Solo hacen falta, si se quiere, fichas de luz y de puntos de victoria.
- Miniaturas o fichas de farol para las fuentes de luz.
- Elementos pequeños sueltos: barriles, cajas, vallas y similares (ver §2).

Ya no hacen falta fichas de apoyo ni cuadrícula impresa: desaparecen los puntos de apoyo marcados de la v1.

## 2. La mesa: elementos, cuadrícula imaginada y niebla

La **cuadrícula es imaginada y no estricta**: solo sirve de referencia para el tamaño estándar de un elemento (en mesa de 60 cm, un elemento ocupa más o menos una sexta parte del lado; en mesa de 90 cm, una octava). Los elementos se colocan libremente, sin encajar en casillas. Lo que manda no es la casilla, es el **elemento**.

La mesa se divide en zonas:

- **Zona revelada:** hay elementos colocados; se puede estar y moverse en ellos.
- **Zona de niebla:** bloques claros definidos por la misión, sin elementos. No se puede estar en la niebla ni moverse por ella. Solo deja de ser niebla al revelarse (§3). La niebla **bloquea la información, no el disparo**: no sabes qué hay al otro lado, pero si un objetivo está iluminado, lo ves brillar en la niebla y puedes dispararle —con precio (§8)—.

### Características de un elemento

Cada elemento se declara con **cuatro datos y solo cuatro** al colocarlo:

1. **Huella:** tamaño en elementos estándar (1×1, 2×1, 2×2…). Un elemento grande es un solo elemento: moverse dentro de él sigue las reglas de reposicionarse (§6).
2. **Niveles:** qué alturas tiene. **0** = suelo/calle, **1** = tejado bajo o balcón, **2** = tejado alto o torre. Un elemento puede tener varios (casa con balcón: 0, 1 y 2). Si tiene el nivel, se puede estar en él y subir o bajar a él; no se declaran escaleras ni puertas.
3. **Cobertura:** sí o no **por nivel**. Tejado con parapeto = cobertura; tejado pelado = no.
4. **Luz:** si un farol encendido lo ilumina, el elemento está **iluminado**; si no, en **oscuridad**. La luz es del elemento, no de la figura.

Nada más: ni material, ni puertas, ni tipo de terreno. La **calle vacía** también es un elemento: nivel 0, sin cobertura, huella 1×1 salvo que se declare mayor.

### Capacidad

Cada elemento admite un número máximo de unidades **por nivel**, igual a su huella en elementos estándar × 2:

- Elemento 1×1: **2 unidades** por nivel.
- Elemento 2×1: **4 unidades** por nivel.
- Calle 1×1: **3 unidades** (es abierta).

Las unidades de varias figuras cuentan como **una** unidad. Si un elemento/nivel está lleno, no se puede entrar. El espacio es un recurso: bloquear una salida es una jugada, y rodear se lee en la mesa.

### Elementos pequeños

**Barriles, cajas, vallas** y similares —carreta, tenderete, escombros, pozo, farola suelta— son **elementos menores**: no son elementos de pleno derecho, son mobiliario que se coloca **dentro de un elemento** (normalmente en su nivel 0, o en una calle).

- Un elemento menor da **cobertura a 1 unidad** que se reposicione tras él en ese elemento y nivel. Esa unidad cuenta como en cobertura aunque el nivel no la tenga.
- No tiene niveles propios ni ocupa capacidad del elemento. Máximo **2 elementos menores por elemento**.
- Se coloca al revelar el elemento que lo contiene —puedes añadir 1 menor de tu reserva gratis al revelar— o con una acción de Interactuar en tu elemento si llevas menores en reserva.
- **Derribar:** con Interactuar en su elemento, una unidad puede derribar un elemento menor (valla volcada, barriles rodando): se retira de la mesa. Las cajas y el pozo no se derriban.
- **Empujar:** con 1 PA, una unidad en el elemento puede empujar un menor a otro punto del mismo elemento (o a un elemento vecino en nivel 0), cambiando a quién da cobertura. No se puede empujar un menor ocupado como cobertura por un enemigo sin trabarse con él.
- **Subirse:** reposicionarse sobre cajas o barriles da cobertura alta sin ganar un nivel: cuentas en cobertura y puedes disparar por encima de menores y vallas, pero quedas en luz a efectos de disparo si el elemento está iluminado —se te ve de lejos—.
- **Prender fuego:** con Interactuar, si hay un farol encendido en el elemento o uno vecino, un tenderete o unos escombros arden hasta el final de la ronda: el elemento cuenta como iluminado y todas las unidades en él quedan Expuestas. Al final de la ronda el menor se retira.
- Una **farola suelta** es un menor especial: es un farol (§2, luz) que se coloca dentro de un elemento y puede encenderse, apagarse o derribarse como cualquier menor.

Los menores no rompen nada: no bloquean el movimiento en línea recta entre elementos, no cuentan para capacidad y solo dan cobertura a quien se pega a ellos. Son la forma barata de convertir una calle pelada en una posición.

### Luz y faroles comunes

- Un **farol** encendido ilumina su propio elemento y todos los elementos **vecinos** ya revelados —los que están razonablemente pegados a él, en cualquier dirección—. Si un elemento grande es vecino, queda iluminado entero.
- **Los faroles son comunes una vez puestos en mesa:** la luz beneficia a quien esté en ella, sea quien sea, también si te iluminó el rival. El precio ya lo pagas siendo visible.
- Encender, apagar o romper un farol es una acción de Interactuar (§6) desde su elemento o uno vecino. La luz cambia al instante; las cartas de disparo ya puestas junto a un elemento se quedan (§8).
- Una unidad en elemento iluminado está **en luz**; en cualquier otro, **en oscuridad**. Solo se puede disparar a unidades en luz o Expuestas (§7, §8).
- Empezar la activación en luz permite **repetir un dado de acción** fallado: ves lo que haces. A cambio, eres un blanco.

## 3. La ciudad se revela

La mesa empieza casi vacía. La **misión define cuántos elementos empiezan colocados y dónde** —el objetivo central, una plaza, un puente, los barrios iniciales— y el resto es niebla en bloques claros. Cada banda despliega en su barrio: su elemento inicial y los de alrededor ya colocados según diga la misión.

### La reserva es parte de tu lista

Cada banda **elige qué elementos lleva a la mesa**, igual que elige su doctrina. La reserva se construye con un marco sencillo:

- **10 puntos de reserva.** Elemento 1×1 = 1 punto; elemento 2×1 o con nivel 2 = 2 puntos; farol = 1 punto; elemento menor = 0 puntos, máximo 4 menores.
- La lista de elementos disponibles es **cerrada por banda** (§11): la Guardia trae elementos altos con cobertura y faroles; el Gremio, callejones, tejados bajos y recovecos. Cada banda tiene una **reserva por defecto lista para jugar**; personalizarla es cambiar elementos dentro del marco y de su lista.
- La reserva es **visible**: el rival ve qué traes, aunque no sepa dónde lo pondrás. Construir es un puzzle abierto.

Cuando se te acaba la reserva, solo puedes revelar **calle pelada** (nivel 0, sin cobertura). Gestionar la reserva es gestionar el final de la partida: gastar tus mejores tejados pronto construye tu camino, pero también el del rival.

Lo revelado es **permanente y común**: una vez colocado, el elemento es de la mesa, no de quien lo colocó. Construir un puente de tejados hacia el rival también es construirle su puente hacia ti.

### Revelar al avanzar

Cuando una unidad quiere moverse hacia la niebla, el jugador que mueve **elige un elemento de su reserva y lo coloca** en esa zona, declarando huella, niveles y cobertura, y entra en él por el punto más cercano. El coste es el PA del movimiento; revelar no cuesta PA extra. Al revelar puedes añadir 1 elemento menor de tu reserva dentro del elemento, gratis.

- Tú construyes tu camino: si quieres tejados, pones tejados; si quieres calle, calle.
- El elemento debe caber sin solaparse con elementos ya revelados y debe quedar **conectado** con la zona revelada: la ciudad crece pegada a sí misma o no crece.
- Todo elemento revelado debe ser **transitable** y no puede bloquear por completo el paso a un elemento ya revelado.

### Revelar al iluminar

Encender un farol revela la niebla vecina a los elementos que ilumina, pero **los elementos los coloca el rival**, eligiendo de su propia reserva (o calle pelada si no le queda o no quiere gastar). Iluminar da visión y ventaja de disparo, pero regala al otro el diseño de ese trozo de ciudad. Esa tensión es el corazón del juego: la Guardia quiere luz, pero cada luz construye la ciudad del Gremio. Apagar un farol no vuelve a ocultar nada: lo revelado es permanente.

### Convergencia: objetivo central y amanecer

Para que nadie se encierre en su barrio:

- El **objetivo transportable** principal está en la **niebla central** según la misión: para ganarlo hay que construir camino hasta él.
- **Amanecer de golpe:** la partida dura **4 rondas de noche** con revelado. Al final de la cuarta ronda amanece: **se revela e ilumina todo** lo que quede en niebla —los elementos los colocan los jugadores alternando, empezando por quien tenga menos puntos— y se juega una **ronda final con todo iluminado**. Ya no hay oscuridad donde esconderse: solo objetivos y duelos.
- La asimetría contra el tiempo es intencionada: el **Gremio es fuerte en la oscuridad** de las primeras rondas y quiere resolver pronto; la **Guardia es fuerte a la luz** y quiere aguantar hasta el amanecer, cuando su ventaja es total. Quien lleve el objetivo al amanecer tendrá que defenderlo a plena luz.

### Retirada a la niebla

Al pagar daño retrocediendo (§9), una unidad puede retirarse hacia la niebla revelando **calle pelada**, o gastando un elemento de la reserva de su jugador si quiere otra cosa. Huir a la niebla cuesta reserva o te deja en calle abierta. A la inversa, colocar un elemento para dejar a un enemigo sin retirada válida —acorralado contra la niebla— es legítimo: la niebla también rodea.

## 4. Perfiles

Cada unidad tiene cuatro valores y, a veces, rasgos. Cada valor hace una sola cosa:

| Valor | Rango | Función |
|---|---|---|
| **Impulso** | 2-5 | Máximo de dados de acción que puede tirar al activarse |
| **Puntería** | 0-2 | Calidad del disparo por cartas (§8): 1 suprime también con 7; 2 además hiere también con as |
| **Duelo** | 0-2 | Sustituciones extra en cuerpo a cuerpo |
| **Figuras** | 1-3 | Figuras del grupo; cada herida sin retirada retira una |

**Rasgos** frecuentes (reescritos en términos de elementos y niveles):

- *Luz propia:* siempre en luz, siempre repite dado, siempre se le puede disparar.
- *Trepadora:* su primer cambio de nivel de cada activación no cuesta PA.
- *Sigilosa:* en luz cuenta como en oscuridad si no se ha movido esta ronda.
- *Enciende/apaga luces a distancia:* Interactuar con un farol desde cualquier elemento iluminado o vecino a uno iluminado.
- *Pesada:* no puede hacer cadena acrobática (§6).

Las unidades de varias figuras van **en grupo, peana con peana**, ocupan el mismo elemento y nivel, y se activan como una sola unidad.

El **líder** de cada banda no es un superhombre: mientras siga en pie, su jugador tiene la mano máxima de cartas +1 y, una vez por ronda, puede descartar una carta para que una unidad aliada repita un dado de acción.

## 5. Preparación

1. Elegid misión (§12): define zonas de niebla, elementos iniciales ya colocados y dónde, y objetivos.
2. Cada jugador elige banda, **1 doctrina** y su **reserva de elementos** dentro del marco de §3 (o usa la reserva por defecto de §11).
3. Colocad los elementos iniciales de la misión. El resto queda en niebla.
4. Despliegue: cada banda en su barrio, sin línea de visión con la rival. La letalidad llega al entrar en la luz, no en la primera activación.
5. Barajad la baraja compartida. Cada jugador roba hasta su mano máxima: **3 cartas**, 4 si su líder está en pie.
6. Se decide quién activa primero; en rondas siguientes, alterna.

## 6. La ronda y la activación

Una partida dura **4 rondas de noche y 1 ronda final al amanecer**, salvo que la misión diga otra cosa. Cada ronda:

1. **Inicio de ronda.** Cada jugador roba cartas hasta su mano máxima. El jugador con menos unidades en mesa roba 1 carta extra.
2. **Activaciones alternas.** Un jugador activa una unidad que aún no se haya activado esta ronda; luego el otro. Si a un jugador no le quedan unidades por activar, el otro sigue. Una vez por ronda, el jugador con menos unidades puede **pasar** su activación.
3. **Final de ronda.** Se revelan las cartas de disparo puestas junto a los elementos (§8), se puntúan los objetivos (§10) y se barajan los descartes en la baraja.
4. **Al final de la ronda 4: amanece** (§3). Se revela e ilumina todo y se juega la ronda final.

### Activar una unidad: la apuesta

Al activar una unidad, elige cuántos dados tirar, de 1 hasta su Impulso. Cada dado que iguala o supera el objetivo da **1 punto de acción (PA)**:

| Dados | Objetivo | PA esperados |
|---|---|---|
| 1 | 2+ | 0,83 |
| 2 | 3+ | 1,33 |
| 3 | 4+ | 1,50 |
| 4 | 5+ | 1,33 |
| 5 | 6+ | 0,83 |

Tirar el máximo no es lo óptimo: 3 dados es el punto dulce, 2 es la opción segura y 4-5 es apostar a un pico. Si empezaste en luz, repite un dado fallado. **Mínimo 1 PA:** si ningún dado tiene éxito, la unidad actúa con 1 PA pero queda **Expuesta** (§7) hasta su siguiente activación: ha hecho ruido y se ha perfilado.

Los PA no gastados se pierden. Con cada PA puedes hacer una de estas acciones:

- **Reposicionarse:** moverse a cualquier punto de tu elemento y nivel, incluida pegarse a un elemento menor para ganar su cobertura. No cuenta para la cadena acrobática.
- **Subir o bajar un nivel** dentro de tu elemento.
- **Moverse en línea recta hasta el siguiente elemento** en la dirección que elijas, en tu mismo nivel, entrando por el punto más cercano a ti. Sin girar esquinas: la línea debe ser razonablemente recta y el destino, el primer elemento en esa dirección. La diagonal no es un caso especial, es una dirección más. Si en esa dirección hay niebla, se revela al avanzar (§3): colocas el elemento y entras en él. Si el elemento/nivel está lleno, no puedes entrar.
- **Interactuar:** coger o soltar un objetivo, encender o apagar un farol, colocar o derribar un elemento menor, accionar el mecanismo de la misión.
- **Envolver:** una unidad de 2+ figuras que se traba con un enemigo puede gastar 1 PA para rodearlo (§9).

No se puede atravesar un elemento/nivel ocupado por un enemigo sin combatir. Entrar en un elemento/nivel con un enemigo **traba** a ambas unidades y provoca un duelo inmediato (§9) que consume el resto de la activación del que entró, gane o pierda.

### Cadena acrobática e impulso

Cambiar de elemento o de nivel es moverse de verdad; reposicionarse dentro no cuenta, para que no se farmee. Encadenar sobre elementos recién revelados por ti es tu ruta planeada; sobre los del rival, improvisación. Las líneas rectas se quiebran de elemento en elemento: esa es la cadena.

- **Cambiar de elemento o de nivel dos veces en la misma activación** hace **robar una carta**: es la cadena acrobática. Robar puede superar la mano máxima hasta el final de la ronda.
- Entrar en cuerpo a cuerpo tras una cadena acrobática da una **sustitución extra** en el duelo: llegas con inercia (pero ver la ventaja del defensor en §9: ambas cosas pueden anularse).
- Entre movimiento y movimiento se puede disparar (§8). La secuencia clásica —bajar un nivel, cruzar en línea recta al tejado vecino, entrar trabándote, con dos disparos entre medias— cuesta 3 PA. Sacar 3+ PA ocurre como máximo el 12% de las veces: es el premio gordo de la apuesta, no la rutina.

## 7. Expuesto: a la luz por beneficio, o marcado por interrupción

Nadie se expone gratis. Hay dos vías, y conviven:

### A la luz por beneficio

Si una unidad **termina su activación en un elemento iluminado**, queda **a la luz** hasta su siguiente activación:

- **Beneficio:** repite un dado en su próxima apuesta y sus disparos **ignoran la cobertura** del objetivo.
- **Precio:** se le puede disparar siempre, aunque luego pase a oscuridad o tenga cobertura, y las interrupciones contra ella cuestan más (ver abajo): está alerta, pero es un blanco.

Estar a la luz es poder y peligro a la vez: es la decisión táctica central de la Guardia. Como los faroles son comunes, el beneficio lo recibe cualquiera que termine a la luz, también si te iluminó el rival: el precio ya lo pagas siendo visible.

### Expuesto por interrupción o por fogonazo

Cuando una unidad es **interrumpida** (§9) queda **Expuesta** hasta el final de la ronda: se le puede disparar esté donde esté. La interrupción ya no solo frena: marca. Disparar a través de niebla también te deja Expuesto por el fogonazo (§8).

Interrumpir a una unidad **a la luz** cuesta descartar una **figura** (J, Q o K), porque está alerta.

## 8. Disparo: cartas, sin marcadores

Disparar acompaña a la acción: cada vez que una unidad gasta 1 PA, puede además disparar una vez, antes o después de la acción, a elección del jugador activo. No se tira ningún dado ni se pone ningún marcador: **colocas una carta de tu mano boca abajo junto al elemento del objetivo**. La carta es la bala en el aire: todo el mundo ve que ahí ha habido fuego, nadie sabe si era de fogueo.

- Solo se puede disparar a unidades **en luz, Expuestas o llevando un objetivo**.
- **A través de niebla:** si el objetivo está iluminado, lo ves brillar en la niebla y puedes dispararle aunque haya niebla entre medias, pero tu **fogonazo te deja Expuesto** hasta el final de la ronda y te pueden devolver el disparo. Disparar desde la oscuridad a la luz es posible, pero es anunciar dónde estás: a veces es mejor no disparar, y esa duda es la decisión.
- **Cobertura:** si el objetivo está en un nivel con cobertura o tras un elemento menor, su jugador puede, **una vez por ronda y elemento, descartar sin mirar** una carta puesta junto a ese elemento. Nadie dispara una figura contra cobertura si puede evitarlo: la cobertura no anula el disparo, obliga a gastar cartas malas o a buscar otro ángulo. Quien dispara **a la luz** (§7) ignora la cobertura: su carta no puede descartarse así.
- Un mismo objetivo no puede recibir más de **1 carta del mismo tirador por activación**. Las cartas puestas se quedan aunque el objetivo se mueva a la oscuridad: ya le han disparado. Si el objetivo abandona el elemento, la carta le sigue junto a su nuevo elemento.
- **Disparar cuesta mano.** Las cartas son la única moneda del juego: la misma mano sirve para disparar, sustituir en duelos e interrumpir. Cada disparo es una carta que no tendrás para el duelo. Volcar cartas bajas para deshacerte de ellas es legítimo, pero casi siempre es fuego de fogueo (ver resolución).

**Resolución al final de la ronda.** Se revelan todas las cartas puestas, elemento a elemento:

| Carta | Efecto |
|---|---|
| **Figura (J, Q, K)** | **Herida:** el objetivo paga con terreno (§9) |
| **8, 9 o 10** | **Supresión por posición:** en su próxima activación debe retroceder a oscuridad o bajar un nivel antes de poder atacar o interrumpir; si ya está en oscuridad y en nivel 0, pierde 1 PA de esa activación |
| **2-7 o as** | **Fallo:** ruido y polvo |

Con **Puntería 1**, el 7 también suprime. Con **Puntería 2**, el as también hiere. Cada carta se resuelve contra una unidad del elemento a elección de quien disparó, declarada al ponerla si hay varias; varias cartas sobre el mismo objetivo se resuelven una a una: dos figuras son dos heridas y dos retrocesos.

La supresión ya no es una ficha: es posición. Quien retrocede a la oscuridad pierde línea de visión e interrupción, que era el trabajo del antiguo marcador.

## 9. Cuerpo a cuerpo: el duelo de póker

Entrar en un elemento/nivel ocupado por un enemigo traba a ambas unidades y consume el resto de la activación del atacante. Se resuelve un **duelo** inmediato:

1. **Ventaja del defensor:** el defensor **roba una carta y descarta una** antes del duelo: mejora su mano sin aumentarla. Si el atacante entra con **cadena acrobática** (impulso), se anulan ambas cosas: ni robo del defensor ni sustitución extra del atacante. Premia entrar con estilo contra posiciones fuertes.
2. Cada jugador roba **3 cartas** de la baraja compartida, boca abajo.
3. Cada uno puede **sustituir** cartas de su jugada por cartas de su mano. Sustituciones disponibles: 1 base + Duelo de la unidad + 1 por figura extra del grupo + 1 si llegó con cadena acrobática (salvo anulación del punto 1). Las sustituciones son simultáneas y secretas: revelad a la de tres.
4. Se revelan las jugadas. Escala de póker de 3 cartas, de menor a mayor: **carta alta < pareja < color < escalera < trío < escalera de color**. Desempate por la carta más alta; empate total, ambos retroceden.
5. Consecuencias para el perdedor, según la diferencia de escalones:
   - **Misma categoría:** retrocede a un elemento peor.
   - **Un escalón:** retrocede y queda suprimido por posición (§8) en su próxima activación.
   - **Dos o más escalones:** sufre una **herida**.
6. El ganador puede quedarse o desplazarse gratis en línea recta al siguiente elemento en su nivel, sin revelar niebla con ese desplazamiento.

**Rodear.** Una unidad está rodeada si enemigos la traban desde dos elementos distintos, o si una unidad de 2+ figuras gastó 1 PA en Envolver al trabarse. La unidad rodeada **no puede sustituir cartas** en el duelo y **no tiene retirada válida**: sus heridas retiran figuras. Rodear es la forma de matar, y se lee en la mesa: salidas llenas, ocupadas o en niebla.

Las cartas de la mano son el recurso que conecta todo: sirven para disparar, sustituir en duelos e interrumpir. Gastar la carta buena en una cosa te deja débil en la otra.

### Pagar el daño con terreno

Cuando una unidad sufre una **herida** —por una carta de figura o por perder un duelo por dos o más escalones— no pierde una figura automáticamente: **paga con movimiento**.

- Retrocede en línea recta al siguiente elemento **peor** que el actual en algún sentido —más lejos del objetivo, en luz, o a menor nivel— o **baja un nivel** en su elemento. Su jugador elige entre las opciones válidas; el atacante no elige por él.
- La retirada puede ir hacia la niebla, revelando calle pelada o gastando reserva (§3).
- Si el retroceso cambia de elemento o de nivel, roba una carta: se ha dejado caer, ha rodado, ha cogido carrerilla para el contraataque.
- Cada herida adicional en la misma resolución obliga a otro retroceso. Dos heridas pueden echarte de un tejado a la calle y de la calle al callejón: el daño desaloja.
- Si no hay retirada válida —rodeada, acorralada contra un borde o contra la niebla sin reserva, salidas llenas u ocupadas por enemigos, o solo elementos «buenos»— o si el jugador prefiere aguantar la posición, la unidad **pierde 1 figura**. Una unidad múltiple puede elegir perder una figura en vez de retroceder. Al perder la última figura, queda fuera de combate y su jugador roba 1 carta de compensación, sin superar la mano máxima al inicio de la siguiente ronda.

El terreno es tu segunda barra de vida. La partida se gana por objetivos y posición; las bajas llegan al final, cuando ya no queda terreno que ceder.

### Interrupciones

Tras declararse una acción enemiga y antes de resolverla, un jugador puede descartar una carta de su mano para reaccionar con una unidad aliada que vea al que actúa —está en luz, Expuesto o en un elemento vecino— o que sea el objetivo de la acción:

- **Moverse** en línea recta al siguiente elemento en su nivel (revelando si hace falta, con su reserva): cualquier carta.
- **Disparar** al que actúa, si es un blanco válido: exige figura o as (J, Q, K, A).
- Interrumpir a una unidad **a la luz** exige descartar figura (J, Q, K) sea cual sea la reacción (§7).

La unidad interrumpida queda **Expuesta** hasta el final de la ronda (§7). Máximo una interrupción por activación enemiga, y cada unidad puede reaccionar una vez por ronda. Reaccionar no consume la activación de la unidad si aún no se ha activado.

## 10. Objetivos y victoria

Esconderse es gratis, así que los objetivos deben obligar a construir camino y entrar en la luz:

- **Objetivo transportable central:** está en la niebla central según la misión; hay que revelar camino hasta él. Se coge con Interactuar, se suelta si la unidad pierde una figura o retrocede por una herida, y **quien lo lleva está en luz a efectos de disparo** y es visible siempre. Sacarlo por tu borde da 2 puntos de victoria.
- **Control de elementos señalados** (la pasarela, la plaza del farol): al final de cada ronda, quien tenga una unidad en el elemento sin enemigos trabados suma 1 punto. El elemento señalado lo coloca la misión al inicio o quien lo revele, según diga la misión.
- Gana quien tenga más puntos al final de la **ronda final al amanecer**. Eliminar a la banda rival también gana, pero con este sistema de daño es la vía lenta: la vía rápida es desalojar al rival de los objetivos y aguantar —o resolver— antes de que amanezca.

## 11. Las bandas

Coste orientativo para variantes: base 3, ±1 por Impulso sobre o bajo 3, +1 por Puntería o Duelo, +2 por figura extra, +1 por rasgo, +2 si es líder. Las bandas cerradas se ajustan a **30 puntos**. Personalización: cada unidad puede cambiar su rasgo por otro de la lista común del mismo coste. Sin construcción libre en el núcleo; la campaña (§13) abre más opciones.

### Guardia de los Faroles — luz y disciplina

5 unidades, 6 figuras, 30 puntos. Llevan la luz consigo: siempre visibles, siempre repiten dado. Fuertes en duelo, pocas unidades. Quieren la mesa iluminada y aguantar hasta el amanecer… aunque cada farol que encienden construye la ciudad del Gremio.

| Unidad | Impulso | Puntería | Duelo | Figuras | Rasgo | Puntos |
|---|---|---|---|---|---|---|
| Capitana del Farol (líder) | 4 | 1 | 1 | 1 | Luz propia | 9 |
| Ballestera de azotea | 3 | 2 | 0 | 1 | — | 5 |
| Lanceros de la ronda | 3 | 0 | 1 | 2 | — | 6 |
| Acólito de la llama | 3 | 1 | 0 | 1 | Enciende luces a distancia | 5 |
| Duelista de la guardia | 4 | 0 | 2 | 1 | — | 5 |

**Doctrinas** (elige 1): **Faroles altos** — +1 farol en tu reserva sin pagar su punto. **Disciplina** — roba 1 carta extra en la primera ronda. **Ronda cerrada** — tus unidades múltiples envuelven sin gastar PA.

**Elementos que puede llevar la Guardia** (lista cerrada; coste de reserva entre paréntesis):

| Elemento | Huella | Niveles | Cobertura | Notas |
|---|---|---|---|---|
| Torre del farol (2) | 1×1 | 0, 1, 2 | en 2 | Trae un farol encendido en el nivel 2 |
| Casa alta con parapeto (2) | 1×1 | 0, 1, 2 | en 1 y 2 | Su tejado es una posición |
| Casa con balcón (1) | 1×1 | 0, 1 | en 1 | |
| Plaza del farol (2) | 2×1 | 0 | no | Trae un farol encendido; capacidad 4 |
| Calle empedrada (1) | 1×1 | 0 | no | Capacidad 3, como toda calle |
| Farol (1) | — | — | — | Se coloca en un elemento al revelarlo o con Interactuar; empieza encendido |

**Menores de la Guardia** (máx. 4): valla ×2, cajas ×2, barriles ×1, farola suelta ×1. La Guardia fortifica: vallas y cajas convierten sus plazas en posiciones.

**Reserva por defecto de la Guardia** (10 puntos, lista para jugar): torre del farol ×1, casa alta con parapeto ×2, casa con balcón ×2, plaza del farol ×1; menores: valla ×2, cajas ×1, farola suelta ×1.

### Gremio de la Media Noche — oscuridad y número

6 unidades, 9 figuras, 30 puntos. Viven en la oscuridad: sigilo, trepar y apagar luces. Débiles si la Guardia les fuerza el duelo en la luz, y con el reloj en contra: deben resolver antes del amanecer.

| Unidad | Impulso | Puntería | Duelo | Figuras | Rasgo | Puntos |
|---|---|---|---|---|---|---|
| Maestra de llaves (líder) | 4 | 0 | 1 | 1 | Trepadora | 7 |
| Tirador de tejado | 3 | 2 | 0 | 1 | — | 5 |
| Cuchilleros | 3 | 0 | 1 | 2 | — | 5 |
| Rateros | 2 | 0 | 0 | 3 | — | 5 |
| Sombra trepadora | 4 | 0 | 1 | 1 | Trepadora | 4 |
| Apagavelas | 3 | 1 | 0 | 1 | Apaga luces a distancia | 4 |

**Doctrinas** (elige 1): **Toque de queda** — en la ronda final, tus unidades que estén en oscuridad al amanecer cuentan como en oscuridad una activación más. **Dedos ligeros** — ser interrumpido al revelar no te deja Expuesto. **Humo** — una unidad tuya empieza contando como en oscuridad aunque esté en luz, hasta que se mueva.

**Elementos que puede llevar el Gremio** (lista cerrada; coste de reserva entre paréntesis):

| Elemento | Huella | Niveles | Cobertura | Notas |
|---|---|---|---|---|
| Callejón (1) | 1×1 | 0, 1 | en 0 | Cobertura abajo, salida por el tejado bajo |
| Casa baja (1) | 1×1 | 0, 1 | no | Tejado pelado, pero barato y conectable |
| Mercado cubierto (2) | 2×1 | 0 | en 0 | Capacidad 4; un laberinto de puestos |
| Patio trasero (1) | 1×1 | 0 | en 0 | Recoveco oscuro |
| Callejuela (1) | 1×1 | 0 | no | Calle de capacidad 3 |
| Farol (1) | — | — | — | Empieza apagado: el Gremio no regala luz |

**Menores del Gremio** (máx. 4): barriles ×3, cajas ×2, tenderete ×1, escombros ×1, valla ×1. El Gremio se esconde: barriles y tenderetes son cobertura donde no la había.

**Reserva por defecto del Gremio** (10 puntos, lista para jugar): callejón ×3, casa baja ×2, mercado cubierto ×1, patio trasero ×1, callejuela ×2; menores: barriles ×2, cajas ×1, tenderete ×1.

## 12. Misiones

Las tres misiones de la v1, adaptadas a la ciudad que se revela. En todas: la misión define zonas de niebla y elementos iniciales; 4 rondas de noche y ronda final al amanecer.

**El callejón de los dos faroles** (aprendizaje). Cada barrio empieza con un farol encendido ya colocado por la misión. En la niebla central, una pasarela señalada ya colocada: controlarla al final de cada ronda da 1 punto. Despliegue en los bordes cortos, en oscuridad.

**El botín del mercado.** Tres objetivos transportables en la niebla central. Sacarlos por tu borde da 2 puntos cada uno. Quien los lleva está en luz: construir el camino de vuelta es la partida, y al amanecer ya no hay camino oscuro.

**La campanada.** Al final de cada ronda de noche, todos los faroles encendidos se apagan y los apagados se encienden. Controla la plaza del farol mayor, colocada por la misión en el centro. Cada encendido revela más niebla… colocada por el rival. Al amanecer, la campanada final lo ilumina todo y ya no se apaga.

## 13. Campaña ligera (opcional)

Partidas sueltas son el núcleo. La campaña de 3-5 partidas aporta progresión horizontal —rasgos, doctrinas y elementos de reserva nuevos, no perfiles más altos—, bajas que hacen pensar si retirarse y control de distritos entre partidas. Quien va perdiendo elige misión como compensación, para evitar el efecto bola de nieve. La reserva crece **en variedad, no en puntos**: se desbloquean elementos nuevos de tu lista, pero el marco de 10 puntos no sube; más puntos alargarían la partida.

## 14. Ejemplo: una ronda con revelado

*El callejón de los dos faroles. Guardia al norte, Gremio al sur, barrios revelados en los bordes y niebla en el centro. Manos: Guardia K♠ 8♥ 5♣ 2♦; Gremio Q♥ 9♠ 4♣. Es la ronda 2.*

**Capitana del Farol** empieza en la luz de su barrio. Tira 3 dados (4+): 6, 4, 2 → 2 PA, repite el 2 por estar en luz: 5 → **3 PA**. Se mueve en línea recta hacia la niebla y revela una casa alta con parapeto de su reserva, entrando en el nivel 0, y dispara a los rateros, en la luz del farol sur, a través de la niebla: pone una carta boca abajo junto a su elemento —un 9, aunque el Gremio no lo sabe—, y su fogonazo la deja Expuesta —aunque con Luz propia ya era un blanco—. Sube al nivel 2 —segundo cambio de elemento/nivel: **cadena acrobática, roba una carta**— y termina en elemento iluminado por su propio farol de barrio: queda **a la luz**, con su beneficio y su precio.

**Apagavelas**, en oscuridad en su barrio, tira 2 dados (3+): 3, 1 → **1 PA**. Avanza hacia la niebla y revela un callejón de su reserva con unos barriles dentro, entrando en nivel 0 tras los barriles: cobertura doble. Dispara a la Capitana, a la luz: pone un 4 boca abajo. Ha construido su escondite y ha hecho ruido contra la líder enemiga en la misma acción, sin gastar una carta buena.

**Sombra trepadora** apuesta a 4 dados (5+): 5, 2, 6, 1 → **2 PA**. Revela una casa baja pegada a la casa alta de la Guardia y sube a su nivel 1 —cadena—; le falta un PA para entrar trabándose con la ballestera, así que se reposiciona en el tejado pelado, en oscuridad, esperando. La cadena ya le ha dado su carta.

El resto de la ronda: el acólito enciende un farol de su reserva sobre el callejón del Gremio —revela la niebla vecina, que coloca el Gremio: más callejones— y pone una segunda carta junto a los rateros: una Q. Al final de la ronda se revelan: el 9 suprime por posición y la Q hiere; los rateros retroceden del mercado al callejón pagando la herida y empezarán la siguiente ronda teniendo que buscar oscuridad. La Capitana revela el 4 del Apagavelas: fallo, solo ruido.

Balance: media ciudad construida entre los dos, ninguna baja, y la Guardia ha pagado su luz con territorio del Gremio. Quedan dos rondas de noche: el Gremio debe coger la pasarela antes de que amanezca, porque en la ronda final la Guardia jugará a plena luz sobre tejados con parapeto.

---

## 15. Simulación y ajustes

Antes de cerrar esta versión se simularon 40.000 partidas por estrategia de disparo (`simulacion-v1.1.py`): economía de mano (robo a 4 con líder, cadena acrobática, duelo e interrupciones) y disparo por cartas en 4 rondas de noche + ronda final.

- **El esquema inicial se rompía:** «figura hiere, numerada suprime» permitía volcar cartas bajas y suprimir en el **91 %** de los disparos sin gastar nada bueno. De ahí el umbral actual: figura hiere, **8-10 suprime, 2-7 y as fallan**. Volcar bajas pasa a ser 67 % fallo; guardar figuras y disparar con numeradas altas da ~24 % de supresión y casi ninguna herida.
- **Herir cuesta figuras:** quien pone figuras hiere en el **35 %** de sus disparos —como el antiguo marcador (33 %)—, pero quema la mano que necesita para el duelo. Disparando 2 veces por ronda con estrategia mixta se esperan **1-2 heridas por banda y partida** por disparo: el disparo desaloja y suprime, no es artillería. Las bajas siguen llegando por rodear.
- **Volumen:** 3 disparos por ronda dejan sin carta para sustituir en el **20 %** de los duelos (75 % con mano de 3 sin líder); 4 por ronda, en el 75 %. La mano de 4 con líder es el tamaño correcto; perder al líder duele también en cartas, como debe.
- **Cobertura:** descartar sin mirar vale poco contra quien vuelca bajas —casi todo es fallo ya— y mucho contra quien invierte una figura, así que en la práctica obliga al tirador a no gastar figuras contra cobertura o a exponerse a la luz para ignorarla. Es el comportamiento buscado.
- **Puntería reescrita por umbrales:** sobre una carta al azar, Puntería 0 da 23 % herida / 23 % supresión; Puntería 1, 23/31; Puntería 2, 31/31. Mejora real sin convertir a la ballestera en francotiradora automática, porque sigue pagando la carta.
- **Enfrentamientos tipo:** ballestera en tejado iluminado contra cuchilleros en callejón oscuro: puede dispararles solo si se exponen o salen a la luz; si invierte figuras contra su cobertura, se las descartan sin mirar, así que le compensa esperar o bajar a buscar ángulo, y los cuchilleros deben cruzar luz para llegar a ella. Duelista entrando con cadena: anula el robo del defensor y llega con sustitución extra, pero ha gastado cartas disparando por el camino si quiso ablandar. Portador en ronda final: todo iluminado, sin cobertura que valga si los tiradores se ponen a la luz; defenderlo es gastar figuras en disparos y guardar alguna para el duelo inevitable.

## Cambios respecto a v1

- **Movimiento por elementos, cuadrícula imaginada** y línea recta hasta el siguiente elemento; desaparecen los apoyos marcados.
- **La ciudad se revela:** niebla por zonas, revelar al avanzar coloca quien mueve, revelar al iluminar coloca el rival, reserva visible elegida por banda (10 puntos, lista cerrada con reserva por defecto) y elementos iniciales de misión.
- **Elementos pequeños** con interacción completa: cobertura, derribar, empujar, subirse y prender fuego.
- **Amanecer de golpe** tras 4 rondas de noche y ronda final iluminada; faroles comunes.
- **Disparo por cartas, sin marcadores:** figura hiere, 8-10 suprime por posición, resto falla; cobertura descarta una carta sin mirar por ronda y elemento; Puntería mueve los umbrales. Expuesto y activada se recuerdan por posición de la miniatura.
- **Duelo** con ventaja sutil del defensor anulable por cadena acrobática; **Expuesto** en dos vías; campaña que crece en variedad, no en puntos.
- Se mantiene el núcleo v1: dados de riesgo, duelo de póker de 3 cartas con sustituciones, baraja compartida, interrupciones, daño pagado retrocediendo y rodear como forma de matar.

---

*Fin del manual v1.1. Listo para primera prueba en mesa. La [hoja de referencia v1.1](referencia-v1-1.pdf) ([imagen](referencia-v1-1.png)) y el [kit de losetas de elemento v1.1](kit-losetas-v1-1.pdf) ([vista previa](kit-losetas-v1-1.png), 6 páginas A4 imprimibles al 100 %) ya están disponibles.*
