# mobile first 
Met het bouwen ben ik begonnen met mobile first. Het is belangrijk dat we beginnen met mobile first, voor de gebruiker moet de mobile versie gebruiksgemakkelijk zijn. Je wilt vanuit de mobile versie naar een tablet en uiteindelijk een desktop versie.  Als je op deze wijze werkt maak je gemakkelijk een website die responsive is. 
  
Ik ben begonnen met de basis code, alle informatie moet er in staan. Mijn eerste doel is om alles op 1 kolom te zetten, dit is bedoeld voor de hele kleine telefoons. Voor de wat grotere heb ik 2 kolommen gebruikt. 
Ik heb nog geen hamburger menu toegevoegd, dat wil nog doen samen met de andere interacties. 


![image](https://github.com/RukiyaTossou/the-startup-responsive-interactieve-website/assets/114156045/eaf28c66-3f6f-4220-8d38-b5ef32948b33)

## mobile first met hamburger menu
Ik heb een hamburger menu toegevoegd aan mijn mobile first samen met de andere interacties zoals een filter systeem. 

Voor de mobile first heb ik mediaquery's toegepast. 
Ook heb ik gelet op de afbeeldingen, het was voor mijn website belangrijk dat de afbeeldingen op een goede positie. 

***

Voor mijn website belangrijk dat de afbeeldingen op een goede positie op het scherm staan en duidelijk te zien zijn. op het scherm staan en duidelijk te zien zijn.


```
.ul-images-people li{
   width: 7.4rem;
   flex-wrap: wrap;
   width: calc(50% - 0.3rem);
}
```
Met `flex-wrap: wrap;` wordt ervoor gezorgd dat de items in de lijst naast elkaar worden weergegeven en automatisch naar de volgende regel gaan als er niet genoeg ruimte is. Dit is handig op kleinere schermen, waar de ruimte beperkter is.


***

![image](https://github.com/RukiyaTossou/the-startup-responsive-interactieve-website/assets/114156045/b06a3b7f-7053-44ff-a883-d23417a365db)
![image](https://github.com/RukiyaTossou/the-startup-responsive-interactieve-website/assets/114156045/923bf55c-26ef-44d6-9475-03b9680f47f9)

## interacties

De filter interacties heb ik met javaScript gemaakt. Hier onder heb ik een stukje code met een functie van de filter knop die alle filters laat zien. 
voor de filter button:

```
function showAllFiltersImg(){
    // Loop through each element with class 'img-li'
    Array.from(allImages).forEach(imgItem => {
        // Verwijder de 'hidden' klasse
        imgItem.classList.remove('hidden');
    });
}

```

***

Ik heb voor elke knop een functie gemaakt. De functies allemaal een beetje hetzelfde, alleen heb ik een paar kleine aanpassingen gemakt waardoor elke functie uniek is.  

De volledige functie:
```
function showOnlyShortHairImg(){
    // Loop through each element with class 'img-li'
    Array.from(allImages).forEach(imgItem => {
        // If the data-filters attribute is present and its value is not 'short-hair'
        if (imgItem.hasAttribute('data-filters') && imgItem.getAttribute('data-filters') !== 'short-hair') {
            // Voeg de 'hidden' klasse toe
            imgItem.classList.add('hidden');
        } else {
            // Als de 'hidden' klasse al is toegevoegd, verwijder deze
            imgItem.classList.remove('hidden');
        }
    });
}
```
De regel die bij elke functie anders is:
```
if (imgItem.hasAttribute('data-filters') && imgItem.getAttribute('data-filters') !== 'short-hair') {
```
In plaats van 'short-hair' geef ik een andere naam (een andere class)


## responsive 

Om mijn site responsive te maken heb ik flex gebruikt met een `calc`. Ik heb opgezocht hoe ik mijn website responsive maak op een specifieke manier.  Ik heb de flex regel gebruikt en aangepast voor mijn website.  Ik heb voor elke media het aantal procent aangepast. 
```
.ul-images-people li {
     flex: 0 0 calc(30% - 1rem);
     margin-bottom: 1rem;
     display: flex;
     flex-direction: column;
   }
```