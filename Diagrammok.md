## Szoftver architektúra:
<img width="381" height="161" alt="kép" src="https://github.com/user-attachments/assets/c7e4a11e-1793-4722-a624-14528ddbf873" />

## Osztály diagram:
<img width="1881" height="1591" alt="Osztály_diagram" src="https://github.com/user-attachments/assets/38ee98ee-616d-40f5-a6eb-ce8f94358556" />


## Felhasználói eset diagram:
<img width="591" height="1121" alt="Eset_diagram" src="https://github.com/user-attachments/assets/66dc8e32-cddf-4153-a76a-6e8a1cdd5de0" />


## Felhasználói történet:

### Új játék indítása:
**AS A:** Játékos
**I WANT TO:** Elszeretnék indítani egy új játékot
1. **GIVEN** A játék fut és a főmenüben vagyunk
**WHEN** Rákattintunk a "Start" gombra
**THEN** Tudunk online vagy local játékot játszani, egyiket ki kell választani
2. **GIVEN** Választani kell a local vagy online játék között
**WHEN** Rákattintunk a local-ra
**THEN** Meg tudjuk adni a játékosok számát (2-4)
3. **GIVEN** A local játékhoz beállítottuk a játékosok számát
**WHEN** Rákattintunk a "Start Game" gombra
**THEN** A játék elkezdődik
4. **GIVEN** Választani kell a local vagy online játék között
**WHEN** Rákattintunk az online-ra
**THEN** Tudunk létrehozni új szobát vagy csatlakozni egy már meglévőbe
5. **GIVEN** Létre tudunk hozni új szobát vagy csatlakozni egy már meglévőbe
**WHEN** Rákattintunk a "Csatlakozás" gombra
**THEN** Tudunk választani a már létrehozott online szobák közül, hogy melyikbe szeretnénk csatlakozni
6. **GIVEN** Választhatunk a szobák közül
**WHEN** Választunk egyet
**THEN** El fogjuk tudni indítani a játékot
7. **GIVEN** Létre tudunk hozni új szobát vagy csatlakozni egy már meglévőbe
**WHEN** Rákattintunk az "Új szoba létrehozása" gombra
**THEN** Be tudjuk állítani a játék tulajdonságait
8. **GIVEN** Be tudjuk állítani a játék tulajdonságait
**WHEN** Amikor beállítunk minden szükséges paramétert (játékosok száma, szoba neve) és van annyi játékos a szobában amennyi a játékosok száma
**THEN** El tudjuk indítani a játékot a "Start Game" gombbal

### A játékos köre van
**AS A:** Játékos
**I WANT TO:** Haladni a játékkal és pontot gyűjteni
1. **GIVEN** A játékos köre van
**WHEN** 5 opció közül választ egyet (Új feladvány, új alkatrész, mesterakció, alkatrész lerakása feladványra vagy alkatrész fejlesztése)
**THEN** Miután a választott akciót végrehajtotta, újra választania kell ezek közül. Összesen 3-szor választ akciót (lehet ugyanazt az akciót többször is, kivéve a mesterakciót, amit csak egyszer szabad választani) a saját körében.
2. **GIVEN** A játékos köre van
**WHEN** Új feladványt választ és a játékos előtt 4 db még nem teljesített feladvány van
**THEN** Akkor a játékos nem választhatja ezt az akciót és mást kell csinálnia
3. **GIVEN** A játékos köre van
**WHEN** Új feladványt választ és a játékos előtt kevesebb, mint 4 db még nem teljesített feladvány van
**THEN** A középen lévő 4 fekete és 4 fehér feladványok közül választ egyet. A kiválasztott kártya helyére újat fordítunk
4. **GIVEN** A játékos köre van
**WHEN** Új alkatrészt választ
**THEN** A játékos alkatrész készlete bővül egy 1-ső szintű alkatrésszel
5. **GIVEN** A játékos köre van
**WHEN** Mesterakciót választ
**THEN** Minden előtte lévő feladványra rá kell raknia egy alkatrészt a saját készletéből
6. **GIVEN** A játékos köre van
**WHEN** Egy alkatrész lerakása egy feladványra opciót választ
**THEN** Egy előtte lévő feladványra rá kell raknia egy alkatrészt a saját készletéből
7. **GIVEN** A játékos köre van
**WHEN** Egy alkatrész fejlesztését választja
**THEN** Egy meglévő saját alkatrészt visszaadunk a közösbe és egy eggyel magasabb szintűt veszünk el érte a közösből. El lehet venni azonos vagy kisebb szintű alkatrészt is. Ha nincsen egyel magasabb szintű a közös készletben, akkor el lehet venni egy annál is eggyel magasabb szintű alkatrészt.
8. **GIVEN** A játékos köre van
**WHEN** Egy előtte lévő feladványt megold úgy, hogy kitölti az összes szabad fehér négyzetekből álló részt
**THEN** Az adott feladvány elkerül a játékos elől, visszakapja a rárakott összes alkatrészét. Ezenfelül a feltüntetett pontszám hozzáadódik a jelenlegi pontszámához és megkapja a feltüntetett alkatrészt is.

### Játék vége
**AS A:** Játékos
**I WANT TO:** Nyerni szeretnék
1. **GIVEN** Középen van 4 db felfordított fekete feladvány és még 1 db van a pakliban
**WHEN** Az egyik játékos elvesz még egy fekete feladványt középről
**THEN** Mindenkinek van még egy utolsó köre. Ezután jön a végső rendrakás köre.
2. **GIVEN** Végső rendrakás köre, ez az utolsó utáni kör. Ilyenkor lehet teljesíteni még be nem fejezett, a játékos előtt lévő feladványokat, 
**WHEN** Az adott játékos a saját alkatrész készletéből lerakhat annyi alkatrészt az előtte lévő feladványokra, amennyit szeretne, de minden lerakott alkatrészért 1 pont levonás jár
**THEN** Az így teljesített feladványokért járó pontszám is hozzáadódik a játékos összpontszámához
3. **GIVEN** A végső rendrakás köre is lement
**WHEN** A legmagasabb pontszámmal rendelkező játékos megnyeri a játékot és megjelenik egy "Kilépés" gomb, ha erre rákattintunk
**THEN** Mindenki visszakerül a kezdő menübe