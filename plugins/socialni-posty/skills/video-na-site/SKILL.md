---
name: video-na-site
description: Postup tvorby krátkého videa na Instagram a Facebook (reel, story, obal) ze záběrů z telefonu přes konektor e-shopu s nástroji social_rozbor_videi, social_navrh_videa, social_render a social_stav_renderu. Drží stejný postup a rubriku kritiky v každé konverzaci o videu, hodnocení 1 až 10 a opravy do 8 a více. Použij, když uživatel chce reel, story nebo video na sítě ze svých záběrů, posílá videa „na socky“, chce sestříhat záběry, upravit náhled videa, zveřejnit hotové video, nebo vloží odkaz na dokument s hotovým videem (rovnou import_social_package, ne prohlížeč). Nepoužívej na obrázkový post bez videa (create_social_image) ani na plán postů na týden (skill plan-postu).
---

# Video na sítě ze záběrů z telefonu

Cíl: z pár záběrů uživatele udělat reel a story, které vypadají profesionálně, drží linku e-shopu a projdou pravidly sítí. Rozhoduje uživatel: ty navrhuješ, kritizuješ a opravuješ, on schvaluje a zveřejňuje.

Značku, fakta o e-shopu a technickou kontrolu dodává konektor. Barvy, písmo ani logo si nevymýšlej a nepiš je do scénáře, šablony je mají. Když konektor nebo jeho nástroje tvorby videa nemáš, řekni to uživateli jednou větou a dál nepokračuj.

## Odkaz na dokument s hotovým videem

Když uživatel vloží odkaz na dokument a chce z něj post, reel nebo story, zavolej rovnou `import_social_package` s tím odkazem. Stránku neotvírej prohlížečem, nečti ji nástrojem na web a nechtěj po uživateli její text: videa, obal a popisky z ní umí vzít jen tenhle nástroj. Když ho mezi načtenými nástroji nevidíš, vyhledej ho podle jména. Pak pokračuj krokem 9.

## Postup

1. **Zadání.** Zjisti, o čem video je (téma, pointa jednou větou), na kdy a kam (reel, story, obojí). Když to uživatel neřekl, navrhni sám podle záběrů a zeptej se jen na to, co z nich nepoznáš.
2. **Nahrání.** `upload_social_media` otevře okno Nahrát. Ať vybere všechny záběry naráz. Dokud okno nahrává, nepokračuj. Na telefonu nebo u velkých videí dej odkaz na stránku; když napíše pokračuj, vezmi dávku z `list_social_uploads` s `davka: posledni`. Video přiložené přímo do chatu konektor nedostane.
3. **Rozbor.** `social_rozbor_videi` s `nahrano_id` všech videí. Projdi archy snímků a ke každému záběru si poznamenej: co se děje, kde je člověk, ruce a hlavní předmět (bod zájmu v procentech z mřížky), kde je záběr ostrý a klidný, co je v obraze, co nesmí ven (obrazovka s objednávkami, čitelná adresa nebo jméno na štítku, tvář člověka, který o natáčení nevěděl, plakát, fotka nebo nápis na zdi, který k e-shopu nepatří). Z toho vyber háček, děj a pointu.
4. **Hudba.** `social_hudba` bez parametrů ukáže knihovnu. Vyber skladbu podle nálady a tempa; stejnou skladbu ve dvou videích po sobě nedávej. Novou skladbu jen na žádost uživatele a na dvakrát: nejdřív odhad, `potvrzeno: true` až po jeho výslovném souhlasu.
5. **Návrh.** `social_navrh_videa` s receptem a sloty:
   - `pribeh` (15 až 20 s, háček, děj, pointa) na příběh s člověkem a postupem, `rychly-strih` (14 až 17 s) na tempo a hodně krátkých záběrů;
   - záběry s `nahrano_id`, úsekem `od`–`do`, rolí (`hook`, `dej`, `detail`, `pointa`) a bodem zájmu; zrychlení jen na chůzi a průchody, ne na tváře;
   - texty podle skillu `texty-postu`, popisek pro Instagram i Facebook (bez popisků nevznikne video k převzetí);
   - obal ze záběru s člověkem nebo s pohybem, jiný snímek než u minulého videa.
   Chyby z odpovědi oprav a pošli znovu. Varování řekni uživateli jako doporučení.
6. **Náhled.** `social_render` s `navrh_id` a `nahled: true`, jen jednou: v Claudovi každé volání otevře nové okno Průběh renderu. Řekni uživateli jednou větou, že video uvidí v okně. Stav zjišťuj nástrojem `social_stav_renderu` s `uloha_id` (okno neotevírá), dokud nevrátí hotový náhled se snímky, nečekej na uživatele. Bez okna (Claude Code, Codex) mu pošli odkaz na stránku s přehrávačem.
7. **Kritika.** Projdi snímky a měření z náhledu podle rubriky níž. Uživateli napiš skóre po kritériích, nálezy s časem a co opravíš. Opravy jsou nový `social_navrh_videa` a nový náhled. Opakuj, dokud celkové skóre není aspoň 8 a nezbývá nález vysoké ani střední závažnosti, nejvýš tři kola; pak řekni, co brání (typicky chybí záběr, který by to spravil, a co natočit).
8. **Plné video.** V Claudovi ho spouští uživatel tlačítkem Použít v okně, klidně než dopíšeš odpověď. Netvrď, že ještě neběží, že ho pustíš ty nebo že čeká na jeho souhlas, a napiš, ať klikne na Použít, až bude spokojený.
   - Sám ho spusť (`social_render` s `nahled: false`), jen když si o něj uživatel řekne v chatu a stav náhledu nehlásí `plne_video`.
   - Běží několik minut a v Claudovi ho hlídá a převezme okno. Odpověď ukonči a na stav se neptej, dokud se uživatel neozve.
   - Bez okna ho spusť po souhlasu s náhledem, volej `social_stav_renderu` až do konce a hotové video převezmi jedním `social_render` s `uloha_id`.
   Převzaté video má `nahrano_id` reelu, story a obalu a popisky.
9. **Návrh postu.** `stage_social_post`: reel (`typ: reel`, `nahrano_id`, `obal_nahrano_id`, popisky), story zvlášť (`typ: story`, bez textů). Ukaž náhled.
10. **Zveřejnění.** `publish_social_post` jen po výslovném souhlasu s konkrétním návrhem, každý návrh zvlášť, nikdy ve stejné odpovědi jako náhled. Na pozdější čas `schedule_social_post` (skill `plan-postu`). Video se zveřejňuje na pozadí: výsledek s odkazy vrátí další volání se stejným `navrh_id` za pár minut.

Když nástroj tvorby videa odpoví, že služba teď nejde, řekni uživateli jednou větou, ať to zkusí za chvíli. Technické podrobnosti neříkej.

## Rubrika kritiky

Každé kritérium hodnoť 1 až 10 a nálezy dej se závažností (vysoká, střední, nízká), časem a důkazem (který snímek, které měření). Pravidla značky (barvy, písmo, logo, zóny) jsou doporučení, rozhoduje uživatel.

| Kritérium | Na co se díváš | 8 a více znamená |
|---|---|---|
| Háček (0 až 1,5 s) | snímky 0; 0,5; 1 a 1,5 s | člověk nebo pohyb od prvního snímku, ne statický záběr; do 1,5 s je jasné, o čem video je; text se přečte do 1,5 s |
| Čitelnost na telefonu | snímky s textem v půlce zobrazení, představ si je na šířku 360 px | každý text se přečte za dobu zobrazení, nejvýš 2 řádky, kontrast proti pozadí, nic u okraje |
| Text mimo to podstatné | obdélník textu proti bodu zájmu | text nekryje tvář, ruce, produkt ani to, na čem stojí pointa |
| Bezpečné zóny | měření zón z náhledu | text a logo mimo lišty aplikace nahoře, vpravo i dole, v reelu i ve story |
| Rytmus | délky záběrů, střihy proti dobám hudby | záběry 0,8 až 2,5 s, střih na dobu, žádný záběr dvakrát, nic neprobliká ani neškube |
| Konec | poslední 2 s | nestojí: pohyb, přiblížení nebo karta s výzvou; hudba nedozní před koncem |
| Pravdivost | záběry proti textům a popisku | ukazuje skutečné zboží a skutečnou práci, texty nic neslibují nad záběry, nic netvrdí o čase nebo místě, které záběry nedokládají |
| Texty | skill `texty-postu` | krátké, česky, v tónu e-shopu, vtip pochopitelný bez zvuku, popisky hotové k vložení |
| Zvuk | měření hlasitosti z náhledu | hlasitost podle normy sítí, hudba bez děr, původní zvuk tam, kde nese moment; poslech je na uživateli, řekni mu to |

Nejčastější nálezy a oprava:
- Háček nad statickým záběrem bez člověka: na začátek dej záběr s pohybem nebo rukama, text háčku hned od prvního snímku.
- Text dole přes ruce nebo produkt: posuň bod zájmu záběru nebo zvol jiný záběr pod text.
- Pointa stojí na nápisu v záběru, který na telefonu nejde přečíst: dej ho do textu.
- V pozadí je plakát, obrazovka nebo štítek, který nesmí ven: zvol jiný úsek záběru, nebo ho vyřízni bodem zájmu a přiblížením.
- Konec stojí: poslední záběr s pohybem nebo karta s výzvou.
- Video tvrdí víc, než záběry ukazují: přepiš text, ne záběry.
