# Sociální posty pro Clauda

Doplněk do Clauda s jednotným postupem pro videa a posty e-shopu na Instagram a Facebook. Každá konverzace o videu drží stejný postup a stejné hodnocení kvality.

Co v něm je:

- **video-na-site**: od nahrání záběrů přes rozbor, návrh a náhled po zveřejnění na pokyn. Náhled Claude hodnotí rubrikou 1 až 10 (háček, čitelnost na telefonu, text mimo tvář a produkt, rytmus, konec, pravdivost, texty, zvuk) a opravuje do 8 a více.
- **plan-postu**: plán 2 až 4 postů na týden, rozvržení do dnů a naplánování po vašem souhlasu.
- **texty-postu**: pravidla textů. Nejvýš dva řádky, bez cen a slev, nejvýš jeden vykřičník.

Doplněk neobsahuje značku ani údaje e-shopu. Barvy, logo, písmo a fakta dodává konektor e-shopu, bez něj doplněk nic nevytvoří.

## Instalace

1. V Claudovi otevřete **Customize > Plugins**, zvolte **Add > Add marketplace** a vložte `khoderTomas/claude-socialni-posty`.
2. V nabídce doplňků přidejte **socialni-posty**.
3. V **Settings > Capabilities** zapněte **Code execution and file creation**. Bez toho Claude postupy z doplňku nepoužije.
4. U marketplace zapněte **Sync automatically**, nové verze pak přijdou samy.

Vyzkoušení: napište do nového chatu „Chci reel ze svých záběrů“. Claude otevře okno pro nahrání a pokračuje podle postupu.

## Pro správce

Zdroj leží v repozitáři výroby ve složce `plugin/`, tohle repo je jeho zveřejněná kopie. Úpravy dělejte tam, ne tady. Každá změna zvedá `version` v `plugins/socialni-posty/.claude-plugin/plugin.json`, jinak ji Claude nenačte.

Licence MIT.
