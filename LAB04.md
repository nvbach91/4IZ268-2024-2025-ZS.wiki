# Tvorba webových stránek
- https://4iz268.github.io/cviceni/

## CSS transition, transform, filter
![image](https://user-images.githubusercontent.com/20724910/67058638-f1a2c000-f155-11e9-9e18-f63b84c6a91b.png)

- vyzkoušejte vlastnost `transition`
  - změňte barvu pozadí tlačítka z modré na zelenou při najetí myši

## CSS animation
![image](https://user-images.githubusercontent.com/20724910/67077447-955c9200-f18f-11e9-878e-cb30e528612f.png)

## CSS spinner
- vytvořte jednoduchý spinner pomocí CSS `animation`
  - ukázka https://jsfiddle.net/we6n3bh8/
```html
<div class="spinner"><div>
```
```css
* { 
  box-sizing: border-box; 
}
body { 
  font-family: sans-serif; 
}
.spinner {
  border-radius: 50%;
  width: 200px;
  height: 200px;
  margin: 0 auto;
  border: 30px solid transparent;
  border-top-color: firebrick;
  border-bottom-color: firebrick;
  animation: spinning 2s linear infinite;
  transition: border-color 0.5s ease;
}
.spinner:hover {
  border-top-color: cadetblue;
  border-bottom-color: cadetblue;
}
@keyframes spinning {
  from { 
    transform: rotate(0deg); 
  }
  to { 
    transform: rotate(360deg); 
  }
}
```

## CSS flexbox layout
- Tutoriál https://css-tricks.com/snippets/css/a-guide-to-flexbox/

![image](https://user-images.githubusercontent.com/20724910/67407504-e1f10480-f5b7-11e9-91dd-1d6acdaede3a.png)

- vytvořme si následující layouty pomocí flexbox

- Řešení: https://jsfiddle.net/mgqo3yt6/

![image](https://user-images.githubusercontent.com/20724910/67531038-4f3c8c80-f6c1-11e9-9ae3-5725e1f1da3c.png)

- Řešení: https://jsfiddle.net/tu8c4xLk/

![image](https://user-images.githubusercontent.com/20724910/67530752-66c74580-f6c0-11e9-90c5-0b8338f5603c.png)

- Řešení: https://jsfiddle.net/d45tmcay/

![image](https://user-images.githubusercontent.com/20724910/67530937-084e9700-f6c1-11e9-8f51-66bcfe3b60b0.png)

## HTML `<link>` favicon
```html
<meta charset="UTF-8">
<link rel="canonical" href="https://abc.com/xyz">
<link rel="stylesheet" href="./css/main.css">

<link rel="icon" type="image/png" sizes="180x180" href="./img/favicon-180x180.png">
<link rel="icon" type="image/png" sizes="96x96" href="./img/favicon-96x96.png">
<link rel="icon" type="image/png" sizes="32x32" href="./img/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="./img/favicon-16x16.png">
```
## Multimédia - obrázky, ikony, web fonty, audio
- Obrázky JPEG, PNG, ICO, SVG
  - optimalizovat - zmenšit velikost, komprese - rychlejší načtení stránky
  - nezneužívat obrázky kvůli pozadí
- Ikony
  - Favicon - v `<link>`
  - Font Awesome - import jako CSS v `<link>` - v případě, že chcete používat hodně ikon
    - https://www.w3schools.com/icons/fontawesome_icons_intro.asp
- Fonty
  - Web safe
  - Google Fonts - import jako CSS v `<link>` - https://fonts.google.com/
  - Stránka by měla využívat jen pár fontů - nepřekombinovat
  - Výběr fontů musí být vhodný pro typ obsahu - dbejte na čitelnost a výraznost
- Audio - MP3 / WAV, Video - MP4 / OGG
  - Zabírají velkou přenosovou kapacitu - je dobré je hostovat mimo web
  - Lze ovládat pomocí JavaScriptu
```html
   <audio controls>
       <source src="audio/sound1.mp3" type="audio/mpeg">
       Your browser does not support the audio element.
   </audio>
   <video width="320" height="240" controls autoplay poster="video/movie.jpg">
       <source src="video/movie1.mp4" type="video/mp4">
       <source src="video/movie1.ogg" type="video/ogg">
       <track src="video/subtitles_en.vtt" kind="subtitles" srclang="en" label="English">
       Your browser does not support the video tag.
   </video>
```
- video embedding pomocí iframe:
```html
<iframe src="https://www.youtube.com/embed/4-QbSIMEnYo" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"></iframe>
```


## SVG orientačně
- https://github.com/4iz268/cviceni/tree/master/06-svg/
- Vektorová grafika 2D, standard SVG 1.1 - matematické základy!
- Standardní formát v XML 1.0 - **lze editovat jako text**
- "Snadná" **animace**
- Doporučený editor: **[svg-edit](https://svg-edit.github.io/svgedit/)**, **Inkscape**, **Corel Draw**, **AI**, **Sketch**
- Vytváří tvary jako kruh, obdélník i složitější věci
  - Nelze použít pro fotografie (tam je rastr/pixely)
- Pro ilustrace - **logo**, **ikony**, ...
- **Škáluje do nekonečna**, flexibilní, dynamický, čistý, responzivní
- Lze **manipulovat pomocí CSS** v případě inline SVG (dát tomu class)
- Příklady - https://github.com/4iz268/cviceni/tree/master/06-svg/
![image](https://user-images.githubusercontent.com/20724910/67401622-b36f2b80-f5af-11e9-862c-03af8ee8a224.png)

## Domácí úkol
- Vytvořte následující stránku s uvedeným layoutem pomocí `flexbox`
  - [Výchozí HTML](https://github.com/nvbach91/4IZ268-2024-2025-ZS/blob/main/www/nguv03/cv04x/layouts/task-dashboard.html)
  - [Náhled řešení 1 (layout)](https://github.com/nvbach91/nvbach91/assets/20724910/937fc825-4c95-4141-adcc-d660f2622892)
  - [Náhled řešení 2 (finální stránka s obsahem)](https://github.com/nvbach91/nvbach91/assets/20724910/e9731c9b-cc7e-4d6a-9316-9332ce3770c8)
  - [Náhled podobného layoutu v praxi](https://github.com/nvbach91/nvbach91/assets/20724910/3d273d54-28af-4fa8-92fa-f135ec13c299)
  - Do jednotlivých boxů doplňte libovolný obsah, např. spinner, obrázek, embedded video, nadpis, text, ...
  - Barvy pozadí jednotlivých boxů lze libovolně měnit nebo odstranit.
  - Používejte meta tagy.
  - Přidejte favicon.
  - Vyberte si font z https://fonts.google.com a aplikujte ho na tuto stránku.
  - Použijte [font-awesome](https://www.w3schools.com/icons/fontawesome_icons_intro.asp) a přidejte ikony na levou stranu v tlačítkách v levém menu
  - Při hoveru na položku v levém menu se barva tlačítka změní na zelenou - použijte kombinaci `transition` + `:hover`

### Termín odevzdání
- 23:59:59 před dalším cvičením

### Způsob odevzdání
- Vypracovaný úkol nahrajte na server eso aby stránky byly dostupné přes následující odkaz (doplnit xname) + napište odkaz do určeného vlákna v Issues:
  - https://eso.vse.cz/~xname/cv04/homework/

## POZOR - pokyny pro odevzdání SP1 
- https://github.com/nvbach91/4IZ268-2024-2025-ZS/wiki/P-Pokyny-SP1

