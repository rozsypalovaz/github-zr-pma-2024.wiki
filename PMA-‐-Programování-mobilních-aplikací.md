Programovací jazyk: Kotlin, Java


# Kotlin

* staticky typovaný programovací jazyk, který běží na JVM (Java Virtual Machine)
* vyvinutý společností JetBrains
* populárním především díky vývoji Android aplikací

## Základy Kotlinu

### Syntaxe
`val nemenneCislo = 10`
`var menitelneCislo = 20`


### Funkce

= deklarují pomocí klíčového slova fun


`fun pozdrav(jmeno: String): String {`
    `return "Ahoj, $jmeno!"`
`}`


* Funkce na kolekcích

      val numbers = listOf(1, 2, 3, 4, 5) 

      val sum = numbers.sum() // Výsledek: 15 

      val max = numbers.maxOrNull() // Výsledek: 5 

      val sorted = numbers.sorted() // Výsledek: [1, 2, 3, 4, 5]

* Funkce `takeIf `a `takeUnless`
   
   Používají se pro kontrolu podmínek a vrácení objektu nebo null v závislosti na splnění podmínky.
       val number = 10

       val evenNumber = number.takeIf { it % 2 == 0 }
 
       val oddNumber = number.takeUnless { it % 2 == 0 } 

       println(evenNumber) // Výsledek: 10 

       println(oddNumber) // Výsledek: null


* Přijmutí jiné funkce jako parametry

      fun <T> Collection<T>.filter(predicate: (T) -> Boolean): List<T> {

      val list = mutableListOf<T>()
      for (item in this) if (predicate(item)) list.add(item)
      return list}

      val numbers = listOf(1, 2, 3, 4, 5)
      val evens = numbers.filter { it % 2 == 0 }

      println(evens) // Výsledek: [2, 4]

* Funkce při spuštění aktivity

      `override fun onCreate(savedInstanceState: Bundle?) {

      `super.onCreate(savedInstanceState)`

      `setContentView(R.layout.activity_main)}`




### Třídy a objekty (podporuje objektově orientované programování)
      class Osoba(val jmeno: String, var vek: Int)

      val osoba = Osoba("Jan", 30)


### Struktura projektu

      MainActivity.kt: Hlavní vstupní bod aplikace.

      activity_main.xml: Soubor s uživatelským rozhraním.


## Základní prvky uživatelského rozhraní (UI)

`<!-- Toto je komentář v XML -->`


* TextView  

      <TextView android:layout_width="wrap_content" 
      android:layout_height="wrap_content" 
      android:text="Ahoj, světe!" 
      android:id="@+id/textView" />


* Button

      <Button android:layout_width="wrap_content" 
      android:layout_height="wrap_content" 
      android:text="Button" 
      android:id="@+id/button" 
      android:layout_gravity="center" 
      android:paddingBottom="16dp" />

* EditText - pro uživatelský vstup
  
      <EditText android:layout_width="match_parent" 
      android:layout_height="wrap_content" 
      android:hint="Zadejte své jméno" 
      android:id="@+id/editTextName" 
      android:paddingBottom="16dp" />


* ImageView - zobrazuje obrázek 

      <ImageView android:layout_width="wrap_content"
      android:layout_height="wrap_content" 
      android:src="@drawable/ic_launcher_foreground" 
      android:contentDescription="Logo aplikace" 
      android:layout_gravity="center" />

## Typy rozložení a pohledů


Linear layout - uspořádává své podřízené prvky buď vertikálně (jeden pod druhým) nebo horizontálně (vedle sebe), nastavení orientace `android:orientation`

Relative layout - podřízené prvky umístěny relativně k sobě navzájem nebo relativně k rodiči


ConstraintLayout - flexibilní layout v Androidu, který umožňuje vytvářet složité uživatelské rozhraní bez nutnosti vnořování několika layoutů

CardView - pohled, který lze použít k zobrazení obsahu s rozšířenými funkcemi, jako jsou stíny, zaoblené rohy a zvýraznění


## Activity

= základní stavební blok pro tvorbu uživatelského rozhraní aplikace. Každá `Activity `představuje jednu obrazovku s uživatelským rozhraním
a zajišťují interakci s uživatelem


### Navigace

`val intent = Intent(this, SecondActivity::class.java)` // Vytvoření záměru (intent) pro spuštění nové aktivity SecondActivity

`startActivity(intent) ` // Spuštění aktivity pomocí záměru (intent)


### Sdílení dat pomocí Intent - sdílení mezi aktivitami

      PRVNÍ AKTIVITA (ODESÍLÁ)
      class MainActivity : AppCompatActivity() { // Definice třídy MainActivity, která dědí z AppCompatActivity
          override fun onCreate(savedInstanceState: Bundle?) { // Přepis metody onCreate, která se volá při vytvoření aktivity
              super.onCreate(savedInstanceState) // Zavolání rodičovské implementace onCreate pro správnou inicializaci aktivity
              setContentView(R.layout.activity_main) // Nastavení uživatelského rozhraní z layoutu activity_main.xml

              // Vytvoření Intent a přidání dat
              val intent = Intent(this, SecondActivity::class.java) // Vytvoření záměru pro spuštění SecondActivity
              intent.putExtra("KEY", "Ahoj, světe!") // Přidání extra dat (klíč-hodnota) do záměru
              startActivity(intent) // Spuštění aktivity pomocí vytvořeného intentu
          
      }
 
      DRUHÁ AKTIVITA (PŘIJÍMÁ)
      class SecondActivity : AppCompatActivity() {
          override fun onCreate(savedInstanceState: Bundle?) {
              super.onCreate(savedInstanceState)
              setContentView(R.layout.activity_second)

              // Načtení dat z Intent
              val hodnota = intent.getStringExtra("KEY")
              // Použití načtené hodnoty (například ji zobrazíme v TextView)
              val textView: TextView = findViewById(R.id.textView)
              textView.text = hodnota
          }
      }


## API pomocí knihovny Retrofit

= knihovna pro práci s HTTP požadavky a RESTful API. Umožňuje snadno připojit se k serveru, posílat a přijímat data ve formátu JSON nebo XML a poskytuje jednoduché API pro práci s daty


## Práce s Fragmenty

= modulární část uživatelského rozhraní (UI), která se může použít v různých aktivitách

* mají vlastní životní cyklus, vlastní rozložení a mohou být přidávány nebo odebírány během běhu aplikace.

### Postup: 
* Vytvoření třídy Fragment
* Vytvoření layout souboru
* Přidání Fragmentu do Activity
* Přidání FragmentContainerView
* Přidání fragmentu pomocí FragmentManager


## Shared Preferences
= umožňují ukládat a načítat jednoduché páry klíč-hodnota pro uchování nastavení nebo uživatelských preferencí

* Uložené údaje jsou uchovávány ve formě klíč-hodnota pomocí `SharedPreferences.Editor`

Příklad uložení dat:

* Získáme vstup od uživatele z EditText.
* Použijeme SharedPreferences.Editor k uložení uživatelského jména pomocí putString a apply.
* Načtení dat
* Načteme uživatelské jméno ze SharedPreferences pomocí getString.
* Zobrazíme načtené jméno v TextView


## Jetpack Compose v Kotlinu

* nástroj pro tvorbu uživatelského rozhraní (UI) v Android aplikacích
* místo tradičních XML layoutů -> kompozice jako Column, Row a Box

      Column {
          Text("Ahoj!")
          Button(onClick = { /* akce */ }) {
              Text("Klikni na mě")}
         }

* `Scaffold `slouží jako kontejner pro rozvržení aplikace s `topBar` pro zobrazení horního panelu

      Scaffold(
          topBar = {
              TopAppBar(
                  title = { Text("Moje Aplikace - Osoba") }
              )}
      ) {// další obsah Scaffold}


* `@Composable` - kompozice, definují části uživatelského rozhraní
* `remember `- funkce v Jetpack Compose, která slouží k uchování hodnoty přes recompositions (tedy opakované vykreslování)
* `mutableStateOf `je funkce, která vytváří stavovou proměnnou a zajišťuje, že změny této proměnné vedou k opakovanému vykreslení

Příklad celého kódu:

      @Composable
      fun Greeting() {
          var name by remember { mutableStateOf("Světe") }
      
          Column {
              Text(text = "Ahoj, $name!")
              Button(onClick = { name = "Příteli" }) {
                  Text("Změnit jméno")}
          }
      }





