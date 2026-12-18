# U Gajdoša — portfolio GLSTK Studio

Samostatná statická webstránka v slovenčine. Všetky obrázky a fonty sú lokálne. Web funguje aj bez internetu. Na lokálne otvorenie použite index.html; CMS potrebuje hosting a internet.

## Oravský jedálny lístok
Menu sa generuje z content/site.json. Kniha má presne tri stránky: hlavné jedlá, ďalšie jedlá (polievky, dezerty a ostatné kategórie) a nápoje. Na desktope má ilustrované vnútorné dosky a aktívnu pravú stranu, na mobile jednu aktívnu stranu. Pri príchode k menu sa otvorí; každá kategória sa listuje samostatne. Podporuje tlačidlá, výber kategórie, šípky klávesnice, dotykové listovanie a obmedzené animácie. Bez JavaScriptu zostávajú položky menu zobrazené.

## GitHub + Netlify
1. Rozbaľte ZIP a vložte **obsah** projektu (index.html, assets, admin, content, scripts a netlify.toml) do vlastného GitHub repozitára.
2. V Netlify importujte repozitár. Build príkaz je `node scripts/build.cjs`, Publish directory je `.`. Sú v netlify.toml. Build generuje index.html z content/site.json; zmeny v CMS sa tak nasadia automaticky.
3. V admin/config.yml nahraďte YOUR_GITHUB_USERNAME/YOUR_REPOSITORY názvom svojho repozitára, ak sa nenastaví automaticky pri builde. Backend používa GitHub OAuth.
4. Pre prístup cez /admin/ treba nastaviť GitHub OAuth autentifikáciu (napríklad vhodným podporovaným OAuth providerom) v hostingu podľa dokumentácie https://decapcms.org/docs/github-backend/ . Pri OAuth nastavte callback podľa konkrétneho providera; bez neho prihlásenie nebude fungovať. Secret nikdy nevkladajte do verejného repozitára.
5. Otvorte domenu/admin/ a po prihlásení upravujte obsah, jedlá, ceny, obrázky, otváracie hodiny a galériu. Po uložení sa zmena zapíše do GitHubu, následne Netlify vytvorí nový index.

Projekt je ukážkový: prevádzka, menu, ceny a vizualizácie sú fiktívne. Rezervácia nič neposiela a neukladá. Alergény sú iba ukážka; pre skutočnú prevádzku ich musí potvrdiť reštaurácia.

Vizuály: nové AI ilustratívne fotografie drevenice, interiéru, halušiek, pirohov a pečeného kolena (vygenerované nástrojom ImageGen s dôrazom na realistické cestovateľské a gastronomické fotografie); doplnené staršími ukážkovými zábermi z pôvodnej verzie. Fonty Fraunces a DM Sans, licencie v assets/fonts.
