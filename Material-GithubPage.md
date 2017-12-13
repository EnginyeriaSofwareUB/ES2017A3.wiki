# Totem Wars

## Introducció / Aspectes bàsics

- Joc d'estratègia per torns per a 2 jugadors que comparteixen ordinador (local).

- Cada jugador compta amb diversos personatges que poden moure's i atacar els contrincants per un escenari que pot ser destruit progressivament. Cada torn es pot fer servir únicament un personatge, i guanya el jugador que aconsegueix eliminar tots els personatges de l'equip contrari.

- Els personatges són tòtems formats per diferents mòduls, sent cada mòdul un animal diferent amb habilitats diferents. La combinació de tots els mòduls dóna tòtems amb qualitats diferents.


## Personatges:

* Mòdul base: és la base per a la resta de mòduls
* Mòdul elefant: augmenta la vida del tòtem
* Mòdul atac: augmenta el poder d'atac dels objectes
* Mòdul defensa: augmenta la defensa als poders dels atacs rebuts
* Mòdul moviment: permet córrer més ràpid i saltar més lluny

![](https://user-images.githubusercontent.com/17698746/31291304-bf79efe6-aacf-11e7-9971-a3b18c00b975.png)
Imatge amb els diferents mòduls i un exemple de tòtem resultant de combinar-los


## Condicions inicials:

	i) Cada equip té el mateix nombre X (ex. 5) de tòtems base.
	ii) Cada equip té Y diners (mateix nombre).
	iii) Aquests diners es poden gastar en objectes i mòduls de tòtem (equipables a un tòtem base) o guardar per més endavant.
	iv) Inici del primer torn (es decideix aleatòriament qui comença).


## Tipus d'objectes:

Ara es llisten els diferents tipus d'objectes amb exemples.

	a) D'atac (pistola, mina)
	b) De moviment (jetpack, ales, bola teletransportadora)
	c) Defensius (escut, barrera, cobertura, búnker)
	d) Curatiu (vitamines, pòcimes, botiquí)


## Ús d'objectes:

S'assignen als personatges individualment i duren una quantitat de torns predefinida per a cada tipus d'objecte. En cas que no se seleccioni un objecte per a un personatge, aquest tindrà automàticament un dels objectes per defecte, presents al joc en unitats infinites. Es poden tenir tantes unitats com es comprin, i d'alguns objectes (inicials) tenen unitats infinites, per evitar situacions d'impossibilitat d'atac o mobilitat (per exemple un coet per a moure's i una granada per a atacar). Un personatge només pot tenir assignat un sol objecte en un cert moment, tot i que es pot donar el cas que els efectes d'un objecte anterior encara perdurin, però com ja s'ha usat materialment ja es pugui assignar un nou (exemple: objecte barrera defensiva; en ser utilitzada s'aplica i el seu efecte dura varis torns, però el personatge podrà ser equipat amb un altre objecte, per exemple una pistola).

Es compta amb un inventari general pel jugador. Si un personatge agafa un objecte, l'objecte passa a l'inventari general, i podrà ser per tant assignat més endavanat a qualsevol personatge del jugador.


## Obtenció objectes:

	a) Compra
	b) Caixes que apareixen per l'escenari (disseny únic, que pugui contenir qualsevol tipus d'objecte o un explosiu trampa; es poden obrir a distància i l'objecte quedi allà per a ser agafat).
	

## Bonificacions per encertar en l'atac contra un enemic:

	a) Es guanyen diners proporcionals als punts vida llevats.
	b) En cas de mort, bonificació extra (més com més valor el personatge).


## Esquema de torn:

1) Comprar objecte(s)

2) Visualitzar personatge que toca moure

3) Assignar objecte

4) Moure (si l'objecte és de moviment, afecta al moviment en aquest pas)

5) Utilitzar objecte (si no és de moviment)


## Sistema per determinar el personatge que obté el torn

Tenim una cua que regeix l'ordre en què els personatges obtenen el torn, ordenada segons uns "punts de torn" associats a cada personatge, que comença tenint valor 0 per a tots i que es modifica conforme s'utilitzen objectes; els objectes més poderosos penalitzen amb més punts de torn que els més senzills, de manera que després de fer una acció molt poderosa un personatge trigarà més en poder tornar a tenir el torn. Això fa que no necessàriament hi hagi una alternança contínua de torn entre personatges dels dos jugadors, sinó que el torn es regeixi estrictament pels punts de torn. Aquesta cua és visible a la pantalla (a la HUD del joc) de manera que el jugador pot entendre ràpidament les conseqüències de les seves accions.


## Controls jugables [entre claudàtors la opció per defecte]

- Moviment del personatge amb dues tecles, una per direcció [A: moure cap a l'esquerra, D: moure cap a la dreta] i una tecla de salt [Spacebar, com més temps es prem més flotabilitat o "air control"; en cas d'estar equipat un objecte de moviment es reflexa en aquest punt]
- Atac: un primer botó per marcar que es vol atacar [Left Mouse Button], seguit per una posició de ratolí per definir, juntament amb la posició del personatge, un vector de direcció cap on atacar (com més lluny, més fort és el llançament) [posició del ratolí en pantalla]; finalment, prement de nou el primer botó materialitza l'atac. 




## Disseny d'interfícies gràfiques

Finestra principal del joc

![](https://preview.ibb.co/eB08Tk/Ventana_principal.png)

***

Finestra de configuració de la partida.

![](https://preview.ibb.co/hTXzZQ/Configuracion_de_la_partida.png)

***

Finestra de joc mostrant la possible posició dels components al joc.

![](https://preview.ibb.co/mrhcM5/Ventana_de_juego.png)

***
Finestra de la botiga. Des d'aquí es podran comprar objectes.
![](https://preview.ibb.co/cSq8Tk/Tienda.png)

***
Finestra d'inventari. Des d'aquí es podran utilitzar els objectes comprats.

![](https://preview.ibb.co/kfUeZQ/Ventana_de_inventario.png)

***
Finestra de pausa.

![](https://preview.ibb.co/kh1F8k/Ventana_de_pausa.png)



![](https://preview.ibb.co/i0D7ok/img_20170927_155504_697_1024.jpg)
![](https://preview.ibb.co/gwzPZQ/img_20170927_155619_1024.jpg)

Esboços d'un fragment de possible mapa d'exemple


![](https://github.com/EnginyeriaSofwareUB/ES2017A3/blob/develop/Demo/demo.png)
Imatge de la demo funcional de l'Sprint 1


![](https://user-images.githubusercontent.com/17698746/31967147-50357442-b90d-11e7-9fd1-ac82fc43eeed.png)
Imatge del mapa de l'Sprint 2