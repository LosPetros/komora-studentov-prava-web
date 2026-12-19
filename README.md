# Komora študentov práva: návrhy webu

Tri dizajnové návrhy prezentačnej stránky pre spolok Komora študentov práva. Ide o čisté HTML, CSS a JS bez build kroku. Každý variant je jeden súbor.

| Variant | Súbor | Pre koho |
| --- | --- | --- |
| **Pečať** (odporúčaný) | `pecat/index.html` | Inštitúcie, školy, partneri. Ostré hrany, vykanie. Prepínač 5 farebných schém a hrán (ikona palety v hlavičke). |
| **Paragraf** | `paragraf/index.html` | Stránka členená ako zákon (§, odseky, písmená), zlatá pečať z Facebooku. |
| **Plagát** | `plagat/index.html` | Študenti. Celá červená, veľké písmo, tykanie. |

`index.html` v koreni je rozcestník s náhľadmi všetkých troch variantov.

## Spustenie

Stačí otvoriť `index.html` v prehliadači, alebo spustiť lokálny server:

```bash
python -m http.server 8000
```

## Komu je web určený

1. **Inštitúcie a partneri** (Kancelária NR SR, Kancelária prezidenta, súdy, advokátske kancelárie): rozhodujú, či spolok pustia dnu. Hľadajú dôveryhodnosť a jasný kontakt.
2. **Školy a organizácie**: chcú vedieť, čo spolok ponúka a ako si objednať workshop.
3. **Študenti**: väčšinou prídu z Instagramu a na webe si overia, že spolok je seriózny.

Preto je odporúčaný variant Pečať. Študentov ďalej najlepšie zasiahne Instagram.

## Čo treba doplniť pred spustením

- [ ] **Fotky**: všetky sivé rámiky s ikonou fotoaparátu. V ukážke sa dá kliknúť na rámik a vložiť vlastnú fotku, ale zobrazí sa iba v prehliadači. Na ostrú verziu treba fotky uložiť do priečinka (napr. `img/`) a nahradiť `<label class="slot">` za `<img>`.
- [ ] **Odkazy na sociálne siete**: teraz vedú na `instagram.com/`, `facebook.com/` a `linkedin.com/`. Treba doplniť presné adresy profilov.
- [ ] **E-mail**: `info@komorastudentov.sk` je len návrh. Doména `.sk` stojí približne 5 až 15 € ročne podľa registrátora.
- [ ] **Kontaktný formulár**: teraz správu nikam neposiela, iba ukáže poďakovanie. Najjednoduchšie je napojiť ho na službu ako [Formspree](https://formspree.io) alebo [Web3Forms](https://web3forms.com) (bezplatný plán stačí). Stačí doplniť `action` a upraviť `submit` handler.
- [ ] **Témy workshopov**: „Písanie podaní“, „Rétorika“ a ďalšie sú ukážkové. Treba ich nahradiť skutočnými.
- [ ] **Logo**: pečať je prekreslená do SVG podľa loga z Instagramu. Ak máte originál vo vektore, môžete ju ním nahradiť.

## Hosting zadarmo

Keďže je to statický web, môže bežať zadarmo na **GitHub Pages**: Settings → Pages → Deploy from branch `main`. Vlastnú doménu nastavíte v tej istej sekcii (Custom domain) a u registrátora pridáte DNS záznam podľa [návodu GitHubu](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Technické poznámky

- Písma sa načítavajú z Google Fonts: Schibsted Grotesk (Pečať), Cormorant Garamond a Hanken Grotesk (Paragraf), Archivo (Plagát). Všetky podporujú slovenskú diakritiku.
- Ikony sú z [Phosphor Icons](https://phosphoricons.com).
- Pečať aj Paragraf majú svetlý aj tmavý režim podľa nastavenia systému. Plagát je zámerne vždy červený.
- Pri zapnutom „obmedziť pohyb“ (prefers-reduced-motion) sa animácie vypnú.
