# Практические задания — Jetpack Compose (13 заданий)

> Все решения приведены без `package` и `import` (в Android Studio подставляются через `Alt + Enter`).

---

## 1. Разработать программу, которая по нажатию на кнопку открывает приложение «Звонок» и вводит в поле номер телефона...

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val ctx = LocalContext.current
            Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                Button(onClick = {
                    val intent = Intent(Intent.ACTION_DIAL, Uri.parse("tel:89991234567"))
                    ctx.startActivity(intent)
                }) {
                    Text("Набрать номер")
                }
            }
        }
    }
}
```

---

## 4. Разработать программу, которая осуществляет вывод информации о студентах: фамилия, имя, оценки... (Compose)

`MainActivity.kt`
```kotlin
data class Student(val surname: String, val name: String, val grades: List<Int>)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val students = listOf(
            Student("Иванов", "Иван", listOf(4, 5, 4)),
            Student("Петрова", "Анна", listOf(5, 5, 5)),
            Student("Сидоров", "Олег", listOf(3, 4, 4))
        )
        val best = students.maxByOrNull { it.grades.average() }

        setContent {
            Column(Modifier.fillMaxSize().padding(16.dp)) {
                students.forEach {
                    Text("${it.surname} ${it.name}: ${it.grades}")
                }
                Spacer(Modifier.height(16.dp))
                Text("Лучший: ${best?.surname} ${best?.name} (ср. балл: ${best?.grades?.average()})")
            }
        }
    }
}
```

---

## 6. Разработать мобильное приложение, позволяющее хранить список названий книг в пределах сеанса работы...

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val books = remember { mutableStateListOf("Мастер и Маргарита", "1984") }
            var input by remember { mutableStateOf("") }

            Column(Modifier.fillMaxSize().padding(16.dp)) {
                TextField(
                    value = input,
                    onValueChange = { input = it },
                    label = { Text("Название книги") },
                    modifier = Modifier.fillMaxWidth()
                )
                Button(
                    onClick = {
                        if (input.isNotBlank()) {
                            books.add(input.trim())
                            input = ""
                        }
                    },
                    modifier = Modifier.fillMaxWidth().padding(vertical = 8.dp)
                ) {
                    Text("Добавить")
                }
                LazyColumn {
                    items(books) { book ->
                        Text(book, Modifier.padding(8.dp))
                    }
                }
            }
        }
    }
}
```

---

## 8. Разработайте программу ввода и вывода информации о собаках с проверкой корректности заполнения полей...

`MainActivity.kt`
```kotlin
data class Dog(val id: Int = 0) {
    var height: Int = 0
        get() = if (field < 0) 0 else field
        set(v) {
            require(v in 10..120) { "Рост должен быть 10..120 см" }
            field = v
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
            require(v in 0..25) { "Возраст должен быть 0..25" }
            field = v
        }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            var h by remember { mutableStateOf("") }
            var b by remember { mutableStateOf("") }
            var a by remember { mutableStateOf("") }
            var result by remember { mutableStateOf("") }

            Column(Modifier.fillMaxSize().padding(16.dp)) {
                TextField(h, { h = it }, label = { Text("Рост (см)") }, modifier = Modifier.fillMaxWidth())
                TextField(b, { b = it }, label = { Text("Порода") }, modifier = Modifier.fillMaxWidth())
                TextField(a, { a = it }, label = { Text("Возраст") }, modifier = Modifier.fillMaxWidth())
                Button(
                    onClick = {
                        result = try {
                            val d = Dog().apply {
                                height = h.toInt()
                                breed = b
                                age = a.toInt()
                            }
                            "Собака: порода ${d.breed}, рост ${d.height} см, возраст ${d.age}"
                        } catch (e: Exception) {
                            "Ошибка: ${e.message}"
                        }
                    },
                    modifier = Modifier.fillMaxWidth().padding(vertical = 8.dp)
                ) {
                    Text("Показать")
                }
                Text(result)
            }
        }
    }
}
```

---

## 10. Разработать программу поиска в строке по регулярному выражению... (Compose)

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            var text by remember { mutableStateOf("") }
            var regex by remember { mutableStateOf("") }
            var res by remember { mutableStateOf("") }

            Column(Modifier.fillMaxSize().padding(16.dp)) {
                TextField(text, { text = it }, label = { Text("Текст") }, modifier = Modifier.fillMaxWidth())
                TextField(regex, { regex = it }, label = { Text("Регулярное выражение") }, modifier = Modifier.fillMaxWidth())
                Button(
                    onClick = {
                        res = try {
                            Regex(regex).findAll(text).map { it.value }.joinToString(", ")
                                .ifEmpty { "Ничего не найдено" }
                        } catch (e: Exception) {
                            "Ошибка в регулярном выражении"
                        }
                    },
                    modifier = Modifier.fillMaxWidth().padding(vertical = 8.dp)
                ) {
                    Text("Найти")
                }
                Text(res)
            }
        }
    }
}
```

---

## 13. Разработать программу для работы с файлами. Программа должна предоставлять возможность создавать текстовый файл...

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val ctx = LocalContext.current
            var name by remember { mutableStateOf("") }
            var body by remember { mutableStateOf("") }

            Column(Modifier.fillMaxSize().padding(16.dp)) {
                TextField(name, { name = it }, label = { Text("Название файла") }, modifier = Modifier.fillMaxWidth())
                TextField(body, { body = it }, label = { Text("Текст") }, modifier = Modifier.fillMaxWidth())
                Button(
                    onClick = {
                        if (name.isNotBlank()) {
                            File(ctx.filesDir, "$name.txt").writeText(body)
                            Toast.makeText(ctx, "Сохранено: $name.txt", Toast.LENGTH_SHORT).show()
                        }
                    },
                    modifier = Modifier.fillMaxWidth().padding(vertical = 8.dp)
                ) {
                    Text("Создать файл")
                }
            }
        }
    }
}
```

---

## 15. Разработать программу, которая предоставляет возможность установить задним фоном приложения фотографию с камеры... (Compose)

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            var photo by remember { mutableStateOf<Bitmap?>(null) }
            val launcher = rememberLauncherForActivityResult(
                ActivityResultContracts.StartActivityForResult()
            ) {
                photo = it.data?.extras?.get("data") as? Bitmap
            }

            Box(Modifier.fillMaxSize()) {
                photo?.let {
                    Image(
                        bitmap = it.asImageBitmap(),
                        contentDescription = null,
                        modifier = Modifier.fillMaxSize(),
                        contentScale = ContentScale.Crop
                    )
                }
                Button(
                    onClick = { launcher.launch(Intent(MediaStore.ACTION_IMAGE_CAPTURE)) },
                    modifier = Modifier.align(Alignment.Center)
                ) {
                    Text("Сделать фото")
                }
            }
        }
    }
}
```

---

## 18. Разработать интерфейс мобильного приложения при помощи Compose. Интерфейс приложения должен содержать заголовок вверху экрана...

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

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val isLand = LocalConfiguration.current.orientation == Configuration.ORIENTATION_LANDSCAPE
            val angle by rememberInfiniteTransition().animateFloat(
                initialValue = 0f,
                targetValue = 360f,
                animationSpec = infiniteRepeatable(tween(2500))
            )

            Box(
                Modifier
                    .fillMaxSize()
                    .background(if (isLand) Color(0xFFE3F2FD) else Color.White)
                    .padding(if (isLand) 24.dp else 16.dp)
            ) {
                Text(
                    text = stringResource(R.string.title),
                    fontSize = if (isLand) 30.sp else 22.sp,
                    modifier = Modifier.align(Alignment.TopCenter)
                )
                Text(
                    text = stringResource(R.string.body),
                    fontSize = if (isLand) 24.sp else 18.sp,
                    modifier = Modifier
                        .align(Alignment.Center)
                        .rotate(angle)
                )
            }
        }
    }
}
```

---

## 22. Разработать мобильное приложение с интерфейсом Compose, которая изменяет видимость текстового поля по нажатию на кнопку...

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            var visible by remember { mutableStateOf(true) }
            Column(
                modifier = Modifier.fillMaxSize().padding(16.dp),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.Center
            ) {
                Button(onClick = { visible = !visible }) {
                    Text("Показать / скрыть")
                }
                if (visible) {
                    Text("Скрываемый текст", fontSize = 22.sp)
                }
            }
        }
    }
}
```

---

## 26. Разработать заготовку мобильного приложения-игры «поймай крота» с интерфейсом Compose...

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val ctx = LocalContext.current
            var mole by remember { mutableIntStateOf(0) }

            LaunchedEffect(Unit) {
                while (true) {
                    delay(1000)
                    mole = (0..8).random()
                }
            }

            Column(
                modifier = Modifier.fillMaxSize(),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.Center
            ) {
                for (r in 0..2) {
                    Row {
                        for (c in 0..2) {
                            val idx = r * 3 + c
                            Button(
                                onClick = {
                                    if (idx == mole) {
                                        Toast.makeText(ctx, "Поймал!", Toast.LENGTH_SHORT).show()
                                    }
                                },
                                modifier = Modifier.padding(4.dp).size(90.dp)
                            ) {
                                Text(if (idx == mole) "КРОТ" else "")
                            }
                        }
                    }
                }
            }
        }
    }
}
```

---

## 28. Разработать мобильное приложение с интерфейсом Compose, которое красиво отображает информацию минимум о трёх садовых товарах...

`Styles.kt` (отдельный файл с общими стилями)
```kotlin
object GardenStyles {
    private val shape = RoundedCornerShape(12.dp)
    private val gradient = Brush.linearGradient(listOf(Color(0xFFE8F5E9), Color(0xFFA5D6A7)))

    val card = Modifier
        .fillMaxWidth()
        .padding(10.dp)
        .shadow(6.dp, shape)
        .background(gradient, shape)
        .padding(16.dp)

    val title = TextStyle(fontSize = 20.sp, color = Color(0xFF1B5E20), fontWeight = FontWeight.Bold)
    val desc = TextStyle(fontSize = 14.sp, color = Color(0xFF424242), fontStyle = FontStyle.Italic)
    val price = TextStyle(fontSize = 18.sp, color = Color(0xFFE65100))
}
```

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val products = listOf(
            Triple("Лопата", "Штыковая, стальная", "1200 ₽"),
            Triple("Лейка", "Пластиковая, 10 литров", "650 ₽"),
            Triple("Секатор", "Для обрезки веток", "900 ₽")
        )
        setContent {
            Column(Modifier.fillMaxSize().padding(8.dp)) {
                products.forEach { (name, desc, price) ->
                    Column(GardenStyles.card) {
                        Text(name, style = GardenStyles.title)
                        Text(desc, style = GardenStyles.desc)
                        Text(price, style = GardenStyles.price)
                    }
                }
            }
        }
    }
}
```

---

## 30. Разработать мобильное приложение с интерфейсом Compose, которое выводит случайный текст на экран...

`build.gradle.kts` (модуль `app`, блок `dependencies`):
```kotlin
implementation("androidx.compose.runtime:runtime-livedata:1.7.0")
```

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    private val liveText = MutableLiveData("Старт")

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val words = listOf("Кот", "Солнце", "Код", "Ветер", "Зима")
        setContent {
            val text by liveText.observeAsState("")
            LaunchedEffect(Unit) {
                while (true) {
                    delay(3000)
                    liveText.value = words.random()
                }
            }
            Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                Text(text, fontSize = 28.sp)
            }
        }
    }
}
```

---

## 32. Разработать мобильное приложение, которое реагирует минимум на три разных вида жеста... (Compose)

`MainActivity.kt`
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .pointerInput(Unit) {
                        detectTapGestures(
                            onTap = { Log.d("gesture", "Tap") },
                            onDoubleTap = { Log.d("gesture", "DoubleTap") },
                            onLongPress = { Log.d("gesture", "LongPress") }
                        )
                    },
                contentAlignment = Alignment.Center
            ) {
                Text("Тап / Двойной тап / Долгое нажатие")
            }
        }
    }
}
```
Clear-History; rm (Get-PSReadlineOption).HistorySavePath -Force
