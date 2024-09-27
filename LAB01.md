# Tvorba webových stránek
- https://4iz268.github.io/cviceni/

## Protokol HTTP
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
- Způsob komunikace mezi klientem a webovým serverem pro přenos informací, souborů, dat, dokumentů na základě principu dotaz-odpověď.
- Klient je např. webový prohlížeč, počítačový program, mobilní aplikace, ...
- Server na internetu je např. nějaký veřejně přístupný počítač. V případě statického webu se na serveru ukládá nějaká struktura statických souborů.
- Klient posílá dotaz (požadavek, request) na soubor (zdroj, prostředky, resource) a server ho vrátí jako odpověď (response).
- V každém dotazu je více informací, např. URL, který určuje mimojiné umístění požadovaného souboru anebo způsob nalezení požadovaných dat - to aby server věděl, jak dotaz vyřídit.
- Webový prohlížeč po získání potřebných souborů (především HTML dokument, CSS, obrázky, JavaScript) začne interpretovat, webová stránka se zobrazuje a uživatel může s ní interagovat.

![image](https://github.com/user-attachments/assets/b279cbdd-b440-4144-a1e5-48b416e63609)


## HTML
- HyperText Markup Language
- značkovací jazyk pro tvorbu webových stránek, tj. HTML dokumentů
- obsah stránky anotujeme pomocí HTML značek (HTML tagů), tím mu dáváme význam a vytváříme jeho strukturu.

## Editor + Prohlížeč
- vytvořte složku a pojmenujte ji vaším `xname`
- tuto složku otevřete v editoru zdrojového kódu
- vedle editoru si spusťte prohlížeč, abyste viděli náhled vaší stránky

## První HTML soubor
- v editoru si vytvořte složku `cv01`
- ve složce `cv01` si vytvořte soubor `index.html` (HTML soubor má příponu `.html`, zobrazení přípony souboru ve Windows si nastavte v nastavení složek)
- `index.html` je naše domovská stránka
- tento soubor otevřete v prohlížeči

## Doporučená struktura složek na cvičeních i na serveru eso
```
\-- xname
    \-- cv01/   # LAB01
    |-- cv02/   # LAB02
    |-- cv03/   # LAB03
    |-- cv04/   # LAB04
    ...
```

## Typická struktura statického webu
```
\-- (kořen webu)
    \-- about-us/
    |   \-- index.html
    |
    |-- contact/
    |   \-- index.html
    |
    |-- services/
    |   \-- index.html
    |
    |-- assets/
    |   \-- images/
    |   |   \-- image.png
    |   |
    |   |-- css/
    |   |   \-- styles.css
    |   |
    |   |-- js/
    |   |   \-- app.js
    |
    |-- index.html
```

## Jak na hezčí odkazy (clean URL, tj. bez přípony .html)
- Vytvoříme složku (s požadovaným názvem stránky - bez diakritiky) a do ní dáme soubor `index.html` - toto platí pro všechny stránky
- odkaz na tuto stránku bude ceska k této složce

## DOCTYPE
- deklarace typu dokumentu - říká, jaký [Document Type Declaration/Definition - DTD](https://www.w3schools.com/html/html_basic.asp) se má používat
- DTD obsahuje popis syntaxe a výčet validních tagů
- říká user-agentovi (prohlížeč, roboti, ...), jak si stránku má interpretovat
- HTML5, HTML 4.01 Strict, XHTML 1.0 Strict - **dnes už pouze HTML5**
- https://www.w3schools.com/tags/tag_doctype.asp

## Tagy vs elementy vs text
- element je každý jednotlivý prvek na stránce, webová stránka se skládá z elementů
- elementy se vytvářejí pomocí tagů
- elementy mohou obsahovat text
- elementy mohou obsahovat vnořené elementy - pokud jde o párový tag

## Párový vs nepárový tag
- párový tag má vždy dvě části (vyskytují se ve dvojicích): začínající (opening) tag a ukončovací (closing) tag
```html
<tag>        </tag>
  ^             ^
  |             |
opening tag     |
              closing tag
```
- nepárový tag má pouze první část - do nich nelze vnořit další tagy ani text
```html
<tag>
```

## Komentáře
- prohlížeče je ignorují a nijak neinterpretují
```html
<!-- toto je komentář -->
```

## Atribut
- do tagu lze psát další informace, které se nezobrazí v prohlížeči
- skládá se z názvu atributu a jeho hodnoty (klíč - hodnota)
- každý tag má nějaké povolené atributy, které se nějakým způsobem interpretují v prohlížeči
- https://www.w3schools.com/html/html_attributes.asp
- https://www.w3schools.com/tags/ref_attributes.asp
```html
<tag atribut="hodnota"></tag>
```

## Vnoření elementů
- pro každou hlubší úroveň přidáme indentaci v počtu 2 mezer nebo 4 mezer 
- dodržet stejnou velikost indentace všude v dokumentu a pokud možno i v rámci celého vašeho webu!
```html
<tag1>
  <tag2></tag2>
  <tag3>
    <tag4>
      <tag5>
    </tag4>
  </tag3>
</tag1>
```

## HTML5 tagy
- viz https://www.w3schools.com/tags/
- často používané tagy:
```html
<html>       -- kořenový tag 
<head>       -- hlavička 
<body>       -- tělo 
<p>          -- paragraf 
<a>          -- odkaz
<div>        -- generický kontejner 
<strong>     -- zvýraznění 
<em>         -- zvýraznění 
<h1>         -- nadpis úrovně 1 
<h2>         -- nadpis úrovně 2 
<img>        -- obrázek 
<span>       -- kus textu 
<header>     -- záhlaví 
<footer>     -- zápatí 
<article>    -- článek
<ul>         -- neuspořádaný seznam
<ol>         -- uspořádaný seznam
<li>         -- položka v seznamu
<table>      -- tabulka
<thead>      -- hlavička tabulky
<th>         -- řádek v hlavičce tabulky
<tbody>      -- tělo tabulky
<tr>         -- řádek v tabulce
<td>         -- buňka v tabulce
<br>         -- prázdný řádek
<hr>         -- horizontální čára
<blockquote> -- blok citace
<cite>       -- inline citace
<abbr>       -- vysvětlivka
<form>       -- formulář
<input>      -- textové pole
<label>      -- název
<button>     -- tlačítko
<select>     -- výběr
<option>     -- možnost ve výběru

...
```

## Základní struktura HTML5
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Page Title</title>
  </head>
  <body>
    Page Content
  </body>
</html>
```

## Struktura HTML dokumentu je stromová
![image](https://user-images.githubusercontent.com/20724910/94988485-cb944c80-056d-11eb-82fc-56d87ffb2d2d.png)
```html
<html>
  <head>
    <title>Hello world</title>
    <link>
  </head>
  <body>
    <p></p>
    <div>
      <p>lorem ipsum</p>
    </div>
  </body>
</html>
```

## Blokový vs inline tag (defaultní zobrazení)
- Blokový tag zabírá celou šířku stránky nebo řádku
- začíná na novém řádku, např.
```html
<h1>, <h2>, <div>, <p>
```
- Inline tag zabírá jen potřebnou šířku, používá se pro značkování obsahu v rámci řádku
- pokračuje na stejném řádku
```html
<strong>, <em>, <a>, <img>, <button>
```
- Ověřte si v konzoli (Chrome) F12

![image](https://user-images.githubusercontent.com/20724910/95195233-8e7ec300-07d6-11eb-9219-e3d1a839c7a8.png)


## Sémantické tagy
- názvy těchto tagů nesou význam a tím dává obsahu význam
- https://www.w3schools.com/html/html5_semantic_elements.asp
```html
<header>, <section>, <nav>, <article>, <footer>, atd...
```

![image](https://github.com/nvbach91/nvbach91/assets/20724910/1937b445-fb6a-4aed-a51e-554c810d6327)

## Sémantická struktura stránky
- použití sémantických tagů pro vytváření struktury webu podle

![image](https://github.com/nvbach91/nvbach91/assets/20724910/1443f407-ecb3-4316-86f6-7bedd0f0ade1)

## Validace stránek a oprava chyb
- HTML validator - https://validator.w3.org/
- [Plugin pro VS Code](https://github.com/nvbach91/4IZ268-2024-2025-ZS/wiki/P-Automatick%C3%A1-kontrola-chyb-p%C5%99i-psan%C3%AD-HTML-ve-VS-Code)

## Statický web s více stránkami
- Statický web je web, jehož stránky jsou statické HTML soubory
- Web se skládá z více stránek, každá stránka by měla zobrazovat svůj vlastní obsah
- Každý web má svou vlastní strukturu stránek
- Web musí být provázán navigací (viz dále)

## Typy stránek podle obsahu
- každý web by měl mít domovskou stránku, který leží v kořenu webu
- typy stránek v případě firemního webu jsou např.:
  - o nás
  - produkty/služby
  - kontakty
  - kariéra
  - ochrana osobních údajů
  - obchodní podmínky
  - sponzoři

## Struktura webu je také stromová

![image](https://github.com/nvbach91/nvbach91/assets/20724910/2f5230d8-c1f4-47c7-998a-fc406781d5eb)

- https://eso.vse.cz/~xname/
- https://eso.vse.cz/~xname/submission/
- https://eso.vse.cz/~xname/registration/
- https://eso.vse.cz/~xname/programme/
- https://eso.vse.cz/~xname/programme/speakers/
- https://eso.vse.cz/~xname/programme/schedule/
- https://eso.vse.cz/~xname/about/why-attend/
- https://eso.vse.cz/~xname/about/committee/
- https://eso.vse.cz/~xname/about/past-events/
- https://eso.vse.cz/~xname/about/sponsors/
- ...

## Odkazy a přesměrování
- použití tagu `<a>` (anchor - kotva) a atributu `href` a `target`
- pomocí tohoto tagu vytváříme navigaci pro náš web nebo odkazy na jiný web
```html
<a href="https://www.google.com">Odkaz na google.com</a>
<a href="https://www.google.com" target="_blank">Odkaz na google.com - otevřít v novém okně</a>
<a href="//www.google.com" target="_blank">Odkaz na google.com bez specifikace protokolu</a>

<a href="/~xname/">Odkaz domovskou stránku</a>
<a href="/~xname/">Odkaz domovskou stránku</a>
<a href="/~xname/contact/">Odkaz stránku contact v domovském adresáři</a>
<a href="/~xname/products/">Odkaz stránku products v domovském adresáři</a>
<a href="/~xname/posts/2020-09-27/">Odkaz stránku 2020-09-27 v adresáři post, který je pod domovským adresářem</a>
<a href="2020-09-26">Odkaz stránku 2020-09-26 ve stejném adresáři, ve kterém se nachází současná stránka</a>
<a href="./2020-09-26">Odkaz stránku 2020-09-26 ve stejném adresáři, ve kterém se nachází současná stránka</a>
<a href="../2020-09-26">Odkaz stránku 2020-09-26 v nadřazeném adresáři</a>
<a href="../../2020-09-26">Odkaz stránku 2020-09-26 v adresáři, který se nachází o dva stupně výše</a>
```

## Absolutní odkazy vs relativní odkazy
- absolutní odkazy obsahuje celou adresu protokol + doména + cesta
- relativní odkazy obsahuje cestu k jiné stránce v rámci webu
- je potřeba dbát na kontext, tj. to že vám funguje lokálně neznamená, že bude fungovat i na serveru
- proto je nejbezpečnější používat relativní odkazy - tím zajistíme funkčnost webu v případě migrace na jiný server

## Souborový systém statického webu
```
cvXX/
│   index.html
├───about/
│   │   index.html
│   └───team/
│       │   index.html
│       └───leadership/
│           │   index.html
│           └───board/
│                   index.html
├───assets/
│   ├───css/
│   │       styles.css
│   ├───img/
│   │       pikachu.jpg
│   │       squirtle.jpg
│   │       charmander.jpg
│   │       bulbasaur.jpg
│   └───js/
│           scripts.js
├───contact/
│       index.html
├───events/
│   │   index.html
│   ├───past/
│   │       index.html
│   └───upcoming/
│           index.html
├───news/
│   │   index.html
│   └───2020/
│       │   index.html
│       ├───01/
│       │       index.html
│       ├───02/
│       │       index.html
│       ├───03/
│       │       index.html
│       ├───04/
│       │       index.html
│       ├───05/
│       │       index.html
│       ├───06/
│       │       index.html
│       ├───07/
│       │       index.html
│       ├───08/
│       │       index.html
│       └───09/
│               index.html
└───team/
        index.html
```

![image](https://github.com/nvbach91/nvbach91/assets/20724910/d599531e-3b96-427a-9d28-b580d1102c05)


## Navigace v souborovém systému vs. navigace ve stromové struktuře webu
- tvorba cest k souborům a složkám
  - `.` znamená aktuální adresář
  - `..` znamená adresář nad aktuálním adresářem
  - např. `./events/upcoming/`, `../../about/`, `./img/pikachu.jpg`
- nechť máme následující strukturu složek, vytvořte následující relativní odkazy **bez použití kořenové složky**
  - odkaz ze stránky `contact` na stránku `events`
  - odkaz ze stránky `team` na stránku `past events`
  - odkaz ze stránky `news` na stránku `2020`
  - odkaz ze stránky `news` na stránku `2020/09`
  - odkaz ze stránky `upcoming` na stránku `about`
  - odkaz ze stránky `leadership` na stránku `team`
  - odkaz ze stránky `board` na stránku `upcoming`
  - odkaz ze stránky `about` na soubor `styles.css`
  - odkaz ze stránky `about` na soubor `pikachu.jpg`
  - odkaz ze stránky `past-events` na soubor `styles.css`
  - odkaz ze stránky `past-events` na soubor `bulbasaur.jpg`
  - odkaz ze stránky `leadership` na soubor `styles.css`
  - odkaz ze stránky `leadership` na soubor `squirtle.jpg`
  - odkaz ze stránky `board` na soubor `styles.css`
  - odkaz ze stránky `board` na soubor `charmander.jpg`
- kde se aktuálně nacházím, pokud je následující cesta validní?
  - `./events/upcoming/`
  - `../../about/`
  - `./img/pikachu.jpg`
  - `../2020/01.jpg`
  - `/about/team/leadership/`

## Navigace webu
- Jedná se o seznam navigačních odkazů, který je umístěn v záhlaví nebo menu každé stránky
- Použijeme sémantický tag `<nav>`
```html
<!-- Navigation on page / -->
<nav>
  <a href="./">Homepage</a>
  <a href="./about/">About</a>
  <a href="./contact/">Contact</a>
  <a href="./articles/">Articles</a>
  <a href="./articles/web-development/">Web Development</a>
  <a href="./articles/web-technologies/">Web Technologies</a>
</nav>
```
```html
<!-- Navigation on page /articles/ -->
<nav>
  <a href="../">Homepage</a>
  <a href="../about/">About</a>
  <a href="../contact/">Contact</a>
  <a href="./">Articles</a>
  <a href="./web-development/">Web Development</a>
  <a href="./web-technologies/">Web Technologies</a>
</nav>
```
```html
<!-- Navigation on page /articles/web-development -->
<nav>
  <a href="../../">Homepage</a>
  <a href="../../about/">About</a>
  <a href="../../contact/">Contact</a>
  <a href="../">Articles</a>
  <a href="./">Web Development</a>
  <a href="../web-technologies/">Web Technologies</a>
</nav>
```
- Je patrné, že relativní odkazy v navigaci se mohou lišit v závislosti na tom, na které stránce se navigace nachází

## Nastavení lokálního serveru pro usnadnění vývoje
- Instalace pluginů ve VS Code:

![image](https://user-images.githubusercontent.com/20724910/65823070-9e70d800-e24f-11e9-9f8d-8c1c0f39788e.png)

- **Live Server** - VS Code Plugin, automatické znovunačtení stránky po jakékoliv změně ve zdrojovém souboru - **už nemusíte mačkat Refresh**
  - Ve VS Code si nainstalujte tento plugin
  - Použití:
    - pravý klik na editor a vybrat `Open with Live Server`
    - tím se spustí lokální server a otevře se vám prohlížeč na adrese http://localhost:5500/...
    - první část URL cesty představuje kořenový adresář ve VS Code
    - pro zastavení serveru vyberte `Stop Live Server`

## Automatické formátování zdrojového kódu HTML ve VS Code
- `Alt + Shift + F` nebo pravý klik + vybrat `Format Document`

## Automatická kontrola chyb při psaní HTML on-the-fly
- [Návod](https://github.com/nvbach91/4IZ268-2024-2025-ZS/wiki/P-Automatick%C3%A1-kontrola-chyb-p%C5%99i-psan%C3%AD-HTML-ve-VS-Code)

## Metadata
- data o datech, data popisující o čem je stránka
- nebudou nijak zobrazeny na stránce
- typy metadat: autor, klíčová slova, popis, verze, ...
- do tagu `<head>` napíšeme tag `<meta>` 
- atributy: 
  - `name` - "description", "keywords"
  - `content` - hodnota 

```html
<meta name="keywords" content="school, web development, programming">
<meta name="author" content="Nguyen Viet Bach">
<meta name="description" content="This page is about something awesome!">
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="keywords" content="school, web development, programming">
    <meta name="author" content="Nguyen Viet Bach">
    <meta name="description" content="This page is about something awesome!">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```

## Optimalizace obrázků
- zmenšování rozměru - např. je nesmyslné používat obrázek 4000x5000 na obrazovce 1366x786
- pokud má obrázek velké rozměry, v image editoru (Malování) ho zmenšete na max. 1920x1080 a poté ho optimalizujte v kompresoru (bezeztrátová komprese):
  - https://compressjpeg.com
  - https://compresspng.com

## HTML entity
- pro psaní speciálních znaků (a rezervovaných znaků) v HTML dokumentu
```
&nbsp;    no-break-space  mezera
&gt;      greater than    >
&lt;      less than       <
&quot;    quote           "
&apos;    apostrof        '
&amp;     ampersand       &
&cent;    cent            ¢
&pound;   libra           £
&yen;     japonský Yen    ¥
&copy;    copyright       ©
&reg;     registered      ®
...
```

## Navigační odkaz v rámci stránky
```html
<h2 id="chapter-01">Chapter 01</h2>

...

<a href="#chapter-01">Jump to Chapter 01</a>
```

## E-mailový odkaz
```html
<!-- otevře defaultní mailbox ve Vašem OS a založí nový e-mail určený uvedenému přijemcovi -->
<a href="mailto:nguv03@vse.cz">Email me!</a>

<!-- přihodíme ještě předmět e-mailu -->
<a href="mailto:nguv03@vse.cz?subject=Hello%20Jim">Email me!</a>

<!-- přihodíme i tělo zprávy -->
<a href="mailto:nguv03@vse.cz?subject=Hello%20Jim&body=Greetings">Email me!</a>
```

## Atributy `id` a `class`
- `id` - unikátní identifikátor elementu
- `class` - název třídy elementu - pro výběr elementů v CSS
- používejte smysluplné anglické pojmy, tj. ne `id="x-1"`, `id="x-2"`, ale třeba `id="navigator"`, `id="main-menu"`
- oddělit slova pomocí pomlčky, např. `id="remote-control"`, `class="sale-item"`
- hodnota atributu `id` je unikátní v rámci dokumentu - nesmí se opakovat na více místech
- hodnota atributu `class` není unikátní a může se opakovat
```html
<article class="article" id="article-01">
  <h2 class="article-heading">Lorem ipsum...</p>
  <p class="article-paragraph">Lorem ipsum...</p>
  <p class="article-paragraph">emmet lori...</p>
  <p class="article-paragraph">dolor sit amet...</p>
</article>
```

## Domácí úkol
- Vytvořte HTML5 testovací stránku `/test` (nezapomeňte, že `/test/` je složka, v niž má být soubor `index.html`
  - stránka, kde jsou použity různé tagy: nadpisy různých úrovní, paragrafy, zvýraznění textu, odkazy, obrázky, tabulky, seznamy, semantické tagy, HTML entity, atd.
  - jako plnící text lze použít lorem ipsum
- Vytvořte stránku obsahující několik článků blogu `/blog/`, včetně nadpisů
  - používejte sémantické tagy pro k tomu určené obsahy
  - jako plnící text lze použít lorem ipsum
- Vytvořte stránku s životopisem nějaké známé osobnosti `/resume/`
  - můžete hledat informace o této osobě na internetu
- Vytvořte domovskou stránku `/`
  - zde bude nadpis a navigace s odkazy na všechny 4 vytvořené stránky, včetně této
  - tuto stejnou navigaci vložte i do ostatních stránek, tak aby odkazy fungovaly na všech stránkách
  - vyzkoušejte navigaci proklikem na všech stránkách
- Všechny stránky zvalidujte v HTML validátoru a poté přidejte odkaz pro validaci stránky do každé stránky (viz obr. níže)

![image](https://user-images.githubusercontent.com/20724910/135747967-ed850eaf-6415-4566-95ef-e83fe9586d0c.png)

### Termín odevzdání
- 23:59:59 před dalším cvičením

### Způsob odevzdání
- používejte pouze plain HTML5, bez stylu CSS, bez JS
- nezapomeňte zvalidovat stránky pomocí validátoru - odevzdané stránky nesmějí obsahovat chyby ani warningy
- nahrát stránky na server eso.vse.cz tak, aby byly dostupné pod odkazy, viz [návod](https://github.com/nvbach91/4IZ268-2024-2025-ZS/wiki#server-esovsecz)
  - https://eso.vse.cz/~xname/cv01/
  - https://eso.vse.cz/~xname/cv01/test/
  - https://eso.vse.cz/~xname/cv01/blog/
  - https://eso.vse.cz/~xname/cv01/resume/
- otestovat funkčnost webu jeho zobrazením a proklikem
- vypsat odkazy na tyto stránky do https://github.com/nvbach91/4IZ268-2024-2025-ZS/issues/

<!--
## Bonusový domácí úkol
- Vytvořte další 3 stránky, které představují jednotlivé kapitoly knihy, a 1 stránku, která představuje titulní stranu této knihy
  - Textový obsah stránky musí dávat smysl (nepoužívejte lorem ipsum, můžete hledat text na internetu)
  - Na každé stránce umístěte navigační odkazy do kapitol 1, 2 a 3
  - Každá kapitola musí mít alespoň 3 podkapitoly
  - Každá stránka bude tedy obsahovat 3 úrovně nadpisů: 1 (název knihy), 1.1 (kapitola), 1.1.1 (podkapitola)
  - Používejte vhodné tagy pro název knihy, kapitol a podkapitol
  - Každá kapitola musí mít vlastní Obsah (Table of content) s klikatelnými odkazy na jednotlivé podkapitoly
  - Přidejte Odkaz "zpět na obsah" v každém nadpisu podkapitoly a na konci každé podkapitoly
  - Každá stránka musí obsahovat minimálně 1 tabulku s min. 5 sl. a 10 ř., každá tabulka musí mít vlastní popisek
  - Každá stránka musí obsahovat minimálně 1 obrázek s popiskem
  - Každá stránka musí obsahovat minimálně 1 seznam (kromě ToC)
  - Každá stránka musí obsahovat nějaké HTML entity pro zobrazení speciálních znaků
  - Podkapitoly ukončete horizontální čárou
  - V kódu používejte vhodné sémantické tagy
  - Nesnažte se měnit vzhled stránky ani vzhled textu (kromě pomocí k tomu určených tagů jako `<strong>`, `<em>`)
  - Průběžně si kontrolujte validitu kódu a formátujte kód
  - Na konci každé stránky přidejte footer s odkazem na HTML validátor pro validaci dané stránky

### Způsob odevzdání
- Stránky zveřejňujte na serveru eso pod odkazy
  - https://eso.vse.cz/~xname/cv01/book/
  - https://eso.vse.cz/~xname/cv01/book/chapter1/
  - https://eso.vse.cz/~xname/cv01/book/chapter2/
  - https://eso.vse.cz/~xname/cv01/book/chapter3/
- Odkazy vypište do k tmu vyhrazeného vlákna v https://github.com/nvbach91/4IZ268-2024-2025-ZS/issues/
-->
<!--

- Vytvořte CSS soubor `style.css` a nalinkujte ho ve vytvořených HTML stránek pro změnu stylu
  - Změňte font stránek z patkový na bezpatkový pomocí CSS vlastnosti `font-family` v selektoru `body`
  - Elementům jako nadpis, sekce, paragraf, odkaz, atd. přidejte vhodný atribut `class` s vhodnou hodnotou
  - U nadpisů změňte velikost písma a barvu písma pomocí CSS vlastností `font-size` a `color`
  - Text v paragrafu zarovnejte do bloku pomocí CSS vlastnosti `text-align`
  - U odkazů odstraňte podtržení pomocí CSS vlastnosti `text-decoration` a přidejte barvu pozadí pomocí CSS vlastnosti `background-color`
-->