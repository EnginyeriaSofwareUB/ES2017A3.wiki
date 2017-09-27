# Disseny del videojoc Totem Wars (nom modificable)


## Introduccció

Aquest document presenta els aspectes fonamentals del disseny d'un videojoc per a l'assignatura Enginyeria de Software. El videojoc serà desenvolupat amb el motor Unity i amb l'ordinador com a plataforma objectiu.

## Aspectes fonamentals

La següent llista presenta alguns dels trets bàsics de la jugabilitat del videojoc.

- Joc d'estratègia per torns per a 2 jugadors que comparteixen ordinador (local).

- Cada jugador compta amb diversos personatges que poden moure's i atacar els contrincants per un escenari que pot ser destruit progressivament. Cada torn es pot fer servir únicament un personatge, i guanya el jugador que aconsegueix eliminar tots els personatges de l'equip contrari.

- En cada torn el personatge es pot moure en un rang de distància (variable segons l'objecte equipat), que es consumeix conforme es va desplaçant i saltant per l'escenari. El personatge pot fer servir un objecte en qualsevol moment del torn, però un cop utilitzat el torn queda exhaurit, per molt que no hagués esgotat el rang de distància.


## Personatges:

Els personatges basats en tòtems, construccions en forma de torre amb un o varis mòduls, amb una representació visual diferent. Inicialment, cada jugador té X tòtems base (1 pis o mòdul), que pot millorar consumint la divisa del joc. Aquestes millores permeten afegir pisos fins a un màxim (variable o desactivable), a més de comprar objectes.

El tòtem base té sempre les mateixes qualitats o stats, i s'identifica pel seu color negre o gris, poc cridaner. Posteriorment, les qualitats es poden modificar, cada cop que s'afegeixen nous pisos/tòtems.

Si un personatge cau fora de l'escenari, mou automàticament.

Els personatges no tenen peus ni mans (a menys que un objecte ho requereixi); el seu moviment és flotar per l'escenari a una petita distància del terra, com si comptessin amb poders màgics; conforme es mouen es van elevant i descendint lleugerament per simular les passes que fan, i quan salten s'eleven molt més, tant com permeti el salt.


## Qualitats dels personatges:

Cada qualitat s'associa a una representació artística (per exemple un animal) amb un color predominant, indicats amb claudàtors.

	a) Vida (health points, quan s'esgoten el personatge mor) [verd; elefant]
	b) Atac (afecta com a factor multiplicatiu al poder de les armes) [vermell; goril·la]
	c) Defensa (afecta com a factor divisor al poder de les armes) [blau; tortuga]
	d) Moviment (permet saltar i córrer més lluny) [groc; àliga]
	* Base [negre/gris; cara senzilla i poc humana]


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

Es consumeixen en el torn que s'utilitzen. Es poden tenir tantes unitats com es comprin, i d'alguns objectes (inicials) tenen unitats infinites, per evitar situacions d'impossibilitat d'atac o mobilitat (per exemple un coet per a moure's i una granada per a atacar).

Es compta amb un inventari general pel jugador; els objectes es gasten en un sol torn. Si un personatge agafa un objecte, l'objecte passa a l'inventari general, i podrà ser per tant assignat més endavanat a qualsevol personatge del jugador.


## Obtenció objectes:

	a) Compra
	b) Caixes que apareixen per l'escenari (disseny únic, que pugui contenir qualsevol tipus d'objecte o un explosiu trampa; es poden obrir a distància i l'objecte quedi allà per a ser agafat).
	

## Bonificacions per encertar en l'atac contra un enemic:

	a) Es guanyen diners proporcionals als punts vida llevats.
	b) En cas de mort, bonificació extra (més com més valor el personatge).


## Esquema de torn:

1) Comprar objecte(s)

2) Seleccionar personatge a moure

3) Assignar objecte

4) Moure

5) Utilitzar objecte


## Qüestions opcionals a considerar

Jugador basat en Intel·ligència Artifical com a contrincant a un jugador humà (a considerar a la meitat del desenvolupament)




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



![](https://preview.ibb.co/cNpGyk/img_20170927_155619_1024.jpg)
![](https://preview.ibb.co/e3u5r5/img_20170927_155504_697_1024.jpg)





