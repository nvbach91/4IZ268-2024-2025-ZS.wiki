- Tento postup vyžaduje znalost v použití příkazového řádku
- V návodu se vyskytují placeholdery:
  - `<USERNAME>` nahraďte svým GitHub `username`
  - `<XNAME>` nahraďte svým školním `xname`

## Příprava
- Nainstalujte si Git ve svém PC - https://git-scm.com/downloads
- Ujistěte si, že příkaz `git` je připraven k použití v příkazovém řádku
- Naklonujte si tento repozitář k sobě v CMD pomocí příkazu
  - `git clone https://<USERNAME>@github.com/nvbach91/4IZ268-2024-2025-ZS.git` 
  - `cd 4IZ268-2024-2025-ZS`
- Vytvořte si vlastní branch s názvem `<XNAME>-sp2` pomocí příkazu
  - `git checkout -b <XNAME>-sp2`
- Vytvořte si složku `sp2` a vložte ji do složky `./www/<XNAME>/`

## Odevzdání
- Do složky `sp2` vložte svou práci
- Potvrďte změny pomocí příkazů
  - `git add -A`
  - `git commit -m "some commit message"`
- Změny odešlete na GitHub pomocí příkazu
  - `git push --set-upstream origin <XNAME>-sp2`
- Ověřte si, že tato nová branch byla úspěšně vytvořena na odkaze `https://github.com/nvbach91/4IZ268-2024-2025-ZS/tree/<XNAME>-sp2` společně s odevzdanými soubory ve složce `/www/<XNAME>/sp2/`
- Ze této branch si vytvořte Pull Request
  - do názvu Pull Requestu napište `<XNAME>-sp2`
  - do komentáře vložte odkaz na běžící aplikaci na internetu (eso server)
  - případně si prohlížejte změny oproti předchozí odevzdané verzi

![image](https://github.com/nvbach91/nvbach91/assets/20724910/e1013bc0-3973-4bbb-a1a0-8cd0c7c76083)

- Poté bude aktuální verze práce řádně odevzdána. Veškeré komunikace týkající se SP mezi vyučujícím a studentem budou probíhat v rámci tohoto Pull requestu.

## Průběh opravy prací
- Vyučující bude psát komentáře přímo do zdrojového kódu v rámci Pull Requestu po oznámení studenta (24h před zahájením obhajoby projektu)
- Sledujte průběh opravy a případně zareagujte na podněty vyučujícího (GitHub Vám bude posílat notifikace)

## Pokračování ve vývoji a odevzdání dalších verzí nebo oprav
- Pro další změny a nahrávání dalších verzí projektu je potřeba znova provést příkazy:
  - `git checkout <XNAME>-sp2` - přepínání se na branch `<XNAME>-sp2`, pokud nemáte aktivní branch `<XNAME>-sp2` v lokální repo
  - `git add -A` - přidávat všechny změny
  - `git commit -m "more changes"` - potvrdit změny
  - `git push`  - poslat potvrzené změny