# Bilder aufbereiten und einbinden
Grundsätzlich sollten Bilder so klein wie möglich sein. Für eine HTML Seite, in der das Bild beispielsweise 400px breit ist, bereiten wir es in 400px Grösse auf. <br/> <br/>

Mit den unterschiedlichen Geräten, Formaten, Bandbreiten und Auflösung wird diese einfache Regel etwas komplexer. Wir schauen das an Tag 4 im Detail an, hier schon mal eine Möglichkeit, mehrere Quellen anzugeben: <br/><br/>

Das HTML Element <picture>  enthält null oder mehr <source> Elemente und ein <img> Element, um alternative Versionen eines Bildes für verschiedene Anzeige-/Geräteszenarien anzubieten. 

Ein Beispiel: <br/>

```html
<!--Change the browser window width to see the image change.-->

<picture>
    <source srcset="/media/cc0-images/surfer-240-200.jpg"
            media="(orientation: portrait)">
    <img src="/media/cc0-images/painted-hand-298-332.jpg" alt="">
</picture>


```

## Was sind semantische Tags ?
https://www.w3schools.com/html/html5_semantic_elements.asp


## Die HTML Tags figure und figcaption
Das HTML-Element `<figure>` stellt einen in sich geschlossenen Inhalt dar, möglicherweise mit einer optionalen Beschriftung, die mit dem Element `<figcaption>` angegeben wird. Die Abbildung, ihre Beschriftung und ihr Inhalt werden als eine zusammengehörige Einheit referenziert. Somit ist es auch strukturell klar, dass die Legende zum Bild gehört -> besser für Maschinen, die Inhalte verarbeiten wie WebCrawler, Screenreader.

```html
<figure>
    <img src="/media/cc0-images/elephant-660-480.jpg"
         alt="Elephant at sunset">
    <figcaption>An elephant at sunset</figcaption>
</figure>
    
```



## Hands-On
Suche in deinem Magazin unterschiedliche Arten, wie im Layout und der Gestaltung mit Bildern umgegangen wird: randabfallend mit Text darüber, als Galerie, als Einzelbild im Text, als Kopfbild, mit Raster, Filter etc. <br/>
Nimm dir zwei bis drei Varianten vor und setze sie um. Ein paar zusätzliche Inputs und Links dazu findest du unten. Benutze die `figure`, `figcaption` Tags, falls das Bild Legenden hat. Bereite die Bilder sauber auf, überlege dir in welchem Dateiformat, ob als animiertes .gif, .avif, .svg oder .jpeg. 


## CSS Fun with images 
Ein paar Möglichkeiten, das Aussehen von Bildern über CSS zu steuern:

### Randabfallende Bilder  
Die background Property `background-size` mit dem Wert `cover` setzt ein Bild als Hintergrund und beschneidet es je nach Fensterformat oben oder unten. https://developer.mozilla.org/en-US/docs/Web/CSS/background-size

```css

body {
  background-image: url('img_girl.jpg');
  background-size: cover;
}
```

Die Property `object-fit` macht etwas vergleichbares im `img` Tag. Damit das funktioniert muss das Bild eine Grössenangabe haben, der Beschnitt bezieht sich dann auf diese Grösse
 https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit

```css
img{
    width: 150px;
    height: 100px;
    border: 1px solid #000;
    margin: 10px 0;
    object-fit: cover;
}

```

### Maskieren
Clip Path: https://developer.mozilla.org/en-US/docs/Web/CSS/clip-path


### Muster und Wiederholung
Die CSS-Eigenschaft background-repeat legt fest, wie Hintergrundbilder wiederholt werden. Ein Hintergrundbild kann entlang der horizontalen und vertikalen Achsen wiederholt oder überhaupt nicht wiederholt werden. https://developer.mozilla.org/en-US/docs/Web/CSS/background-repeat

```css

body {
  background-image: url('img_girl.jpg');
  background-repeat: repeat-x;
}
```

### CSS Filter, Blend Modes
CSS Filter:<br/>
https://developer.mozilla.org/en-US/docs/Web/CSS/Filter_Effects <br/><br/>


CSS Blend Modes: <br/>
https://developer.mozilla.org/en-US/docs/Web/CSS/mix-blend-mode<br/>
Der Blend Mode bestimmt, wie sich das Element in Bezug zum Hintergrund verändert. 

