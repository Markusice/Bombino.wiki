| 1. | A játék elindítása |
|:--:|--------------------|
| AS A | Játékos |
| I WANT TO | Elindítani a játékot |
|  |  |
| GIVEN | A játék telepítve van az eszközön, de még nem fut |
| WHEN | Elindítom a játékot |
| THEN | A játék elkezd futni, megjelenik a főmenü |

| 2. | Új játék indítása |
|:--:|-------------------|
| AS A | Játékos |
| I WANT TO | Új játékot kezdeni |
|  |  |
| GIVEN | A főmenüben vagyok |
| WHEN | Rákattintok a Play gombra |
| THEN | Megjelenik egy ablak, ahol választhatok a New Game és Load Game gombok közül |
| GIVEN | Megjelent egy ablak, ahol választhatok a New Game és Load Game gombok közül |
| WHEN | Rákattintok a New Game gombra |
| THEN | Megjelenik egy ablak, ahol beállíthatom a játékosok és játszmák számát, illetve kiválaszthatom a játéktérképet |
| GIVEN | Megjelent egy ablak, ahol beállíthatom a játékosok és játszmák számát, illetve kiválaszthatom a játéktérképet |
| WHEN | Megadom a szükséges adatokat minden egyes mezőnél |
| THEN | Elkezdődik egy új játék a megadott játékosszámmal, játéktérképpel és játszmák számával |

| 3. | Mentett játék betöltése |
|:--:|-------------------------|
| AS A | Játékos |
| I WANT TO | Egy mentett játékot betölteni |
|  |  |
| GIVEN | A főmenüben vagyok |
| WHEN | Rákattintok a Play gombra |
| THEN | Megjelenik egy ablak, ahol választhatok a New Game és Load Game gombok közül |
| GIVEN | Megjelent egy ablak, ahol választhatok a New Game és Load Game gombok közül |
| WHEN | Rákattintok a Load Game gombra |
| THEN | Megjelenik egy ablak, ahol a mentett játékokat választhatom vagy törölhetem ki |
| GIVEN | Megjelent egy ablak, ahol a mentett játékokat választhatom vagy törölhetem ki |
| WHEN | Kiválasztom az általam betölteni kívánt mentést |
| THEN | Betöltődik a kiválasztott játék |

| 4. | Mentett játék törlése |
|:--:|-----------------------|
| AS A | Játékos |
| I WANT TO | Egy mentett játékot törölni |
|  |  |
| GIVEN | A főmenüben vagyok |
| WHEN | Rákattintok a Play gombra |
| THEN | Megjelenik egy ablak, ahol választhatok a New Game és Load Game gombok közül |
| GIVEN | Megjelent egy ablak, ahol választhatok a New Game és Load Game gombok közül |
| WHEN | Rákattintok a Load Game gombra |
| THEN | Megjelenik egy ablak, ahol a mentett játékokat választhatom vagy törölhetem ki |
| GIVEN | Megjelent egy ablak, ahol a mentett játékokat választhatom vagy törölhetem ki |
| WHEN | Kiválasztom az általam kitörölni kívánt mentést |
| THEN | Kitörlődik a mentés |

| 5. | Testreszabható vezérlés beállítása |
|:--:|------------------------------------|
| AS A | Játékos |
| I WANT TO | Testreszabni a játékkarakterem vezérlését |
| SO THAT | Megváltozik a Player 1 irányítása |
|  |  |
| GIVEN | Főmenüben vagyok |
| WHEN | Rányomok a Settings gombra |
| THEN | Megjelenik egy ablak, ahol választhatok Player 1, Player 2 és Player 3 közül |
| GIVEN | Megjelent egy ablak, ahol választhatok Player 1, Player 2 és Player 3 közül |
| WHEN | Rákattintok a Player 1-re |
| THEN | Megjelenik a Player 1-re vonatkozó billentyűzetkiosztás egy ablakban |
| GIVEN | Megjelent a Player 1-re vonatkozó billentyűzetkiosztás egy ablakban |
| WHEN | Megváltoztatom a Player 1 vezérlését |
| THEN | Felülíródik a Player 1 vezérlése |

| 6. | Kilépés a játékból a főmenün keresztül |
|:--:|----------------------------------------|
| AS A | Játékos |
| I WANT TO | Kilépni a játékból |
|  |  |
| GIVEN | Főmenüben vagyok |
| WHEN | Rányomok az Exit Game gombra |
| THEN | A játék futása megáll, bezáródik az ablak |

| 7. | A játék megállítása játék közben |
|:--:|----------------------------------|
| AS A | Játékos |
| I WANT TO | Kilépni a játékból |
|  |  |
| GIVEN | Egy éppen futásban lévő játékban vagyok |
| WHEN | Rányomok a billentyűzeten az Escape gombra |
| THEN | Megjelenik a Pause ablak, ahol két opció jelenik meg: a Resume és a Save & Exit |

| 8. | A játék megszakítása és elmentése az adott állapotban |
|:--:|-------------------------------------------------------|
| AS A | Játékos |
| I WANT TO | Megszakítani és elmenteni az adott játék állapotát |
| SO THAT | Később folytatni tudjam, a főmenüből betöltve |
|  |  |
| GIVEN | Egy le nem játszott játékban vagyok |
| WHEN | Rányomok a billentyűzeten az Escape gombra |
| THEN | Megjelenik a Pause ablak, ahol két opció jelenik meg: a Resume és a Save & Exit |
| GIVEN | Megjelent a Pause ablak, ahol két opció jelenik meg: a Resume és a Save & Exit |
| WHEN | Rákattintok a Save & Exit gombra |
| THEN | A főmenübe kerülök, a játék megszakad, és az adott állapot mentésre kerül |

| 9. | A játék elindítása a megállítását követően |
|:--:|--------------------------------------------|
| AS A | Játékos |
| I WANT TO | Elindítani a játékot a megállítást követően |
| SO THAT | Folytathatom tovább a játékot |
|  |  |
| GIVEN | Pause ablakban vagyok, ahol két opció jelent meg: a Resume és a Save & Exit |
| WHEN | Kiválasztom a Resume gombot |
| THEN | Az adott játék folytatódik |

| 10. | A játékban lehetséges lépések |
|:---:|-------------------------------|
| AS A | Játékos |
| I WANT TO | Lépni az általam irányított játékkarakterrel |
| SO THAT | Egy másik mezőre mozogjak a jelenlegihez képest |
|  |  |
| GIVEN | Játékban vagyok és mellettem egy üres mező van |
| WHEN | Az üres mezőre próbálok mozogni |
| THEN | Az új mezőre mozgok |
| GIVEN | Játékban vagyok és mellettem egy fal típusú mező van |
| WHEN | A fal típusú mezőre próbálok mozogni |
| THEN | A játékkarakterem nem mozog, marad a jelenlegi mezőn |
| GIVEN | Játékban vagyok és mellettem egy doboz típusú mező van |
| WHEN | A doboz típusú mezőre próbálok mozogni |
| THEN | A játékkarakterem nem mozog, marad a jelenlegi mezőn |
| GIVEN | Játékban vagyok és mellettem egy szörnyt tartalmazó mező van |
| WHEN | A szörnyt tartalmazó mezőre próbálok mozogni |
| THEN | A játékkarakterem miután odamozog az életét veszti |
| GIVEN | Játékban vagyok és mellettem egy „power up” bónuszt tartalmazó mező van |
| WHEN | A „power up” bónuszt tartalmazó mezőre próbálok mozogni |
| THEN | Az új mezőre mozgok, és a bónusz hozzáadódik a játékkarakteremhez |
| GIVEN | Játékban vagyok és mellettem lévő mezőben egy másik játékos van |
| WHEN | A játékost tartalmazó mezőre próbálok mozogni |
| THEN | A játékkarakterem nem mozog, marad a jelenlegi mezőn |
| GIVEN | Játékban vagyok és a mellettem lévő mezőben egy bomba van |
| WHEN | A bombát tartalmazó mezőre próbálok mozogni |
| THEN | A játékkarakterem nem mozog, marad a jelenlegi mezőn |

| 11. | A játékban lehetséges „bomba” interakciók |
|:---:|-------------------------------------------|
| AS A | Játékos |
| I WANT TO | Egy bombát lehelyezni a játéktérképre |
| SO THAT | Egy játékost és/vagy egy szörnyet és/vagy egy dobozt felrobbantsak |
|  |  |
| GIVEN | Játékban vagyok és van még lerakható bombám (bombák számát növelő bónusz nélkül, ha még nem raktam le egyet sem) |
| WHEN | Lenyomom a bomba lehelyezésére kiosztott billentyűt |
| THEN | A bomba megjelenik a mezőn, ahol jelenleg a játékkarakterem tartózkodik („magam alá”) |
| GIVEN | Játékban vagyok és nincs lehelyezhető bombám (az összeset lehelyeztem) |
| WHEN | Lenyomom a bomba lehelyezésére kiosztott billentyűt |
| THEN | Nem történik semmi, nem helyeződik le a bomba |
| GIVEN | Játékban vagyok, és már leraktam egy bombát arra a mezőre, ahol jelenleg a játékkarakterem áll („magam alá”) |
| WHEN | Újra megpróbálok lehelyezni egy bombát a megfelelő billentyűvel |
| THEN | Nem történik semmi (egy mezőre egyszerre csak egy bomba helyezhető) |
| GIVEN | Játékban vagyok, és már leraktam egy bombát arra a mezőre, ahol jelenleg a játékkarakterem áll („magam alá”) |
| WHEN | Eltelik **_π_** másodperc |
| THEN | A bomba felrobban (és vele együtt a játékkarakterem is meghal, mivel nem mozogtunk a hatótávján kívülre) |

| 12. | A játékban lehetséges „power up” bónuszok |
|:---:|-------------------------------------------|
| AS A | Játékos |
| I WANT TO | Egy bónuszt tartalmazó mezőre mozogni |
| SO THAT | A játékkarakterem bónuszt kapjon |
|  |  |
| GIVEN | A mellettem lévő mezőn található egy bombák számát növelő bónusz |
| WHEN | A mezőre mozgok |
| THEN | A játékkarakterem lehelyezhető bombáinak a száma 1-gyel növekszik |
| GIVEN | A mellettem lévő mezőn található egy bombák hatótávját növelő bónusz |
| WHEN | A mezőre mozgok |
| THEN | A bombáim hatótávja mind a 4 irányba 1-1 mezővel növekszik |