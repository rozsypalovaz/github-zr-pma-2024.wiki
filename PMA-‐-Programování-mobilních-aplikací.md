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
`fun pozdrav(jmeno: String): String {`
    `return "Ahoj, $jmeno!"`
`}`

### Třídy a objekty (podporuje objektově orientované programování)
class Osoba(val jmeno: String, var vek: Int)

val osoba = Osoba("Jan", 30)


### Struktura projektu

MainActivity.kt: Hlavní vstupní bod aplikace.

activity_main.xml: Soubor s uživatelským rozhraním.


## Základní prvky uživatelského rozhraní (UI)

* TextView
* Button

```
<!-- Toto je komentář v XML -->

<!-- TextView -->

<TextView android:layout_width="wrap_content" 
android:layout_height="wrap_content" 
android:text="Ahoj, světe!" 
android:id="@+id/textView" />```


//Button 







