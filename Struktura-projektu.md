* app/src/main/java/com/example/sportstracker
  * MainActivity.kt: Hlavní aktivita, která spouští seznam zápasů a obsahuje menu.
  * MatchDetailActivity.kt: Aktivita pro zobrazení detailu zápasu, přidávání vzpomínek a mazání zápasu.
  * TeamsActivity.kt: Aktivita pro správu týmů (přidávání nových týmů, nastavení oblíbeného týmu).
  * data/
    * Match.kt: Datová třída reprezentující zápas.
    * MatchDao.kt: Rozhraní pro přístup k databázi pomocí Room.
    * MatchDatabase.kt: Třída pro inicializaci databáze.
  * ui/
    * MatchListFragment.kt: Fragment pro zobrazení seznamu zápasů.
    * TeamAdapter.kt a MatchAdapter.kt: Adaptery pro RecyclerView.
  * viewmodel/
    * MatchViewModel.kt: ViewModel pro správu dat a interakci s databází.
* app/src/main/res/layout/
  * Obsahuje XML soubory pro rozhraní (např. activity_main.xml, activity_match_detail.xml, item_match.xml, dialog_add_team.xml, atd.).
* app/src/main/res/menu/
  * Obsahuje soubory menu (např. main_menu.xml).