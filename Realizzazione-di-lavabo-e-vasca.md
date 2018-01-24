#Realizzazione lavandino

### Per realizzare il lavabo innanzittutto creo un cilindro con 8 vertici.
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/1.JPG)
### Con il comando Edit Poly allargo i vertici della superficie superiore.
### Dopo di che creo un nuovo loop a pooco più della metà del cilindro
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/2.JPG)
### Per quanto riguarda la base, invece, seleziono i vertici con il comando Edit Poly e li scalo in modo da avvicinarli al centro e rendere la superficie più piccola. Poi , per renderlo più simile possibile al lavandino da modellare, lo sposto verso il lato posteriore
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/3.JPG)
### Creo una nuova superficie sulla faccia superiore con il comando inset 
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/4.JPG)
### Poi la sposto sull'asse x in modo da posizionarla più a sinistra e anche in questo caso con il comando Edit Poly sposto i vertici per renderlo più circolare e meno ovale.
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/5.JPG)
### Successivamente creo delle superfici concentriche con il comando Inset
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/6.JPG)
### Selezionando i vertici li sposto verso il basso in modo da creare la concavità del lavabo
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/7.JPG)
## Rubinetto
### Per creare il rubinetto del lavabo creo un cilindro con 8 lati di raggio 1,2 e altezza 12.
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/8.JPG)
### Aggiungo due loop nell'altezza del cilindro con lo strumento swift loop per creare la parte metallica da cui uscirà l'acqua
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/9.JPG)
### Seleziono due facce con il comando Polygon di Edit Poly e le estrudo con valore "6"
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/10.JPG)
### Seleziono il lato tra le due facce e lo sposto in modo da posizionarlo allo stesso punto degli altri due ed avere una superficie piatta
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/11.JPG)
### Per realizzare la bocca erogatrice del rubinetto creo un ottagono e lo posiziono al di sotto del rubinetto e con il comando attach lo rendo unico elemento.
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/12.JPG)
### Elimino le facce adiacenti all'ottagono e poi collego gli edge del rubinetto a quelli dell'ottagono 
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/13.JPG)
### Con il comando Inset creo una faccia interna per raelazzare poi uno spessore 
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/14.JPG)
### Seleziono le facce di contorno e le estrudo di 0,12
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/15.JPG)
### Seleziono la faccia interna e la estrudo di 0,09 
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/16.JPG)
### Per realizzare il tappo di scarico utilizzo lo stesso procedimento della bocca del rubinetto, quindi con il comando Inset creo una supericie interna
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/17.JPG)
### Selezionando le facce esterne e con il coando Bevel le estrudo verso il basso di 0,1 e verso l'interno di 0,07
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/18.JPG)
### Seleziono le faccie superiori del tappo e le sposto sull'asse z
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/19.JPG)
### Posiziono il rubinetto sulla faccia sul lavandino e con il comando attach lo rendo unico oggetto
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/20.JPG)
## Realizzazione vasca
### Creo un box che rispecchi le dimensioni della vasca e con il comando Inset creo una superficie interna
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/22.JPG)
### Estrudo la faccia verso il basso in modo da creare la concavità della vasca
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/23.JPG)
### Seleziono gli edges sui lati più lunghi e con il comando Connect creo un Loop che taglia il box
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/24.JPG)
### Seleziono il lato inferiore della faccia in testa alla vasca e lo sposto in corrispondenza dell'edge appena creato 
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/25.JPG)
### Seleziono la faccia di base e con il comando tassellate la divido in 4 parti. Posiziono un ottagono al centro delle facce e con il comando attach li unisco
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/26.JPG)
### Elimino le facce dalla vasca appena create e con il comando Bridge unisco i lati della vasca con quelli dell' ottagono 
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/27.JPG)
### Per evitare la formazione di N-gons divido anche le altre facce con il comando Tassellate 
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/28.JPG)
### Con il comando Inset seleziono la faccia inclinata e creo una superficie interna per la fessura
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/29.JPG)
### Selezionare la faccia in Edit Poly e Selezionare nella finestra Contraints "Face". In questo modo con il comando "Move" si sposterà nella stessa inclinazione
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/30.JPG)
### Per creare la tubatura per il rubinetto della vasca creo un cilindro e sulla faccia superiore posiziono un rettangolo, e uso il comando Attach per renderlo unico oggetto
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/31.JPG)
### Per evitare la formazione di Ngons divido la faccia rettangolare in 3 parti in modo da creare 8 lati
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/32.JPG)
### Elimino la faccia del cilindro e poi collego gli edge del cilindro a quelli del rettangolo.
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/33.JPG)
### Estrudo le facce per creare la prima parte del rubinetto
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/34.JPG)
### Con l'aiuto del comando Move, selezionando i vertici, faccio in modo di creare delle superfici inclinate per poi estruderle e ottenere una tubatura curva
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/35.JPG)
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/36.JPG)
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/37.JPG)
### Con lo stesso procedimento del rubinetto del lavandino realizzo la bocca erogatrice dell'acqua creando un ottagono e lo unisco al rubinetto con il comando "attach"
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/38.JPG)
### Elimino le facce del rubinetto e poi collego gli edges dell'ottagono
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/39.JPG)
### Con il comando Inset creo una faccia interna e estrudo le facce del bordo 
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/40.JPG)
### Estrudo la faccia interna leggermente di meno rispetto a quelle di bordo 
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/41.JPG)
### Per creare lo spessore della base creo prima un nuovo loop poco sopra la base
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/42.JPG)
### Seleziono le facce laterali e le estrudo
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/43.JPG)
Posiziono il tubo del rubinetto affianco la vasca non essendo collegato alla vasca ma fuoriesce direttemente dal pavimento
![](https://github.com/MariangelaConsoli/labmod17_ex3/blob/master/img/tutorial/44.JPG)
