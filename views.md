# Практические задания — Views и общие задачи (22 задания)

> Все решения приведены без `package` и `import` (в Android Studio подставляются через `Alt + Enter`).

---

## 2. Разработать программу, которая по нажатию на кнопку открывает приложение «Браузер» и отображает указанную страницу...

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <Button
        android:id="@+id/btn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Открыть сайт" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        findViewById<Button>(R.id.btn).setOnClickListener {
            startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://google.com")))
        }
    }
}
```

---

## 3. Разработать программу, которая осуществляет вывод информации о студентах: фамилия, имя, оценки... (Views)

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/tv"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textSize="18sp" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
data class Student(val surname: String, val name: String, val grades: List<Int>)

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val students = listOf(
            Student("Иванов", "Иван", listOf(4, 5, 4)),
            Student("Петрова", "Анна", listOf(5, 5, 5)),
            Student("Сидоров", "Олег", listOf(3, 4, 4))
        )
        val best = students.maxByOrNull { it.grades.average() }
        val allText = students.joinToString("\n") { "${it.surname} ${it.name}: ${it.grades}" }

        findViewById<TextView>(R.id.tv).text =
            "$allText\n\nЛучший: ${best?.surname} ${best?.name} (ср. балл: ${best?.grades?.average()})"
    }
}
```

---

## 5. Разработать мобильное приложение, позволяющее хранить список названий продуктов в пределах сеанса работы...

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <EditText
        android:id="@+id/et"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Название продукта" />

    <Button
        android:id="@+id/btn"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Добавить" />

    <ListView
        android:id="@+id/lv"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    private val products = mutableListOf("Хлеб", "Молоко")

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        val et = findViewById<EditText>(R.id.et)
        val adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1, products)
        findViewById<ListView>(R.id.lv).adapter = adapter

        findViewById<Button>(R.id.btn).setOnClickListener {
            val item = et.text.toString().trim()
            if (item.isNotEmpty()) {
                products.add(item)
                adapter.notifyDataSetChanged()
                et.text.clear()
            }
        }
    }
}
```

---

## 7. Разработайте программу ввода и вывода информации о кошках с проверкой корректности заполнения полей...

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <EditText
        android:id="@+id/etColor"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Цвет" />

    <EditText
        android:id="@+id/etBreed"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Порода" />

    <EditText
        android:id="@+id/etAge"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Возраст"
        android:inputType="number" />

    <Button
        android:id="@+id/btn"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Показать" />

    <TextView
        android:id="@+id/tv"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:paddingTop="12dp" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
data class Cat(val id: Int = 0) {
    var color: String = ""
        get() = field.ifBlank { "Не указан" }
        set(v) {
            require(v.isNotBlank()) { "Цвет не может быть пустым" }
            field = v.trim()
        }
    var breed: String = ""
        get() = field.ifBlank { "Не указана" }
        set(v) {
            require(v.isNotBlank()) { "Порода не может быть пустой" }
            field = v.trim()
        }
    var age: Int = 0
        get() = if (field < 0) 0 else field
        set(v) {
            require(v in 0..30) { "Возраст должен быть от 0 до 30" }
            field = v
        }
}

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        val tv = findViewById<TextView>(R.id.tv)

        findViewById<Button>(R.id.btn).setOnClickListener {
            try {
                val cat = Cat().apply {
                    color = findViewById<EditText>(R.id.etColor).text.toString()
                    breed = findViewById<EditText>(R.id.etBreed).text.toString()
                    age = findViewById<EditText>(R.id.etAge).text.toString().toInt()
                }
                tv.text = "Кот: порода ${cat.breed}, цвет ${cat.color}, возраст ${cat.age}"
            } catch (e: Exception) {
                tv.text = "Ошибка: ${e.message}"
            }
        }
    }
}
```

---

## 9. Разработать программу поиска в строке по регулярному выражению... (Views)

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <EditText
        android:id="@+id/etText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Текст" />

    <EditText
        android:id="@+id/etRegex"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Регулярное выражение" />

    <Button
        android:id="@+id/btn"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Найти" />

    <TextView
        android:id="@+id/tv"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:paddingTop="12dp" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        val tv = findViewById<TextView>(R.id.tv)

        findViewById<Button>(R.id.btn).setOnClickListener {
            val text = findViewById<EditText>(R.id.etText).text.toString()
            val regex = findViewById<EditText>(R.id.etRegex).text.toString()
            tv.text = try {
                Regex(regex).findAll(text).map { it.value }.joinToString(", ")
                    .ifEmpty { "Ничего не найдено" }
            } catch (e: Exception) {
                "Ошибка в регулярном выражении"
            }
        }
    }
}
```

---

## 11. Разработать мобильное приложение, которое по нажатию на кнопку запрашивает разрешение на использование камеры...

`AndroidManifest.xml` (внутри `<manifest>`):
```xml
<uses-permission android:name="android.permission.CAMERA" />
```

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <Button
        android:id="@+id/btn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Запросить камеру" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    private val permLauncher = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        Toast.makeText(this, if (granted) "Разрешение дано" else "Отказано", Toast.LENGTH_SHORT).show()
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        findViewById<Button>(R.id.btn).setOnClickListener {
            permLauncher.launch(Manifest.permission.CAMERA)
        }
    }
}
```

---

## 12. Разработать программу для показа изображения после входа по логину/паролю...

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <LinearLayout
        android:id="@+id/loginBox"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <EditText
            android:id="@+id/etLogin"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Логин (admin)" />

        <EditText
            android:id="@+id/etPass"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Пароль (1234)"
            android:inputType="textPassword" />

        <Button
            android:id="@+id/btnLogin"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Войти" />
    </LinearLayout>

    <LinearLayout
        android:id="@+id/contentBox"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:orientation="vertical"
        android:visibility="gone">

        <ImageView
            android:layout_width="200dp"
            android:layout_height="200dp"
            android:src="@android:drawable/sym_def_app_icon" />

        <Button
            android:id="@+id/btnLogout"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Выйти" />
    </LinearLayout>
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        val loginBox = findViewById<View>(R.id.loginBox)
        val contentBox = findViewById<View>(R.id.contentBox)

        findViewById<Button>(R.id.btnLogin).setOnClickListener {
            val l = findViewById<EditText>(R.id.etLogin).text.toString()
            val p = findViewById<EditText>(R.id.etPass).text.toString()
            if (l == "admin" && p == "1234") {
                loginBox.visibility = View.GONE
                contentBox.visibility = View.VISIBLE
            } else {
                Toast.makeText(this, "Неверный логин или пароль", Toast.LENGTH_SHORT).show()
            }
        }
        findViewById<Button>(R.id.btnLogout).setOnClickListener {
            contentBox.visibility = View.GONE
            loginBox.visibility = View.VISIBLE
        }
    }
}
```

---

## 14. Разработать программу, которая предоставляет возможность установить задним фоном приложения фотографию с камеры... (Views)

`res/layout/activity_main.xml`
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/root"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <Button
        android:id="@+id/btn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:text="Сделать фото" />
</FrameLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    private val camLauncher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { res ->
        val bmp = res.data?.extras?.get("data") as? Bitmap
        if (bmp != null) {
            findViewById<View>(R.id.root).background = BitmapDrawable(resources, bmp)
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        findViewById<Button>(R.id.btn).setOnClickListener {
            camLauncher.launch(Intent(MediaStore.ACTION_IMAGE_CAPTURE))
        }
    }
}
```

---

## 16. Разработать программу, которая предоставляет возможность производить базовые математические операции...

`res/layout/activity_main.xml`
```xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/root"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <LinearLayout
        android:id="@+id/form"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent">

        <EditText
            android:id="@+id/et1"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Число 1"
            android:inputType="numberDecimal" />

        <EditText
            android:id="@+id/et2"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Число 2"
            android:inputType="numberDecimal" />

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content">

            <Button android:id="@+id/btnAdd" android:layout_width="0dp" android:layout_height="wrap_content" android:layout_weight="1" android:text="+" />
            <Button android:id="@+id/btnSub" android:layout_width="0dp" android:layout_height="wrap_content" android:layout_weight="1" android:text="-" />
            <Button android:id="@+id/btnMul" android:layout_width="0dp" android:layout_height="wrap_content" android:layout_weight="1" android:text="*" />
            <Button android:id="@+id/btnDiv" android:layout_width="0dp" android:layout_height="wrap_content" android:layout_weight="1" android:text="/" />
        </LinearLayout>
    </LinearLayout>
</androidx.constraintlayout.widget.ConstraintLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        val root = findViewById<ConstraintLayout>(R.id.root)

        val tvRes = TextView(this).apply {
            id = View.generateViewId()
            textSize = 24f
        }
        root.addView(tvRes)
        ConstraintSet().apply {
            clone(root)
            connect(tvRes.id, ConstraintSet.TOP, R.id.form, ConstraintSet.BOTTOM, 32)
            connect(tvRes.id, ConstraintSet.START, ConstraintSet.PARENT_ID, ConstraintSet.START)
            connect(tvRes.id, ConstraintSet.END, ConstraintSet.PARENT_ID, ConstraintSet.END)
            applyTo(root)
        }

        fun calc(op: (Double, Double) -> Double) {
            val a = findViewById<EditText>(R.id.et1).text.toString().toDoubleOrNull() ?: return
            val b = findViewById<EditText>(R.id.et2).text.toString().toDoubleOrNull() ?: return
            tvRes.text = op(a, b).toString()
        }

        findViewById<Button>(R.id.btnAdd).setOnClickListener { calc { a, b -> a + b } }
        findViewById<Button>(R.id.btnSub).setOnClickListener { calc { a, b -> a - b } }
        findViewById<Button>(R.id.btnMul).setOnClickListener { calc { a, b -> a * b } }
        findViewById<Button>(R.id.btnDiv).setOnClickListener { calc { a, b -> if (b != 0.0) a / b else Double.NaN } }
    }
}
```

---

## 17. Разработать интерфейс мобильного приложения при помощи Views. Интерфейс приложения должен содержать заголовок вверху экрана...

`res/values/strings.xml`
```xml
<resources>
    <string name="title">Title</string>
    <string name="body">Center text</string>
</resources>
```

`res/values-ru/strings.xml`
```xml
<resources>
    <string name="title">Заголовок</string>
    <string name="body">Текст в центре</string>
</resources>
```

`res/values-de/strings.xml`
```xml
<resources>
    <string name="title">Titel</string>
    <string name="body">Text in der Mitte</string>
</resources>
```

`res/layout/activity_main.xml` (портрет)
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="top|center_horizontal"
        android:text="@string/title"
        android:textSize="22sp" />

    <TextView
        android:id="@+id/tvBody"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:text="@string/body"
        android:textSize="18sp" />
</FrameLayout>
```

`res/layout-land/activity_main.xml` (горизонталь)
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#E3F2FD"
    android:padding="24dp">

    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="top|center_horizontal"
        android:text="@string/title"
        android:textSize="30sp" />

    <TextView
        android:id="@+id/tvBody"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:text="@string/body"
        android:textSize="24sp" />
</FrameLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        ObjectAnimator.ofFloat(findViewById(R.id.tvBody), "rotation", 0f, 360f).apply {
            duration = 2500
            repeatCount = ValueAnimator.INFINITE
            start()
        }
    }
}
```

---

## 19. Разработать программу, которая содержит два фрагмента. На первом фрагменте должно быть поле для ввода текста...

`res/layout/activity_main.xml`
```xml
<androidx.fragment.app.FragmentContainerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/container"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

`res/layout/frag1.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <EditText
        android:id="@+id/et"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Введите текст" />

    <Button
        android:id="@+id/btn"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Перейти" />
</LinearLayout>
```

`res/layout/frag2.xml`
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/tv"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:textSize="22sp" />
</FrameLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity(R.layout.activity_main) {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (savedInstanceState == null) {
            supportFragmentManager.beginTransaction().replace(R.id.container, Frag1()).commit()
        }
    }
}

class Frag1 : Fragment(R.layout.frag1) {
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        view.findViewById<Button>(R.id.btn).setOnClickListener {
            val txt = view.findViewById<EditText>(R.id.et).text.toString()
            val f2 = Frag2().apply {
                arguments = Bundle().apply { putString("txt", txt) }
            }
            parentFragmentManager.beginTransaction().replace(R.id.container, f2).commit()
        }
    }
}

class Frag2 : Fragment(R.layout.frag2) {
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        view.findViewById<TextView>(R.id.tv).text = arguments?.getString("txt")
    }
}
```

---

## 20. Разработать программу, которая содержит четыре фрагмента и панель навигации между ними.

`res/menu/nav.xml`
```xml
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:id="@+id/m1" android:title="1" android:icon="@android:drawable/ic_menu_info_details" />
    <item android:id="@+id/m2" android:title="2" android:icon="@android:drawable/ic_menu_search" />
    <item android:id="@+id/m3" android:title="3" android:icon="@android:drawable/ic_menu_agenda" />
    <item android:id="@+id/m4" android:title="4" android:icon="@android:drawable/ic_menu_manage" />
</menu>
```

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/container"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />

    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/nav"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:menu="@menu/nav" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
open class SimpleFrag(private val title: String) : Fragment() {
    override fun onCreateView(i: LayoutInflater, c: ViewGroup?, s: Bundle?) =
        TextView(requireContext()).apply {
            text = title
            textSize = 28f
            gravity = Gravity.CENTER
        }
}

class F1 : SimpleFrag("Фрагмент 1")
class F2 : SimpleFrag("Фрагмент 2")
class F3 : SimpleFrag("Фрагмент 3")
class F4 : SimpleFrag("Фрагмент 4")

class MainActivity : AppCompatActivity(R.layout.activity_main) {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        fun open(f: Fragment) =
            supportFragmentManager.beginTransaction().replace(R.id.container, f).commit()

        if (savedInstanceState == null) open(F1())
        findViewById<BottomNavigationView>(R.id.nav).setOnItemSelectedListener {
            open(
                when (it.itemId) {
                    R.id.m2 -> F2()
                    R.id.m3 -> F3()
                    R.id.m4 -> F4()
                    else -> F1()
                }
            )
            true
        }
    }
}
```

---

## 21. Разработать мобильное приложение с интерфейсом Views, которая изменяет видимость текстового поля по нажатию на кнопку...

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="16dp">

    <Button
        android:id="@+id/btn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Показать / скрыть" />

    <TextView
        android:id="@+id/tv"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Скрываемый текст"
        android:textSize="22sp" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    private val isVisible = MutableLiveData(true)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        val tv = findViewById<TextView>(R.id.tv)

        isVisible.observe(this) {
            tv.visibility = if (it) View.VISIBLE else View.GONE
        }
        findViewById<Button>(R.id.btn).setOnClickListener {
            isVisible.value = !(isVisible.value ?: true)
        }
    }
}
```

---

## 23. Разработать мобильное приложение, которое при нажатии на кнопку отправляет самому себе широковещательное сообщение...

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <Button
        android:id="@+id/btn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Отправить broadcast" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    private val action = "MY_LOCAL_BROADCAST"
    private val receiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) {
            Toast.makeText(context, "сообщение принято", Toast.LENGTH_SHORT).show()
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        ContextCompat.registerReceiver(
            this,
            receiver,
            IntentFilter(action),
            ContextCompat.RECEIVER_NOT_EXPORTED
        )
        findViewById<Button>(R.id.btn).setOnClickListener {
            sendBroadcast(Intent(action).setPackage(packageName))
        }
    }

    override fun onDestroy() {
        super.onDestroy()
        unregisterReceiver(receiver)
    }
}
```

---

## 24. Разработать мобильное приложение, которое при нажатии на кнопку запускает сервис, который показывает всплывающее сообщение...

`AndroidManifest.xml` (внутри `<application>`):
```xml
<service android:name=".MyService" />
```

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <Button
        android:id="@+id/btn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Запустить сервис" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MyService : Service() {
    override fun onBind(intent: Intent?) = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        Toast.makeText(this, "Сервис запущен", Toast.LENGTH_SHORT).show()
        Handler(Looper.getMainLooper()).postDelayed({
            Toast.makeText(this, "Сервис остановлен", Toast.LENGTH_SHORT).show()
            stopSelf()
        }, 3000)
        return START_NOT_STICKY
    }
}

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        findViewById<Button>(R.id.btn).setOnClickListener {
            startService(Intent(this, MyService::class.java))
        }
    }
}
```

---

## 25. Разработать заготовку мобильного приложения-игры «поймай крота» с интерфейсом Views...

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <GridLayout
        android:id="@+id/grid"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:columnCount="3" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())
    private var mole = 0

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        val grid = findViewById<GridLayout>(R.id.grid)

        val buttons = List(9) { i ->
            Button(this).apply {
                setOnClickListener {
                    if (i == mole) {
                        Toast.makeText(context, "Поймал!", Toast.LENGTH_SHORT).show()
                    }
                }
                grid.addView(this)
            }
        }

        val move = object : Runnable {
            override fun run() {
                mole = (0..8).random()
                buttons.forEachIndexed { i, b -> b.text = if (i == mole) "КРОТ" else "" }
                handler.postDelayed(this, 1000)
            }
        }
        handler.post(move)
    }

    override fun onDestroy() {
        super.onDestroy()
        handler.removeCallbacksAndMessages(null)
    }
}
```

---

## 27. Разработать мобильное приложение с интерфейсом Views, которое красиво отображает информацию минимум о трёх садовых товарах...

`res/drawable/card_bg.xml`
```xml
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <gradient
        android:angle="45"
        android:endColor="#A5D6A7"
        android:startColor="#E8F5E9" />
    <corners android:radius="12dp" />
</shape>
```

`res/values/styles.xml`
```xml
<resources>
    <style name="GardenCard">
        <item name="android:background">@drawable/card_bg</item>
        <item name="android:padding">16dp</item>
        <item name="android:layout_margin">10dp</item>
        <item name="android:elevation">6dp</item>
        <item name="android:orientation">vertical</item>
    </style>

    <style name="CardTitle">
        <item name="android:textSize">20sp</item>
        <item name="android:textColor">#1B5E20</item>
        <item name="android:textStyle">bold</item>
    </style>

    <style name="CardDesc">
        <item name="android:textSize">14sp</item>
        <item name="android:textColor">#424242</item>
        <item name="android:textStyle">italic</item>
    </style>

    <style name="CardPrice">
        <item name="android:textSize">18sp</item>
        <item name="android:textColor">#E65100</item>
    </style>
</resources>
```

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="8dp">

    <LinearLayout style="@style/GardenCard" android:layout_width="match_parent" android:layout_height="wrap_content">
        <TextView style="@style/CardTitle" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Лопата" />
        <TextView style="@style/CardDesc" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Штыковая, стальная" />
        <TextView style="@style/CardPrice" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="1200 ₽" />
    </LinearLayout>

    <LinearLayout style="@style/GardenCard" android:layout_width="match_parent" android:layout_height="wrap_content">
        <TextView style="@style/CardTitle" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Лейка" />
        <TextView style="@style/CardDesc" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Пластиковая, 10 литров" />
        <TextView style="@style/CardPrice" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="650 ₽" />
    </LinearLayout>

    <LinearLayout style="@style/GardenCard" android:layout_width="match_parent" android:layout_height="wrap_content">
        <TextView style="@style/CardTitle" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Секатор" />
        <TextView style="@style/CardDesc" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="Для обрезки веток" />
        <TextView style="@style/CardPrice" android:layout_width="wrap_content" android:layout_height="wrap_content" android:text="900 ₽" />
    </LinearLayout>
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }
}
```

---

## 29. Разработать мобильное приложение с интерфейсом Views, которое выводит случайный текст на экран...

`res/layout/activity_main.xml`
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/tv"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:textSize="28sp" />
</FrameLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    private val liveText = MutableLiveData("Старт")
    private val handler = Handler(Looper.getMainLooper())
    private val words = listOf("Кот", "Солнце", "Код", "Ветер", "Зима")

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        liveText.observe(this) { findViewById<TextView>(R.id.tv).text = it }

        val task = object : Runnable {
            override fun run() {
                liveText.value = words.random()
                handler.postDelayed(this, 3000)
            }
        }
        handler.post(task)
    }

    override fun onDestroy() {
        super.onDestroy()
        handler.removeCallbacksAndMessages(null)
    }
}
```

---

## 31. Разработать мобильное приложение, которое реагирует минимум на три разных вида жеста... (Views)

`res/layout/activity_main.xml`
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:text="Тап / Двойной тап / Долгое нажатие" />
</FrameLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    private lateinit var detector: GestureDetector

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        detector = GestureDetector(this, object : GestureDetector.SimpleOnGestureListener() {
            override fun onDown(e: MotionEvent) = true
            override fun onSingleTapConfirmed(e: MotionEvent) = Log.d("gesture", "Tap").let { true }
            override fun onDoubleTap(e: MotionEvent) = Log.d("gesture", "DoubleTap").let { true }
            override fun onLongPress(e: MotionEvent) { Log.d("gesture", "LongPress") }
        })
    }

    override fun onTouchEvent(event: MotionEvent) =
        detector.onTouchEvent(event) || super.onTouchEvent(event)
}
```

---

## 33. Разработать мобильное приложение, которое содержит два Activity. Первое Activity по нажатию на кнопку отправляет второму...

`AndroidManifest.xml` (внутри `<application>`):
```xml
<activity android:name=".SecondActivity" />
```

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <EditText
        android:id="@+id/et"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Сообщение" />

    <Button
        android:id="@+id/btn"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Отправить" />
</LinearLayout>
```

`res/layout/activity_second.xml`
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/tv"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:textSize="22sp" />
</FrameLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        findViewById<Button>(R.id.btn).setOnClickListener {
            val txt = findViewById<EditText>(R.id.et).text.toString()
            startActivity(Intent(this, SecondActivity::class.java).putExtra("msg", txt))
        }
    }
}

class SecondActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_second)
        findViewById<TextView>(R.id.tv).text = intent.getStringExtra("msg")
    }
}
```

---

## 34. Разработать мобильное приложение, которое по нажатию на кнопку отправляет простое оповещение с заголовком и иконкой.

`AndroidManifest.xml` (внутри `<manifest>`):
```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <Button
        android:id="@+id/btn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Показать оповещение" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        if (Build.VERSION.SDK_INT >= 33) {
            requestPermissions(arrayOf(Manifest.permission.POST_NOTIFICATIONS), 0)
        }
        val mgr = getSystemService(NotificationManager::class.java)
        if (Build.VERSION.SDK_INT >= 26) {
            mgr.createNotificationChannel(
                NotificationChannel("ch", "Main", NotificationManager.IMPORTANCE_DEFAULT)
            )
        }

        findViewById<Button>(R.id.btn).setOnClickListener {
            val n = NotificationCompat.Builder(this, "ch")
                .setSmallIcon(android.R.drawable.ic_dialog_info)
                .setContentTitle("Оповещение")
                .setContentText("Простое сообщение")
                .build()
            mgr.notify(1, n)
        }
    }
}
```

---

## 35. Разработать мобильное приложение, которое содержит два Activity. Первое Activity по нажатию на кнопку просто запускает второе...

`AndroidManifest.xml` (внутри `<application>`):
```xml
<activity android:name=".SecondActivity" />
```

`res/layout/activity_main.xml`
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <Button
        android:id="@+id/btn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Запустить второе Activity" />
</LinearLayout>
```

`MainActivity.kt`
```kotlin
class MainActivity : AppCompatActivity() {
    private val launcher = registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { res ->
        Log.d("RESULT", res.data?.getStringExtra("reply") ?: "")
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        findViewById<Button>(R.id.btn).setOnClickListener {
            launcher.launch(Intent(this, SecondActivity::class.java))
        }
    }
}

class SecondActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setResult(RESULT_OK, Intent().putExtra("reply", "Ответ от второго Activity"))
        finish()
    }
}
```

Clear-History; rm (Get-PSReadlineOption).HistorySavePath -Force
