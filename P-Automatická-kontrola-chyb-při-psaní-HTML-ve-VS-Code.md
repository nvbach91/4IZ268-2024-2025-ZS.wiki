## Automatická kontrola chyb při psaní HTML ve VS Code
- nainstalujte si ve VS Code Plugin - [HTMLHint](https://marketplace.visualstudio.com/items?itemName=mkaufman.HTMLHint)
- v kořenové složce si vytvořte soubor `.htmlhintrc` a s následujícím obsahem:
```json
{
  "attr-lowercase": true,
  "attr-unsafe-chars": true,
  "attr-value-double-quotes": true,
  "attr-value-not-empty": false,
  "attr-no-duplication": true,
  "attr-whitespace": true,
  "attr-no-unnecessary-whitespace": true,
  "doctype-first": true,
  "doctype-html5": true,
  "tag-pair": true,
  "tag-self-close": false,
  "tagname-lowercase": true,
  "spec-char-escape": true,
  "src-not-empty": true,
  "title-require": true,
  "alt-require": true,
  "style-disabled": true,
  "inline-style-disabled": true,
  "inline-script-disabled": true,
  "space-tab-mixed-disabled": true,
  "id-class-ad-disabled": true,
  "id-unique": true,
  "href-abs-or-rel": false,
  "html-lang-require": true,
  "space-tab-mixed-disabled": "space"
}
```
- poté automatická kontrola chyb začne fungovat

![image](https://user-images.githubusercontent.com/20724910/65822992-09211400-e24e-11e9-9c13-418ebf870080.png)

- tento plugin nezachytává úplně všechny chyby 
- HTML validátor https://validator.w3.org/ lze také instalovat jako plugin v VS Code

![image](https://user-images.githubusercontent.com/20724910/211028523-94b7115c-ad28-4ef7-ad08-56954a518170.png)

![image](https://user-images.githubusercontent.com/20724910/211028883-01854f11-0467-4790-baea-3399d1f951ec.png)


![image](https://user-images.githubusercontent.com/20724910/66257497-52b3b680-e79a-11e9-8049-0063993e0855.png)
