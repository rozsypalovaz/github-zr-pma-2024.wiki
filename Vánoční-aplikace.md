## Popis aplikace

Aplikace Adventní kalendář vánočních filmů umožňuje uživatelům procházet seznam 24 vánočních filmů - jeden film na každý den až do Štědrého dne!

## Hlavní funkcionality
* Zobrazení seznamu filmů: Uživatelé mohou procházet seznam 24 vánočních filmů.
* Detaily filmů: Každý film má detailní zobrazení s informacemi o názvu, žánru, roku vydání a přebalovém obrázku.

## Vzhled aplikace
![Snímek obrazovky 2025-01-16 165831](https://github.com/user-attachments/assets/a1579659-2b6e-4be3-b652-d60dfd965090)


![Snímek obrazovky 2025-01-16 165912](https://github.com/user-attachments/assets/2f54b1c4-7e22-46bf-9f41-59314d21df5d)

## Postup při vytváření aplikace:

### Krok 1: Vytvoření souboru Book.kt
Vytvořte nový soubor Book.kt v adresáři src/main/java/com/example/adventnikalendarfilmu a přidejte následující kód:
      // Book.kt
      package com.example.adventnikalendarfilmu

      data class Book(val title: String, val author: String, val genre: String, val year: Int, val imageResId: Int)

### Krok 2: Vytvoření seznamu vánočních filmů v ListFragment.kt
Vytvořte nový soubor ListFragment.kt v adresáři src/main/java/com/example/adventnikalendarfilmu a přidejte následující kód:
// ListFragment.kt
      package com.example.adventnikalendarfilmu

      import android.os.Bundle
      import android.view.LayoutInflater
      import android.view.View
      import android.view.ViewGroup
      import androidx.fragment.app.ListFragment
      import android.widget.ArrayAdapter

            class ListFragment : ListFragment() {

          private val books = listOf(
              Book("Sám doma", "Chris Columbus", "Komedie", 1990, R.drawable.sama_doma),
              Book("Sám doma 2: Ztracen v New Yorku", "Chris Columbus", "Komedie", 1992, R.drawable.sama_doma_2),
              Book("Tři oříšky pro Popelku", "Václav Vorlíček", "Pohádka", 1973, R.drawable.tri_orisky_pro_popelku),
              // Přidáme další filmy tak, aby jich bylo celkem 24
              Book("Pelíšky", "Jan Hřebejk", "Komedie", 1999, R.drawable.pelisky)
          )

          override fun onCreateView(
              inflater: LayoutInflater, container: ViewGroup?,
              savedInstanceState: Bundle?
          ): View? {
              val view = super.onCreateView(inflater, container, savedInstanceState)
              val titles = books.map { it.title }
                    listAdapter = ArrayAdapter(requireContext(), android.R.layout.simple_list_item_1, titles)
              return view
                }
      
          override fun onListItemClick(l: android.widget.ListView, v: View, position: Int, id: Long) {
              super.onListItemClick(l, v, position, id)
              val book = books[position]
              (activity as MainActivity).onBookSelected(book.title, book.author, book.genre, book.year.toString(), book.imageResId)
          }
      }

### Krok 3: Vytvoření detailů filmu v DetailFragment.kt
Vytvořte nový soubor DetailFragment.kt v adresáři src/main/java/com/example/adventnikalendarfilmu a přidejte následující kód:
      // DetailFragment.kt
      package com.example.adventnikalendarfilmu

      import android.os.Bundle
      import android.view.LayoutInflater
      import android.view.View
      import android.view.ViewGroup
      import android.widget.ImageView
      import android.widget.TextView
      import androidx.fragment.app.Fragment

      class DetailFragment : Fragment() {

          override fun onCreateView(
              inflater: LayoutInflater, container: ViewGroup?,
              savedInstanceState: Bundle?
          ): View? {
              val view = inflater.inflate(R.layout.fragment_detail, container, false)

              val title = arguments?.getString("title")
              val author = arguments?.getString("author")
              val genre = arguments?.getString("genre")
              val year = arguments?.getString("year")
              val imageResId = arguments?.getInt("imageResId")

              view.findViewById<TextView>(R.id.detail_title).text = title
              view.findViewById<TextView>(R.id.detail_author).text = author
              view.findViewById<TextView>(R.id.detail_genre).text = genre
              view.findViewById<TextView>(R.id.detail_year).text = year
              view.findViewById<ImageView>(R.id.detail_image).setImageResource(imageResId ?: 0)
      
              return view
          }
      }

Krok 4: Vytvoření layoutu pro DetailFragment
Otevřete soubor res/layout/fragment_detail.xml a přidejte následující kód:

      <!-- fragment_detail.xml -->
      <?xml version="1.0" encoding="utf-8"?>
      <LinearLayout
          xmlns:android="http://schemas.android.com/apk/res/android"
          android:layout_width="match_parent"
          android:layout_height="match_parent"
          android:orientation="vertical"
          android:padding="20dp">
      
          <TextView
              android:id="@+id/detail_title"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:textSize="24sp"
              android:textStyle="bold"
              android:textColor="@android:color/black"
              android:paddingBottom="10dp"/>

          <TextView
              android:id="@+id/detail_author"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:textSize="18sp"
              android:textColor="@android:color/black"
              android:paddingBottom="10dp"/>

          <TextView
              android:id="@+id/detail_genre"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:textSize="18sp"
              android:textColor="@android:color/black"
              android:paddingBottom="10dp"/>

          <TextView
              android:id="@+id/detail_year"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:textSize="18sp"
              android:textColor="@android:color/black"
              android:paddingBottom="10dp"/>

          <ImageView
              android:id="@+id/detail_image"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:adjustViewBounds="true"
              android:scaleType="fitCenter"/>
      </LinearLayout>


## Krok 6: Vytvoření detailů filmu v DetailFragment.kt
Vytvořte nový soubor DetailFragment.kt v adresáři src/main/java/com/example/adventnikalendarfilmu a přidejte následující kód:
      // DetailFragment.kt
      package com.example.adventnikalendarfilmu

      import android.os.Bundle
      import android.view.LayoutInflater
      import android.view.View
      import android.view.ViewGroup
      import android.widget.ImageView
      import android.widget.TextView
      import androidx.fragment.app.Fragment
      
      class DetailFragment : Fragment() {

          override fun onCreateView(
              inflater: LayoutInflater, container: ViewGroup?,
              savedInstanceState: Bundle?
          ): View? {
              val view = inflater.inflate(R.layout.fragment_detail, container, false)

              val title = arguments?.getString("title")
              val author = arguments?.getString("author")
              val genre = arguments?.getString("genre")
              val year = arguments?.getString("year")
              val imageResId = arguments?.getInt("imageResId")

              view.findViewById<TextView>(R.id.detail_title).text = title
              view.findViewById<TextView>(R.id.detail_author).text = author
              view.findViewById<TextView>(R.id.detail_genre).text = genre
              view.findViewById<TextView>(R.id.detail_year).text = year
              view.findViewById<ImageView>(R.id.detail_image).setImageResource(imageResId ?: 0)

              return view
          }
      }

### Krok 7: Layout DetailFragment.xml
Vytvořte layout soubor pro DetailFragment. Otevřete soubor res/layout/fragment_detail.xml a přidejte následující kód:
      <!-- fragment_detail.xml -->
      <?xml version="1.0" encoding="utf-8"?>
      <LinearLayout
          xmlns:android="http://schemas.android.com/apk/res/android"
          android:layout_width="match_parent"
          android:layout_height="match_parent"
          android:orientation="vertical"
          android:padding="20dp">

          <TextView
              android:id="@+id/detail_title"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:textSize="24sp"
              android:textStyle="bold"
              android:textColor="@android:color/black"
              android:paddingBottom="10dp"/>

          <TextView
              android:id="@+id/detail_author"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:textSize="18sp"
              android:textColor="@android:color/black"
              android:paddingBottom="10dp"/>
      
          <TextView
              android:id="@+id/detail_genre"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:textSize="18sp"
              android:textColor="@android:color/black"
              android:paddingBottom="10dp"/>

          <TextView
              android:id="@+id/detail_year"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:textSize="18sp"
              android:textColor="@android:color/black"
              android:paddingBottom="10dp"/>

          <ImageView
              android:id="@+id/detail_image"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:adjustViewBounds="true"
              android:scaleType="fitCenter"/>
      </LinearLayout>

### Krok 8: Přidání zdrojů obrázků filmů
Přidejte obrázky filmů do složky res/drawable. Ujistěte se, že jsou správně pojmenovány, například sam_doma.png, sama_dom_2.png, tri_orisky_pro_popelku.png a pelisky.png.

### Krok 9: Úprava MainActivity pro předání údajů mezi fragmenty
Otevřete soubor MainActivity.kt a zkontrolujte, zda je kód následující:

      // MainActivity.kt
      package com.example.adventnikalendarfilmu

      import android.os.Bundle
      import androidx.appcompat.app.AppCompatActivity

      class MainActivity : AppCompatActivity() {

          override fun onCreate(savedInstanceState: Bundle?) {
              super.onCreate(savedInstanceState)
              setContentView(R.layout.activity_main)

              // Přidáme ListFragment, pokud ještě neexistuje
              if (savedInstanceState == null) {
                  val listFragment = ListFragment()
                  supportFragmentManager.beginTransaction()
                      .replace(R.id.fragment_container_list, listFragment)
                      .commit()
              }
          }

          // Voláno při výběru filmu
          fun onBookSelected(title: String, author: String, genre: String, year: String, imageResId: Int) {
              val detailFragment = DetailFragment()

              val bundle = Bundle().apply {
                  putString("title", title)
                  putString("author", author)
                  putString("genre", genre)
                  putString("year", year)
                  putInt("imageResId", imageResId)
              }
              detailFragment.arguments = bundle

              supportFragmentManager.beginTransaction()
                  .replace(R.id.fragment_container_detail, detailFragment)
                  .commit()
          }
      }

Krok 10: Vytvoření layoutu pro položky seznamu filmů
Vytvořte nový XML soubor v adresáři res/layout s názvem book_item.xml a přidejte následující kód:
      <!-- book_item.xml -->
      <?xml version="1.0" encoding="utf-8"?>
      <LinearLayout
          xmlns:android="http://schemas.android.com/apk/res/android"
          android:layout_width="match_parent"
          android:layout_height="wrap_content"
          android:orientation="vertical"
          android:padding="10dp"
         android:background="@drawable/rounded_top_white">

          <ImageView
              android:id="@+id/bookImage"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:adjustViewBounds="true"
              android:scaleType="fitCenter" />

          <TextView
              android:id="@+id/bookTitle"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:gravity="center"
              android:textColor="@android:color/black"
              android:textSize="18sp"
              android:padding="5dp" />
      </LinearLayout>

### Funkcionalita: Testování a ladění
* Spusťte aplikaci v Android Studiu a zkontrolujte, zda všechny prvky fungují správně.
* Otestujte, zda seznam filmů zobrazuje správné položky a zda se detaily filmu zobrazují při kliknutí na jednotlivé filmy.