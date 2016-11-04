Welcome to the shortestline-virtual-layer wiki!

## creare le shortestline con un virtual layer di QGIS

CHE COSA è UNA SHORTESTLINE: è la linea di minor distanza tra due feature

CHE COSA è UN VIRTUAL LAYER: è un layer virtuale (in memoria) che fa usa di vari dialetti SQL


***


Nel nostro esempio utilizzerò le strade di Palermo e alcuni punti casuali sul territorio e determinerò la shortestline tra i punti e le strade:

**STEP 1**: aggiungo un virtual layer e importo i due layer

<img src= "https://github.com/pigreco/shortestline-virtual-layer/blob/master/Immagine%2012.jpg" width=600>

**STEP 2**: scrivo il seguende script SQL come interrogazione
```sql
select p.id, shortestline (p.geometry, l.geometry) as geometry 
from punti as  p, strade_2d_c as l
group by p.id
having min ( st_length(shortestline (p.geometry, l.geometry)))
```

<img src= "https://github.com/pigreco/shortestline-virtual-layer/blob/master/Immagine%2013.jpg" width=600>

## risultato finale

<img src= "https://github.com/pigreco/shortestline-virtual-layer/blob/master/Immagine%2015.jpg" width=1000>