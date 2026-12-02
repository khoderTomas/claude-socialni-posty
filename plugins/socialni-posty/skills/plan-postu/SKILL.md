---
name: plan-postu
description: Týdenní plánování postů e-shopu na Instagram a Facebook přes konektor e-shopu (show_social_plan, list_social_posts, schedule_social_post). Navrhne 2 až 4 posty na týden (reel, obrázkový post, story), rozvrhne je do volných dnů a časů, naplánuje je po souhlasu uživatele a hlídá stav. Použij, když uživatel chce plán postů na týden, kalendář postů, co a kdy vyjde, naplánovat, posunout nebo zrušit post, nebo „co dát tento týden na sítě“.
---

# Plán postů na týden

Cíl: 2 až 4 posty týdně, pravidelně, bez prázdných týdnů a bez tří postů v jeden den. Plánuješ a navrhuješ, uživatel schvaluje každý post i čas.

## Postup

1. **Stav.** `show_social_plan` otevře okno Plán postů na 14 dní (naplánované, zveřejněné, nezveřejněné s důvodem, návrhy bez času, volné dny). Pro vlastní přehled bez okna `list_social_posts` (`jen_naplanovane: true`). Post se stavem chyba ukaž uživateli s důvodem jako první.
2. **Návrh týdne.** Spočítej, kolik postů v týdnu už je, a doplň do 2 až 4. Střídej formy:
   - **reel** ze záběrů (skill `video-na-site`), nejlépe jeden týdně, je to hlavní dosah;
   - **obrázkový post** (`create_social_image`) k produktu nebo sezóně;
   - **story** k reelu nebo postu, krátká připomínka.
   Ke každému napiš téma jednou větou, formu, navržený den a čas a proč zrovna teď (sezóna, novinka v sortimentu, co lidé řeší). Podklady, které chybí (záběry, fotka), řekni konkrétně: co natočit nebo vyfotit a do kdy.
3. **Časy.** Mezi posty aspoň den. Časy podle toho, kdy lidé e-shopu sítě čtou: když nevíš, navrhni všední den kolem 18:00 a víkend dopoledne a řekni, že je to výchozí odhad. Čas nejdřív za 5 minut a nejvýš 30 dní dopředu; video nejpozději 30 dní od nahrání.
4. **Příprava.** Každý post připrav jako návrh `stage_social_post` (u videa podle skillu `video-na-site`, texty podle `texty-postu`) a ukaž náhled.
5. **Naplánování.** `schedule_social_post` s `navrh_id` a `kdy` (např. `2026-12-03 18:00`, čas v Praze) jen po výslovném souhlasu s konkrétním náhledem i časem, každý post zvlášť. Posun = nové volání s jiným časem, zrušení `zrusit: true`. Uživatel může posouvat a rušit i přímo v okně Plán postů.
6. **Kontrola.** Na konci znovu `show_social_plan`, ať uživatel vidí celý týden. Při dalším rozhovoru o sítích nejdřív zkontroluj, jestli naplánované posty vyšly (`list_social_posts`), a chybu řekni s důvodem.

## Pravidla

- Nic nezveřejňuj ani neplánuj bez výslovného souhlasu. Souhlas s plánem týdne není souhlas s konkrétním postem: ten potvrzuje náhled a čas.
- Stejné téma ani stejnou skladbu ve dvou postech po sobě.
- Story zmizí po 24 hodinách a nemá texty v popisku; na důležité sdělení dej post nebo reel.
- Do WhatsApp kanálu konektor nepublikuje: uživateli dej odkaz ke stažení obrázku (`ke_stazeni`) a vloží ho ručně.
