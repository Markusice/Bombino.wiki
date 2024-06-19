* **Általános**
  * új játék indítása
  * mentett játék betöltése
  * mentett játék törlése
  * játékból való kilépés
* **Játék előtt**
  * 2 vagy 3 játékos mód kiválasztása
  * játéktérkép megadása a 3 megadott közül
  * játékkörök (játszmák) megadása
* **Játék közben**
  * a játékosok (2 vagy 3) ugyanazon az előre kiválasztott játéktérképen játszanak
  * a játék előre megadott mennyiségű nyert játszmákig tart
  * a játékos bombát helyezhet le az üres mezőkre (maga alá)
  * a játékos irányíthatja a karakterét a játéktérképen (üres mezőkre)
  * a szörnyek mozognak, és mozgásuk közben elkaphatnak játékosokat (megölve őket ezáltal)
    * akadályba ütközéskor véletlenszerűen váltanak irányt
    * néha meglepetésszerűen is változtatnak a haladási irányukon (képkockánként 0,5% eséllyel)
  * a játékos felrobbanhat a saját vagy egy más játékos bombájától
  * a játékos a játékot megállíthatja (Pause ablak előhozása Escape billentyű lenyomásával)
  * a játékos a játékot futás közben elmentheti (Pause ablakban a Save & Exit)
* **Játék vége**
  * egy játékos marad csak életben (a többi felrobbant és/vagy egy szörny elkapta)
  * ha egy játékos sem maradt életben
  * kiírásra kerül a nyertes játékos (vagy a döntetlenség ténye), az eddigi eredmények megjelenítésre kerülnek, utána egy új játszma indul (amennyiben vannak még nem érte el senki a megadott nyert játszmák számát)
    * az utolsó játszma után az összesített eredmény is megjelenítésre kerül
    * a döntetlen mindkét játékos szempontjából vereségnek számít
* **Játéktérkép**
  * N×M méretű négyzetrácsos (grid) pálya
  * a pálya átjuthatatlan és felrobbanthatatlan fallal van körülvéve
  * minden mező a következő típusú lehet:
    * üres (szabadon járható)
    * fal (nem járható, nem átléphető)
    * doboz (felrobbantható bombával, a bomba hatótávját megállítja)
    * „power up” bónusz, egy doboz felrobbantását követően  30%-os eséllyel megjelenhet:
      * egy bombák számát megnövelő bónusz (1-gyel megnöveli a lerakható bombák számát)
      * egy robbanás hatótávát megnövelő bónusz (mind a 4 irányba 1-1 mezővel megnöveli a bombák hatótávját)
    * szörny (elpusztítható bombával, a játéktérképen mozog, megölheti a játékosokat)
    * játékos (elpusztítható bombával, a játéktérképen mozoghat, bombákat rakhat le, bónuszokat vehet fel)
    * bomba (felrobban **_π_** idő alatt egy adott hatótávban, amely a pálya mind a 4 irányába terjed, kivéve, ha egy doboz megállítja)
      * bombák egymást is felrobbanthatják az időzítőjük lejárta előtt, és a bomba robbanásának pozíciójától a távolsággal arányos módon (**_e_**-vel osztva) fejtik ki a hatásukat
      * egy bomba alapértelmezett hatótávja 2 egység minden irányban (átlósan nem terjed)