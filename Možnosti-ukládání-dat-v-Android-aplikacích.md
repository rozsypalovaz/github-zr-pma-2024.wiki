# Možnosti ukládání dat v Android aplikacích

Možnosti ukládání dat v Android aplikacích různé metody, které se liší svým zaměřením, výhodami a nevýhodami.



## SharedPreferences


### Použití 
SharedPreferences slouží k ukládání menšího množství jednoduchých dat, jako jsou uživatelské preference nebo nastavení aplikace, ve formátu klíč-hodnota. Nevýhodou tohoto řešení je, že není vhodné pro ukládání velkých objemů dat ani pro práci se složitějšími strukturovanými daty.

### Ukázka kódu

      // Uložení dat do Shared Preferences
      SharedPreferences sharedPref = getSharedPreferences("MyPrefs", Context.MODE_PRIVATE);
      SharedPreferences.Editor editor = sharedPref.edit();
      editor.putString("key", "value");
      editor.apply();

      // Načtení dat z Shared Preferences
      SharedPreferences sharedPref = getSharedPreferences("MyPrefs", Context.MODE_PRIVATE);
      String value = sharedPref.getString("key", "default_value");



## Interní úložiště

Interní úložiště je privátní úložiště specifické pro danou aplikaci. Data v něm uložená jsou chráněná a dostupná pouze aplikaci, která je vytvořila. 

Interní úložiště je ideální pro ukládání citlivých dat, jako jsou přihlašovací údaje nebo konfigurace aplikace. Systém také automaticky odstraňuje data z interního úložiště, když je aplikace odinstalována.

Mezi nevýhody patří omezený prostor dostupný pro data a nevhodnost pro sdílení dat mezi aplikacemi.

### Použití
Ukládání citlivých dat a dat, která by neměla být dostupná jiným aplikacím.

### Ukázka kódu
      // Uložení souboru do interního úložiště
      String filename = "myfile.txt";
      String fileContents = "Hello, World!";
      FileOutputStream fos = openFileOutput(filename, Context.MODE_PRIVATE);
      fos.write(fileContents.getBytes());
      fos.close();

      // Načtení souboru z interního úložiště
      FileInputStream fis = openFileInput("myfile.txt");
      BufferedReader reader = new BufferedReader(new InputStreamReader(fis));
      StringBuilder stringBuilder = new StringBuilder();
      String line;
      while ((line = reader.readLine()) != null) {
          stringBuilder.append(line);
      }
      String fileContents = stringBuilder.toString();
      fis.close();


## Externí úložiště

Externí úložiště (SD karta, veřejné složky), umožňuje ukládání většího množství dat. Tyto soubory mohou být dostupné i jiným aplikacím a uživatelům.

### Použití

Ukládání velkých objemů dat, jako jsou média (fotografie, videa) a soubory, které by měly být přístupné i jiným aplikacím.

### Ukázka kodu
      // Kontrola dostupnosti externího úložiště
      if (Environment.getExternalStorageState().equals(Environment.MEDIA_MOUNTED)) {
          File file = new File(getExternalFilesDir(null), "myfile.txt");
    
          // Uložení souboru do externího úložiště
          FileOutputStream fos = new FileOutputStream(file);
          fos.write("Hello, World!".getBytes());
          fos.close();
    
          // Načtení souboru z externího úložiště
          FileInputStream fis = new FileInputStream(file);
          BufferedReader reader = new BufferedReader(new InputStreamReader(fis));
          StringBuilder stringBuilder = new StringBuilder();
          String line;
          while ((line = reader.readLine()) != null) {
              stringBuilder.append(line);
          }
          String fileContents = stringBuilder.toString();
          fis.close();
      }



## Cloud storage

### Použití

Ukládání dat na vzdáleném serveru, což umožňuje přístup k datům z různých zařízení a míst.

Příklady: Google Drive, Dropbox, OneDrive

### Ukázka kodu

      // Uložení souboru na Google Drive (vyžaduje nastavení Google Drive API)
      File fileMetadata = new File();
      fileMetadata.setName("myfile.txt");
      
      java.io.File filePath = new java.io.File("path/to/file");
      FileContent mediaContent = new FileContent("text/plain", filePath);
      
      Drive.Files.Create request = driveService.files().create(fileMetadata, mediaContent);
      File file = request.execute();
      
      // Načtení souboru z Google Drive
      Drive.Files.Get request = driveService.files().get(fileId);
      File file = request.execute();


## Firebase Realtime Database

### Použití

Ukládání a synchronizace dat v reálném čase mezi klienty.

### Základní kód
      // Uložení dat do Firebase Realtime Database
      FirebaseDatabase database = FirebaseDatabase.getInstance();
      DatabaseReference myRef = database.getReference("message");
      myRef.setValue("Hello, World!");
      
      // Načtení dat z Firebase Realtime Database
      myRef.addValueEventListener(new ValueEventListener() {
          @Override
          public void onDataChange(DataSnapshot dataSnapshot) {
              String value = dataSnapshot.getValue(String.class);
          }

          @Override
          public void onCancelled(DatabaseError error) {
              // Handle possible errors.
          }
      });


## SQLite Databáze

### Použití

Ukládání strukturovaných dat a provádění složitějších dotazů, jako například kontakty, zprávy nebo záznamy.

### Základní kód

      // Vytvoření SQLite databáze
      public class MyDatabaseHelper extends SQLiteOpenHelper {
          private static final String DATABASE_NAME = "mydatabase.db";
          private static final int DATABASE_VERSION = 1;
      
          public MyDatabaseHelper(Context context) {
              super(context, DATABASE_NAME, null, DATABASE_VERSION);
          }

          @Override
          public void onCreate(SQLiteDatabase db) {
              db.execSQL("CREATE TABLE mytable (id INTEGER PRIMARY KEY, name TEXT)");
          }

          @Override
          public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
              db.execSQL("DROP TABLE IF EXISTS mytable");
              onCreate(db);
          }
      }
      
      // Vložení dat do SQLite databáze
      MyDatabaseHelper dbHelper = new MyDatabaseHelper(this);
      SQLiteDatabase db = dbHelper.getWritableDatabase();
      ContentValues values = new ContentValues();
      values.put("name", "Alice");
      db.insert("mytable", null, values);

      // Načtení dat ze SQLite databáze
      Cursor cursor = db.query("mytable", new String[]{"id", "name"}, null, null, null, null, null);
      if (cursor.moveToFirst()) {
          String name = cursor.getString(cursor.getColumnIndex("name"));
      }
      cursor.close();


## Room Persistence Library
Room poskytuje moderní abstrakční vrstvu nad SQLite, která zjednodušuje práci s databázemi. Používá se pro aplikace, které potřebují strukturované ukládání dat s minimálním rizikem chyb.

      // Definice entity
      @Entity(tableName = "mytable")
      public class MyEntity {
          @PrimaryKey(autoGenerate = true)
          public int id;

          @ColumnInfo(name = "name")
          public String name;
      }
      
      // Definice DAO
      @Dao
      public interface MyDao {
          @Insert
          void insert(MyEntity entity);

          @Query("SELECT * FROM mytable")
          List<MyEntity> getAll();
      }

      // Definice databáze
      @Database(entities = {MyEntity.class}, version = 1)
      public abstract class MyDatabase extends RoomDatabase {
          public abstract MyDao myDao();
      }

      // Použití Room databáze
      MyDatabase db = Room.databaseBuilder(getApplicationContext(), MyDatabase.class, "mydatabase").build();
      MyDao myDao = db.myDao();
      
      // Vložení dat
      MyEntity entity = new MyEntity();
      entity.name = "Alice";
      myDao.insert(entity);
      
      // Načtení dat
      List<MyEntity> myEntities = myDao.getAll();







