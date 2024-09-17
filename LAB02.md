# Tvorba webových stránek
- https://4iz268.github.io/cviceni/

## CSS - Cascading Style Sheets - kaskádové styly
- deklarativní jazyk pro definování vzhledu webové stránky, tj. jak se které elementy na jakém zařízení mají zobrazovat (nebo i tisknout)
- cílem CSS je efektivní design vzhledu a vizuální struktury webových stránek
- CSS efektivně umožňuje přepoužívání společných stylů a omezit tím opakování psaní kódu

## CSS Syntaxe
- v CSS souboru píšeme tzv. **pravidla**
- **Pravidlo** se skládá z
  - selektoru
  - deklarace stylů (název CSS vlastnosti a její hodnota)
- syntaxe:
```css
selektor { 
  vlastnost-1: hodnota-1;
  vlastnost-2: hodnota-2;
  ...
}
```
- anatomie CSS pravidel
  - ![image](https://user-images.githubusercontent.com/20724910/66580346-8c136a00-eb7e-11e9-86b7-b4cb90568403.png)
- selektorem vybíráme elementy, na které chceme aplikovat dané CSS vlastnosti (styly)
- elementy vybíráme většinou podle CSS tříd, např. `.page`, `.card`, `.panel`, které přiřrazujeme HTML elementům

## Jak aplikovat CSS styly do HTML dokumentu
![image](https://user-images.githubusercontent.com/20724910/66579671-75b8de80-eb7d-11e9-8780-f4ef2e06a6d5.png)
- **inline** - přímo v atributu `style` nějakého elementu - **!! nepoužívat !!**
- **internal** - v `<head>` pomocí tagu  `<style>` - **!! nepoužívat !!**
- **external** - pomocí odkazu na styly v samostatném `.css` souboru pomocí `<link>` 
- je potřeba oddělit veškeré styly od HTML obsahu, tzn. nepíšeme styly do HTML tagů

## CSS Selektory
- typy selektorů https://www.w3schools.com/cssref/css_selectors.asp
  - **tag** selektor - např. `div`
  - **class** selektor - např. `.post`
  - **id** selektor - např. `#menu`
  - **attribute** selektor - např. `[type="button"]`
  - **pseudo** selektor - např. `button:hover`
  - selektor **potomka** - např. `div p`
  - selektor **dítěte** - např. `div > p`
  - selektor **sourozence** - např. `div + p` a `div ~ p`
  - **kombinace selektorů** - např. `div.post > p`
  - **skupina selektorů** - např. `div, p > a, img:hover, .post + #menu`

## CSS Vlastnosti pro aplikování barev
- barva textu - vlastnost `color` např. `p { color: red; }`
- barva pozadí 	- vlastnost `background-color` např. `div { background-color: green; }`
- barva ohraničení - vlastnost `border-color` např. `div { border-color: blue; }`

## CSS Barvy
- pojmenované - `black`, `white`, `red`, `green`, `blue`, `violet`, `orange`, ...
- hexadecimální: 
  - `#000000`, 
  - `#ffffff`, 
  - `#ff0000`, 
  - `#00ff00`, 
  - `#0000ff`, 
  - `#abcdef`, ...
- RGB: 
  - `rgb(0, 0, 0)`, 
  - `rgb(255, 255, 255)`, 
  - `rgb(255, 0, 0)`, 
  - `rgb(0, 255 ,0)`, ...
- RGBa: 
  - `rgba(0, 0, 0, 0.5)`, 
  - `rgba(255, 255, 255, 0.6)`, 
  - `rgba(255, 0, 0, 0.7)`, ...
- HSL: 
  - `hsl(0, 0, 0)`, 
  - `hsl(100%, 100%, 100%)`, 
  - `hsl(100%, 0, 0)`, ...
- HSLa: 
  - `hsla(0, 0, 0, 0.5)`, 
  - `hsla(100%, 100%, 100%, 0.6)`, ...

## CSS Jednotky měření
![image](https://user-images.githubusercontent.com/20724910/66583600-f24ebb80-eb83-11e9-86aa-0122f82b2de6.png)
- je jich ještě víc

## CSS vlastnosti - písmo, text, pozadí
![image](https://user-images.githubusercontent.com/20724910/66583529-cfbca280-eb83-11e9-87b0-1572c8d7ccc9.png)


## CSS reference
- Přehled všech vlastností - https://www.w3schools.com/cssref/default.asp
- Přehled browser-default vlastností a jejich hodnot - https://www.w3schools.com/cssref/css_default_values.asp

## Práce s více stránkami
- Vytvořte domovskou stránku `/` s záhlavím a zápatím a nastylujte je
- Tuto stránku zkopírujte 2x a pojmenujte je `/about/` a `/contact/`
- Pomocí Live Server otevřete všechny 3 stránky ve 3 oknech prohlížeče
- Změňte styl CSS pro zápatí a záhlaví a sledujte změnu na všech stránkách
- Nyní přidávejte obsah do jednotlivých stránek a nastylujte je zvlášť pomocí nových CSS pravidel

## Kaskádovost a priorita CSS stylů
- styly se přepisují u shodných vlastností - viz **Developer Tools**
- `inline` > `internal` > `external` > `browser-default`
- podle pořadí zápisu
- podle specifičnosti

## CSS vnitřní okraj, ohraničení a vnější okraj
![image](https://user-images.githubusercontent.com/20724910/66583489-ba477880-eb83-11e9-93bf-fb84d7030dcd.png)

## CSS Box model
![image](https://github.com/nvbach91/nvbach91/assets/20724910/7c3b62d4-57fc-4352-bada-f9fa487d3bed)

## Zobrazení, pozicování
![image](https://user-images.githubusercontent.com/20724910/66612957-0a462f80-ebc4-11e9-9632-a985df5f5070.png)

## Pseudo třídy a pseudo elementy
- https://www.w3schools.com/css/css_pseudo_classes.asp
- Pseudo třídy definují speciální stavy elementů, např. když je myš nad elementem
- Pseudo elementy se používají ke stylování specifických částí elementu
![image](https://user-images.githubusercontent.com/20724910/66613359-81c88e80-ebc5-11e9-8e19-19a5398962db.png)
 
## Cvičení
- Vyzkoušejte uvedené CSS vlastnosti na [tomto HTML dokumentu](https://github.com/nvbach91/4IZ268-2024-2025-ZS/blob/main/www/nguv03/cv02x/pokemons/index.html)
  - Barva textu (color)
  - Typ a velikost písma (font-family, font-weight, font-style, font-size, ...)
  - Odřádkování (line-height)
  - Zarovnání (text-align)
  - Pozadí (background-color, background-image, background-size, background-repeat, background-position)
  - Vnitřní okraje (padding, ...)
  - Ohraničení (border, ...)
  - Vnější okraje (margin, ...)
  - Pozicování (position: absolute, relative, fixed, ...)
  - Stavy elementů: visited, hover, focus, ...
- [Náhled řešení 1](https://github.com/nvbach91/nvbach91/assets/20724910/9f4c4682-56b4-4f7c-bf33-65326053aa9b)
- [Náhled řešení 2](https://github.com/nvbach91/nvbach91/assets/20724910/8b08c4b2-89ae-49c5-83c0-c8ad08a7477e)
- [Náhled řešení 2](https://github.com/nvbach91/nvbach91/assets/20724910/e0e691a1-0871-480e-b180-70f54daa1f51)


## Domácí úkol
- nastylujte následující HTML dokument tak, aby byly splněny všechny dílčí požadavky, které jsou v něm uvedené, používejte `class` selektory a kombinujte je, kde to dává smysl.
  - [HTML dokument](https://github.com/nvbach91/4IZ268-2024-2025-ZS/blob/main/www/nguv03/cv02x/homework/index.html)
  - [náhled řešení](https://github.com/nvbach91/nvbach91/assets/20724910/a4ed5d0d-5a5e-432a-812b-8646bc37bc6a)
- nastylujte následující HTML blog tak, aby výsledek vypadal co nejpodobněji náhledu řešení
  - [HTML dokument](https://github.com/nvbach91/4IZ268-2024-2025-ZS/blob/main/www/nguv03/cv02x/blog/index.html)
  - [náhled řešení 1](https://github.com/nvbach91/nvbach91/assets/20724910/61babdfa-ac8d-4bc3-ab04-824a9f059357)
  - [náhled řešení 2](https://github.com/nvbach91/nvbach91/assets/20724910/a06d64eb-5124-4698-89d9-5104dae08891)

### Termín odevzdání
- 23:59:59 před dalším cvičením

### Způsob odevzdání
- používejte pouze **HTML** a **CSS** (přes `<link>`)
- vypracované stránky nahrajte na server eso.vse.cz tak, aby byly dostupné jako
  - https://eso.vse.cz/~xname/cv02/homework/
  - https://eso.vse.cz/~xname/cv02/blog/
- odkaz na tyto stránky poté napište do k tomu vyhrazehéno vlákna v Issues https://github.com/nvbach91/4IZ268-2024-2025-ZS/issues
