Tento návod popisuje, jak používat aplikaci Sportstracker

## Hlavní obrazovka (MainActivity)
Po spuštění aplikace se zobrazí hlavní obrazovka, která obsahuje seznam zápasů. Na této obrazovce najdete také následující funkce:

1. **Uvítací zpráva** - Na začátku se zobrazí krátká uvítací zpráva. Pokud máte nastavený oblíbený tým, zobrazí se zpráva ve stylu „Welcome fan of [Oblíbený tým]!“, jinak „Welcome sports fan!“.

2. **Seznam zápasů** - Seznam zápasů je zobrazen v rámci fragmentu (MatchListFragment). Každý zápas je zobrazen s informacemi o týmech, skóre a případně s logy týmů.

3. **Menu** (Tři tečky v pravém horním rohu) - Po kliknutí na menu (tři tečky) se zobrazí možnosti:

    * **Nastavit oblíbený tým**:
    Po výběru této možnosti se otevře dialog se spinnerem, ve kterém můžete vybrat oblíbený tým ze seznamu týmů. Vybraný tým se uloží do SharedPreferences a následně se použije pro uvítací zprávu.
    * **Správa týmů**:
    Výběrem této možnosti se spustí obrazovka TeamsActivity, kde můžete spravovat seznam týmů (přidávat nové týmy, vybírat jejich logo apod.).

## Správa týmů (TeamsActivity)
Na této obrazovce můžete:

1. Zobrazit seznam týmů
Seznam týmů je načítán ze SharedPreferences. Každý tým je uložen ve formátu TeamName|logoUri.

2. Přidat nový tým
Kliknutím na tlačítko (např. FloatingActionButton) se otevře dialog pro přidání nového týmu:

   * Zadání názvu týmu:
Do textového pole zadáte název týmu.
   * Výběr loga týmu:
Kliknutím na tlačítko "Select Logo" se spustí image picker, který je implementován pomocí ActivityResultContracts.OpenDocument(). Aplikace požádá o persistabilní přístup k vybranému obrázku. Vybrané logo se poté zobrazí v dialogu a po potvrzení se uloží spolu s názvem týmu.
Mazání a úprava týmů
V seznamu týmů můžete vybrat konkrétní tým pro úpravu nebo odstranění. Po úpravě se seznam aktualizuje a změny se uloží do SharedPreferences.

## Detail zápasu (MatchDetailActivity)
Po kliknutí na konkrétní zápas ze seznamu se otevře detailní obrazovka s informacemi o zápase:

1. Základní informace
Na této obrazovce se zobrazí:

   * Týmy, které se utkaly (např. "Team A vs Team B")
   * Skóre zápasu (např. "2 - 1")
   * Datum zápasu
   * Poznámka (pokud byla zadána)

2. Přidání vzpomínkové fotografie
   * Kliknutím na tlačítko Add Memory se otevře image picker (opět implementovaný pomocí ActivityResultContracts.OpenDocument()) pro výběr fotografie.

   * Po výběru fotografie se aplikace pokusí uložit URI vybraného obrázku (po získání persistabilního přístupu) do databáze pomocí ViewModelu.
   * Pokud byla fotografie úspěšně uložena, při opětovném otevření detailu zápasu se tato fotografie načte a zobrazí.
3. Mazání zápasu
   * Tlačítkem Delete Match můžete smazat daný zápas. Po smazání se zobrazí krátká zpráva a vrátíte se zpět na seznam zápasů.