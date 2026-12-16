# Olomoucká sportovní akademie karate – web

## Nasazení na GitHub Pages
1. Vytvořte nový veřejný GitHub repozitář a nahrajte **obsah této složky** do kořene repozitáře.
2. V **Settings → Pages** nastavte **Deploy from a branch**, větev **main**, složku **/(root)** a uložte.
3. V Settings → Pages můžete připojit vlastní doménu. DNS nastavte podle aktuálních pokynů GitHub Pages a zapněte HTTPS.
4. Upravte v `index.html` odkaz `https://www.facebook.com/` na skutečnou stránku akademie; kontaktní e-mail a názvy partnerů už jsou doplněné; jejich loga lze doplnit později.

## Jeden administrátor a aktuality
- Administrace: `https://VAŠE-DOMÉNA/admin.html`.
- Admin zadá repozitář `uživatel/repozitář`, větev `main` a svůj **GitHub fine-grained personal access token** omezený pouze na tento repozitář s oprávněním **Contents: Read and write**.
- Po vyplnění titulku, data a textu tlačítko Publikovat zapíše příspěvek do `posts.json` pomocí GitHub API. Web aktuality automaticky načítá z tohoto souboru.
- Token se neukládá v localStorage ani v souborech webu; musí se při další návštěvě zadat znovu. Není to klasické přihlášení jménem a heslem. Stránka `admin.html` je veřejně viditelná, ale bez platného tokenu nelze publikovat.
- Pro pohodlnější přihlašování bez tokenu je později vhodné doplnit externí CMS s OAuth nebo vlastní backend. Nikdy nevkládejte GitHub token do HTML/JS ani do repozitáře.
- Příspěvky jsou veřejné, proto nevkládejte citlivé údaje o dětech bez oprávnění.

## Soubory
- `index.html` – web
- `style.css` – vzhled
- `script.js` – zobrazení aktualit
- `posts.json` – seznam příspěvků
- `admin.html`, `admin.js` – publikování příspěvků
- `assets/logo.png` – dodané logo

Web je statický a nepotřebuje databázi ani placený hosting.
