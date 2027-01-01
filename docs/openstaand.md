# Openstaand

Wat nog moet gebeuren voordat en nadat de site live gaat. Vink af wat klaar is en verwijder het bij de volgende opruimronde.

## Team en inhoud

- [x] Frederik, Jochem en Robert lezen hun personage en geven akkoord. Vervangen door het groepsakkoord van 15 november (zie [toestemming.md](toestemming.md)).
- [ ] Het echte contactadres voor het formulier kiezen. (Waar het team speelt en hoe je meedoet, staat op de site.)
- [ ] De licentie bevestigen (zie [LICENSE.md](../LICENSE.md)) of een andere kiezen.
- [ ] Besluiten of de naam Decisive Outcomes goed genoeg te onderscheiden is van bestaande bedrijven met een vergelijkbare naam.
- [ ] Een besloten plek kiezen voor toestemmingen bij foto's, buiten de repo.

## Hosting en techniek

- [ ] Controleren of de hosting PHP 8 heeft en Apache-modules voor `mod_rewrite`, `mod_headers` en compressie (`mod_deflate` of Brotli).
- [x] Vaststellen of er SFTP is of alleen FTPS: er is SFTP, met gebruiker en wachtwoord.
- [x] De GitHub Secrets voor de deploy invullen en `DEPLOY_PATH` zetten (`.`, de root).
- [ ] Bij Strato het domein laten wijzen naar `/public/`.
- [ ] De half geüploade map `decisiveoutcomes/` op de server weggooien.
- [ ] Op de server de oude mappen weggooien die sinds de router (13 november 2026) niet meer worden gebruikt: in `public/` alles onder `newsroom/`, `inzichten/` behalve `feed.php`, de submappen van `diensten/` en `sectoren/`, en in `content/` alle `.php`-bestanden. De deploy verwijdert niets; de oude bestanden doen niets meer, maar horen er niet te staan.
- [ ] Het teamadres voor het formulier kiezen en `includes/config.php` op de server zetten.
- [ ] SPF, DKIM en DMARC instellen voor het afzenderadres van het formulier.
- [ ] HTTPS-certificaat en de redirects naar `https://decisiveoutcomes.nl/` controleren.
- [ ] Beheergegevens vastleggen buiten de repo: waar het domein en de hosting zijn ondergebracht en wie toegang heeft. Gebruik een wachtwoordkluis of een besloten document.

## Website bouwen

- [x] Eerste versie van de website gebouwd (10 november 2026): alle pagina's uit de sitemap, contactformulier, feed, sitemap.xml, `.htaccess` en deploy-workflow.
- [ ] Concept-teksten op de website nalezen. Alle teksten zijn door Claude geschreven op basis van de canon; vooral de bestuursbio's moeten langs de teamleden (zie [toestemming.md](toestemming.md)).
- [ ] De elf inzichten in de newsroom nalezen (concepten van Claude). Actuele berichten verouderen: kijk eens per kwartaal of ze nog kloppen.
- [x] Echte informatie voor *Meedoen met het airsoftteam* op Werken bij.
- [ ] Privacyverklaring laten controleren, vooral de bewaartermijn (nu: uiterlijk een jaar) en de grondslag.
- [x] Besluiten of het verhaal als pagina *Ons verhaal* op de site komt: ja, als verkorte corporate versie (11 november 2026).
- [ ] De uitgebreide teksten van 11 november nalezen: divisies, sectoren, Over ons, *Ons verhaal*, Ethiek, Investor relations (jaarverslag 2025), Wereldwijd, Werken bij en de persberichten.
- [ ] De drie nieuwe hoofdstukken (7, 10 en 14) laten lezen door Frederik, Jochem en Robert; ze spelen er alle drie een rol in.
- [x] Chef Marcel op de website: op de divisiepagina van Decisive Hospitality, in *Ons verhaal* en in de casestudy over Kinshasa (20 november 2026).
- [ ] Op de server: `includes/config.php` aanmaken (zie `config.example.php`).
- [ ] Eventueel een professionele vectorversie (SVG) van het logo laten maken. Tot die tijd gebruiken we de originele PNG.
- [x] De lijniconen per divisie ontwerpen.
- [x] De lettertypes Oswald en Source Sans 3 downloaden, beperken tot de Latijnse tekenset en de OFL-licentiebestanden meenemen.
- [x] `HOME-01` en twaalf andere beelden uit [beeldtaal.md](../website/beeldtaal.md) gemaakt en geplaatst (10 november 2026).
- [x] Tactische beelden (`DIEN-01`, `HOME-02`, `TACT-01` t/m `03`) en de vier portretten van de raad van bestuur gemaakt en geplaatst.
- [x] Beelden voor de dertien inzichten (`NEWS-01` t/m `13`), met `og:image`. Een nieuw inzicht krijgt voortaan meteen een eigen beeld.
- [x] Beelden `NEWS-14` t/m `17` voor de vier nieuwe persberichten (11 november 2026). Bij `NEWS-14` is een verminkt merkembleem weggeretoucheerd.
- [x] Beeld `NEWS-21` voor het persbericht over de begroting van Bonaire (11 december 2026), gemaakt met `gemini-nano-banana-2.1` in 2K met HOME-01 als referentie.
- [x] Beeld `NEWS-22` voor het persbericht over de peperballen (1 januari 2027), gemaakt met `gemini-nano-banana-2.1` in 2K met HOME-01 als referentie.
- [ ] De nieuwe financiële informatie op Investor relations nalezen (15 november 2026): wisselkoers, meerjarenoverzicht, divisies, balans. De bedragen zijn verzonnen; controleer of ze bij het verhaal passen.
- [ ] Begin januari 2027: de boekingen uit de persberichten van 2026 verwerken in het meerjarenoverzicht, de divisiecijfers en een jaarverslag 2026 op Investor relations. *Lopend boekjaar* toont dan 2027.
- [ ] De HTML van alle pagina's door de W3C-validator halen. Op 11 november is alleen een eigen structuurcontrole gedaan.
- [x] `OVER-02` (de laarzen) staat op Over ons, bij de kernwaarden.
- [x] Het colofon, de privacyverklaring en de disclaimer schrijven. Deze teksten zijn echt, geen satire.
- [x] De GitHub Actions-workflow voor de deploy.
- [ ] Het persbericht over de renminbi (15 november 2026) noemt nog de vaste koers van R$ 1 = US$ 1,4609. De koers beweegt sinds dezelfde dag; eventueel een rectificatie door Annelies.

## Mastodon

- [ ] Op mastodon.nl een applicatie maken voor @decisiveoutcomes (Voorkeuren › Ontwikkelen) met de scopes `read:accounts`, `read:statuses` en `write:statuses`, en het token als GitHub Secret `MASTODON_TOKEN` zetten. Daarna plaatst de eerstvolgende deploy de vijf posts.
- [ ] Naam, bio en avatar van het account instellen, met een duidelijke vermelding dat het satire is over een verzonnen bedrijf, zoals de disclaimer op de site. Controleer de regels van mastodon.nl voor zulke accounts.
- [ ] Na de eerste deploy met token: kijken of de vijf posts in de goede volgorde staan en of de kaarten het beeld tonen.

## Later

- [ ] Na akkoord van alle vier: besluiten of de silhouetportretten worden vervangen door echte foto's.
- [ ] De map `events/`: patch-ontwerp, callsigns en templates.
- [ ] Webmentions, als dat kan zonder externe afhankelijkheid.
- [ ] De eerste vier commits opschonen (vermelding van Claude eruit). Dit vraagt een force-push op `main`; doe je dat zelf, zie de opdracht in het gesprek van 10 november.

