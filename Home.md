# MODELLAZIONE DI UN MESTOLO
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/MESTOLO.PNG)

### HOT KEYS
T vista top

F vista front

L vista left

R scale

Swift loop

Chamfer

Shell

Extrude

Turbosmooth

## Preparazione dell’area di lavoro
Ho inserito le due immagini di riferimento, una con vista dall’alto (centrata nell’origine degli assi) e un’altra vista di lato.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/1.PNG)

## Creazione del piano di partenza
Tenendo come riferimento l’immagine del mestolo visto dall’alto e lavorando su una metà dell’oggetto, creo un piano nella parte circolare, con al su interno 4 segmenti verticali e 4 orizzontali.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/2.PNG)
Sposto manualmente i vertici fino a portarli sul perimetro della parte considerata. Ora applico _Symmetry_ assicurandomi che il _pivot_ sia come nella foto in allegato.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/3.PNG)
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/4.PNG)

## Creazione dei buchi
Selezionare tutte i loop verticali come in foto e poi aggiungere il modificatore _Chamfer_ con valore 0,5
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/5.PNG)
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/6.PNG)

Ora vado a selezionare ed eliminare le facce che si sono ottenute, creando così i buchi del mestolo.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/7.PNG)

Il prossimo passo da fare è quello di creare un _loop_ che sostenga il perimetro del nostro mestolo. Seleziono quindi tutti gli edge tranne quelli appena modificati, come si vede foto, e andando su Modeling scelgo _Connect Edges_.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/8.PNG)
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/9.PNG)

## Conferire tridimensionalità 
Ora seleziono tutti i vertici tranne quelli perimetrali e sposto verso il basso lungo l’asse z. Ripeto la stessa operazione ma deselezionando i vertici perimetrali e anche quelli dell’anello più vicino ad esso portando ancora più in basso lungo l’asse z.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/10.PNG)

## Conferire spessore
Applico il modificatore_ Shell _
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/11.PNG)

## Modellazione del manico
Inizio con l’estrudere il manico selezionando alcune facce della parte già modellata, vedi allegato, con il comando _Extrude_.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/12.PNG)
Aiutandomi con l'immagine frontale cerco la giusta inclinazione del manico.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/13.PNG)
Ora con il comando scale e aggiungendo swiftloop conferisco tridimensionalità.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/15.PNG)

## Modellazione parte finale
Estrudendo le facce porto i vertici sulla circonferenza del cerchio.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/16.PNG)
Ora selezionando sia la faccia superiore che quella inferiore, aggiungo il modificatore _Bevel_.
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/19.PNG)
Fino a creare un risultato simile
![](https://github.com/veronicafantuzzi/labmod17_ex1/blob/master/img/tutorial/20.PNG)


