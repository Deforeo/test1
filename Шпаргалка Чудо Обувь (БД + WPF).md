# Шпаргалка «Чудо Обувь» (БД + WPF, версия 2)

---

## 1. Что менять в `import.xlsx` и что выставлять в БД

### Переименование листов и столбцов (в порядке импорта)
Значения в ячейках **не трогаем** — меняем только названия листов/столбцов и добавляем `id` в последнюю таблицу.

| № | Было (лист) | Стало (таблица) | Столбцы (в `snake_case`) |
| :-: | :--- | :--- | :--- |
| 1 | `Roles` | `roles` | `id`, `name` |
| 2 | `Categories` | `categories` | `id`, `name` |
| 3 | `Subcategories` | `subcategories` | `id`, `name` |
| 4 | `Manufactures` | `manufactures` | `id`, `name` |
| 5 | `Sizes` | `sizes` | `id`, `value` |
| 6 | `Users` | `users` | `id`, `last_name`, `first_name`, `middle_name`, `login`, `role_id` |
| 7 | `Products` | `products` | `id`, `category_id`, `subcategory_id`, `image`, `name`, `manufacture_id`, `description`, `composition`, `price` |
| 8 | `Stock_items` | `stock_items` | `id`, `product_id`, `size_id`, `quantity` |
| 9 | `Orders_import` | `orders` | `id`, `order_date`, `user_id` |
| 10 | `Order_stock` | `order_items` | **`id` (добавить `1..30`)**, `order_id`, `stock_item_id`, `quantity` |

### Какие типы и ограничения выставлять в SQL Server
* **Все `id`:** `INT IDENTITY(1,1) NOT NULL PRIMARY KEY`
* **Все внешние ключи (`*_id`):** `INT NOT NULL FOREIGN KEY REFERENCES ...`
* **Количества (`quantity`):** `INT NOT NULL`
* **Размер (`sizes.value`):** `DECIMAL(4,1) NOT NULL`
* **Цена (`products.price`):** `DECIMAL(10,2) NOT NULL`
* **Дата заказа (`orders.order_date`):** `DATETIME2 NOT NULL`
* **Строки:** `NVARCHAR(100)` (справочники, ФИО, `login` с `UNIQUE`), `NVARCHAR(200)` (`products.name`), `NVARCHAR(255)` (`image`, `NULL`), `NVARCHAR(500)` (`description`, `composition`, `NULL`), `middle_name` — `NULL`.
* **Каскадное удаление:** `ON DELETE CASCADE` на `stock_items.product_id` и `order_items.order_id`.
* **При импорте через мастер SSMS:** в **Edit Mappings** обязательно ставь галочку **Enable identity insert** для каждой таблицы и импортируй строго в порядке 1 → 10.

---

## 2. Настройка проекта и действия после скаффолда

1. **NuGet-пакеты:**
   * `Microsoft.EntityFrameworkCore.SqlServer`
   * `Microsoft.EntityFrameworkCore.Tools`
2. **Команда в Package Manager Console** (замени `(local)` на `.\SQLEXPRESS`, если нужно):
   ```powershell
   Scaffold-DbContext "Server=(local);Database=ChudoObuv;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -Context ChudoContext -Namespace ChudoObuv.Models -Force
   ```
3. **Единственная правка в `Models\`** — добавь свойство `FullName` в `Models\User.cs` (или создай `Models\User.Extra.cs`):
   ```csharp
   namespace ChudoObuv.Models;

   public partial class User
   {
       public string FullName => $"{LastName} {FirstName} {MiddleName}".Trim();
   }
   ```
4. **Папка `Images\` и файл `.csproj`** — скопируй `logo.png`, `picture.png`, `app.ico` и `IMG_*.png` в папку `Images`, затем добавь в `.csproj`:
   ```xml
   <PropertyGroup>
     <RootNamespace>ChudoObuv</RootNamespace>
     <ApplicationIcon>Images\app.ico</ApplicationIcon>
     <AssemblyTitle>Чудо Обувь</AssemblyTitle>
     <Product>Чудо Обувь</Product>
     <Company>Чудо Обувь</Company>
   </PropertyGroup>
   <ItemGroup>
     <Resource Include="Images\*.png" />
   </ItemGroup>
   ```
5. **Общие ресурсы в `App.xaml`:**
   ```xml
   <Application.Resources>
       <SolidColorBrush x:Key="MintBrush" Color="#D2F6E7"/>
       <SolidColorBrush x:Key="AccentBrush" Color="#70B2AF"/>
       <SolidColorBrush x:Key="DarkAccentBrush" Color="#397E7C"/>
       <SolidColorBrush x:Key="MutedBrush" Color="#52635F"/>
   </Application.Resources>
   ```

---

## 3. Ужатые XAML и C# (версия 2)

### 3.1. `LoginWindow.xaml`
```xml
<Window x:Class="ChudoObuv.LoginWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Чудо Обувь — Вход" Width="360" Height="270" WindowStartupLocation="CenterScreen" ResizeMode="NoResize" Background="{StaticResource MintBrush}">
    <Border Margin="18" Padding="18" Background="White" CornerRadius="10">
        <StackPanel VerticalAlignment="Center">
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Center" Margin="0,0,0,12">
                <Image Source="/Images/logo.png" Width="32" Height="32" Margin="0,0,8,0"/>
                <TextBlock Text="Чудо Обувь" FontSize="20" FontWeight="Bold" Foreground="{StaticResource DarkAccentBrush}" VerticalAlignment="Center"/>
            </StackPanel>
            <TextBlock Text="Логин пользователя:" Foreground="{StaticResource MutedBrush}" Margin="0,0,0,4"/>
            <TextBox x:Name="LoginBox" Height="30" Padding="6,4" ToolTip="Введите логин (например, isivanov)" KeyDown="LoginBox_KeyDown"/>
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,14,0,0">
                <Button Content="Войти как гость" Padding="10,6" Margin="0,0,8,0" Click="Guest_Click" ToolTip="Просмотр каталога без авторизации"/>
                <Button Content="Войти" Padding="16,6" Background="{StaticResource AccentBrush}" Foreground="White" FontWeight="SemiBold" Click="Login_Click" ToolTip="Войти по логину"/>
            </StackPanel>
        </StackPanel>
    </Border>
</Window>
```

### 3.2. `LoginWindow.xaml.cs`
```csharp
using System.Linq;
using System.Windows;
using System.Windows.Input;
using ChudoObuv.Models;
using Microsoft.EntityFrameworkCore;

namespace ChudoObuv;

public partial class LoginWindow : Window
{
    public User? CurrentUser { get; private set; }

    /// <summary>Инициализирует окно авторизации.</summary>
    public LoginWindow() => InitializeComponent();

    /// <summary>Выполняет вход по нажатию Enter.</summary>
    private void LoginBox_KeyDown(object sender, KeyEventArgs e)
    {
        if (e.Key == Key.Enter) Login_Click(sender, e);
    }

    /// <summary>Авторизует пользователя по логину из БД.</summary>
    private void Login_Click(object sender, RoutedEventArgs e)
    {
        string login = LoginBox.Text.Trim();
        if (string.IsNullOrEmpty(login)) { MessageBox.Show("Введите логин.", "Внимание", MessageBoxButton.OK, MessageBoxImage.Warning); return; }

        using var db = new ChudoContext();
        var user = db.Users.Include(u => u.Role).FirstOrDefault(u => u.Login == login);
        if (user == null) { MessageBox.Show("Пользователь не найден.", "Ошибка", MessageBoxButton.OK, MessageBoxImage.Error); return; }

        CurrentUser = user;
        DialogResult = true;
    }

    /// <summary>Открывает приложение в гостевом режиме.</summary>
    private void Guest_Click(object sender, RoutedEventArgs e)
    {
        CurrentUser = null;
        DialogResult = true;
    }
}
```

---

### 3.3. `MainWindow.xaml`
```xml
<Window x:Class="ChudoObuv.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Чудо Обувь — Каталог" Width="1050" Height="680" WindowStartupLocation="CenterScreen" Background="{StaticResource MintBrush}">
    <DockPanel Margin="12">
        <Border DockPanel.Dock="Top" Background="White" CornerRadius="8" Padding="12" Margin="0,0,0,10">
            <DockPanel>
                <StackPanel Orientation="Horizontal" DockPanel.Dock="Left" VerticalAlignment="Center">
                    <Image Source="/Images/logo.png" Width="36" Height="36" Margin="0,0,10,0"/>
                    <TextBlock Text="Чудо Обувь" FontSize="22" FontWeight="Bold" Foreground="{StaticResource DarkAccentBrush}" VerticalAlignment="Center"/>
                </StackPanel>
                <StackPanel Orientation="Horizontal" DockPanel.Dock="Right" VerticalAlignment="Center">
                    <TextBlock x:Name="UserInfoText" VerticalAlignment="Center" Margin="0,0,12,0" Foreground="{StaticResource MutedBrush}" FontWeight="SemiBold"/>
                    <Button x:Name="OrdersBtn" Content="Заказы" Padding="12,6" Margin="0,0,8,0" Background="{StaticResource AccentBrush}" Foreground="White" Click="Orders_Click" ToolTip="Управление заказами"/>
                    <Button Content="Сменить пользователя" Padding="10,6" Click="SwitchUser_Click" ToolTip="Открыть окно входа"/>
                </StackPanel>
            </DockPanel>
        </Border>

        <Border DockPanel.Dock="Top" Background="White" CornerRadius="8" Padding="10" Margin="0,0,0,10">
            <WrapPanel VerticalAlignment="Center">
                <TextBox x:Name="SearchBox" Width="210" Height="28" Margin="0,0,8,0" Padding="6,3" TextChanged="FilterChanged" ToolTip="Поиск по названию, описанию или составу"/>
                <ComboBox x:Name="CategoryBox" Width="150" Height="28" Margin="0,0,8,0" SelectionChanged="FilterChanged" ToolTip="Фильтр по категории"/>
                <ComboBox x:Name="SubcategoryBox" Width="140" Height="28" Margin="0,0,8,0" SelectionChanged="FilterChanged" ToolTip="Фильтр по подкатегории"/>
                <ComboBox x:Name="ManufactureBox" Width="160" Height="28" Margin="0,0,8,0" SelectionChanged="FilterChanged" ToolTip="Фильтр по производителю"/>
                <ComboBox x:Name="SortBox" Width="160" Height="28" Margin="0,0,8,0" SelectionChanged="FilterChanged" ToolTip="Сортировка по цене">
                    <ComboBoxItem Content="Без сортировки" IsSelected="True"/>
                    <ComboBoxItem Content="Цена: по возрастанию"/>
                    <ComboBoxItem Content="Цена: по убыванию"/>
                </ComboBox>
                <Button x:Name="AddProductBtn" Content="+ Товар" Padding="10,4" Background="{StaticResource DarkAccentBrush}" Foreground="White" Click="AddProduct_Click" ToolTip="Добавить новый товар"/>
            </WrapPanel>
        </Border>

        <TextBlock x:Name="StatusText" DockPanel.Dock="Bottom" Margin="4,6,0,0" Foreground="{StaticResource MutedBrush}"/>

        <ListBox x:Name="ProductsList" Background="Transparent" BorderThickness="0" ScrollViewer.HorizontalScrollBarVisibility="Disabled" MouseDoubleClick="ProductsList_DoubleClick">
            <ListBox.ItemContainerStyle>
                <Style TargetType="ListBoxItem">
                    <Setter Property="HorizontalContentAlignment" Value="Stretch"/>
                    <Setter Property="Padding" Value="0"/>
                    <Setter Property="Margin" Value="0,0,0,8"/>
                </Style>
            </ListBox.ItemContainerStyle>
            <ListBox.ItemTemplate>
                <DataTemplate>
                    <Border Background="White" CornerRadius="8" Padding="12" BorderBrush="#CFE3DC" BorderThickness="1">
                        <Grid>
                            <Grid.ColumnDefinitions>
                                <ColumnDefinition Width="110"/>
                                <ColumnDefinition Width="*"/>
                                <ColumnDefinition Width="150"/>
                            </Grid.ColumnDefinitions>
                            <Image Source="{Binding Photo}" Width="96" Height="96" Stretch="Uniform" VerticalAlignment="Center"/>
                            <StackPanel Grid.Column="1" Margin="12,0">
                                <TextBlock Text="{Binding Header}" FontSize="15" FontWeight="Bold" Foreground="{StaticResource DarkAccentBrush}" TextWrapping="Wrap"/>
                                <TextBlock Text="{Binding ManufactureName, StringFormat=Производитель: {0}}" Foreground="{StaticResource MutedBrush}" Margin="0,2,0,0"/>
                                <TextBlock Text="{Binding Description}" TextWrapping="Wrap" Margin="0,4,0,0"/>
                                <TextBlock Text="{Binding Composition, StringFormat=Состав: {0}}" FontSize="12" Foreground="{StaticResource MutedBrush}" TextWrapping="Wrap" Margin="0,2,0,0"/>
                                <TextBlock Text="{Binding StockInfo}" FontSize="12" FontWeight="SemiBold" Margin="0,4,0,0"/>
                            </StackPanel>
                            <StackPanel Grid.Column="2" VerticalAlignment="Center" HorizontalAlignment="Right">
                                <TextBlock Text="{Binding Price, StringFormat={}{0:N0} ₽}" FontSize="18" FontWeight="Bold" HorizontalAlignment="Right"/>
                                <Button Content="Редактировать" Margin="0,8,0,0" Padding="8,4" Visibility="{Binding CanEdit}" Click="EditProduct_Click" Tag="{Binding Id}" ToolTip="Изменить товар и остатки"/>
                            </StackPanel>
                        </Grid>
                    </Border>
                </DataTemplate>
            </ListBox.ItemTemplate>
        </ListBox>
    </DockPanel>
</Window>
```

### 3.4. `MainWindow.xaml.cs`
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media.Imaging;
using ChudoObuv.Models;
using Microsoft.EntityFrameworkCore;

namespace ChudoObuv;

public partial class MainWindow : Window
{
    private User? _user;
    private List<Product> _allProducts = new();

    /// <summary>Инициализирует главное окно и запускает авторизацию.</summary>
    public MainWindow()
    {
        InitializeComponent();
        Loaded += (_, _) => { if (!Authorize()) Close(); };
    }

    /// <summary>Открывает окно входа и настраивает права по роли.</summary>
    private bool Authorize()
    {
        var dlg = new LoginWindow { Owner = this };
        if (dlg.ShowDialog() != true) return false;
        _user = dlg.CurrentUser;
        bool isStaff = _user?.RoleId is 1 or 2;
        UserInfoText.Text = _user == null ? "Гость" : $"{_user.FullName} ({_user.Role.Name})";
        OrdersBtn.Visibility = isStaff ? Visibility.Visible : Visibility.Collapsed;
        AddProductBtn.Visibility = _user?.RoleId == 1 ? Visibility.Visible : Visibility.Collapsed;
        LoadData();
        return true;
    }

    /// <summary>Загружает справочники и список товаров из БД.</summary>
    private void LoadData()
    {
        using var db = new ChudoContext();
        CategoryBox.ItemsSource = new[] { "Все категории" }.Concat(db.Categories.Select(c => c.Name)).ToList();
        SubcategoryBox.ItemsSource = new[] { "Все подкатегории" }.Concat(db.Subcategories.Select(s => s.Name)).ToList();
        ManufactureBox.ItemsSource = new[] { "Все производители" }.Concat(db.Manufactures.Select(m => m.Name)).ToList();
        CategoryBox.SelectedIndex = SubcategoryBox.SelectedIndex = ManufactureBox.SelectedIndex = 0;

        _allProducts = db.Products
            .Include(p => p.Category).Include(p => p.Subcategory).Include(p => p.Manufacture)
            .Include(p => p.StockItems).ThenInclude(s => s.Size)
            .ToList();
        ApplyFilter();
    }

    /// <summary>Применяет поиск, фильтры и сортировку к каталогу.</summary>
    private void ApplyFilter()
    {
        if (_allProducts == null || CategoryBox.SelectedItem == null) return;
        string q = SearchBox.Text.Trim().ToLower();
        string cat = CategoryBox.SelectedItem.ToString()!;
        string sub = SubcategoryBox.SelectedItem?.ToString() ?? "Все подкатегории";
        string man = ManufactureBox.SelectedItem?.ToString() ?? "Все производители";

        IEnumerable<Product> list = _allProducts.Where(p =>
            (string.IsNullOrEmpty(q) || p.Name.ToLower().Contains(q) || (p.Description ?? "").ToLower().Contains(q) || (p.Composition ?? "").ToLower().Contains(q)) &&
            (cat == "Все категории" || p.Category.Name == cat) &&
            (sub == "Все подкатегории" || p.Subcategory.Name == sub) &&
            (man == "Все производители" || p.Manufacture.Name == man));

        list = SortBox.SelectedIndex switch { 1 => list.OrderBy(p => p.Price), 2 => list.OrderByDescending(p => p.Price), _ => list };

        var vis = _user?.RoleId == 1 ? Visibility.Visible : Visibility.Collapsed;
        var cards = list.Select(p => new
        {
            p.Id,
            Header = $"{p.Category.Name} | {p.Subcategory.Name} — {p.Name}",
            ManufactureName = p.Manufacture.Name,
            p.Description,
            p.Composition,
            p.Price,
            StockInfo = p.StockItems.Any() ? "Размеры: " + string.Join(", ", p.StockItems.OrderBy(s => s.Size.Value).Select(s => $"{s.Size.Value:0.#} ({s.Quantity} шт.)")) : "Нет на складе",
            Photo = LoadImage(p.Image),
            CanEdit = vis
        }).ToList();

        ProductsList.ItemsSource = cards;
        StatusText.Text = $"Показано товаров: {cards.Count} из {_allProducts.Count}";
    }

    /// <summary>Загружает изображение товара из ресурсов или заглушку.</summary>
    private static BitmapImage LoadImage(string? file)
    {
        try { return new BitmapImage(new Uri($"pack://application:,,,/Images/{(string.IsNullOrWhiteSpace(file) ? "picture.png" : file)}")); }
        catch { return new BitmapImage(new Uri("pack://application:,,,/Images/picture.png")); }
    }

    /// <summary>Обновляет список при изменении фильтров.</summary>
    private void FilterChanged(object sender, EventArgs e) => ApplyFilter();

    /// <summary>Открывает окно смены пользователя.</summary>
    private void SwitchUser_Click(object sender, RoutedEventArgs e) => Authorize();

    /// <summary>Открывает окно управления заказами.</summary>
    private void Orders_Click(object sender, RoutedEventArgs e)
    {
        new OrdersWindow(_user!) { Owner = this }.ShowDialog();
        LoadData();
    }

    /// <summary>Открывает форму добавления нового товара.</summary>
    private void AddProduct_Click(object sender, RoutedEventArgs e)
    {
        if (new ProductWindow(null) { Owner = this }.ShowDialog() == true) LoadData();
    }

    /// <summary>Открывает форму редактирования выбранного товара.</summary>
    private void EditProduct_Click(object sender, RoutedEventArgs e)
    {
        if (sender is Button { Tag: int id } && new ProductWindow(id) { Owner = this }.ShowDialog() == true) LoadData();
    }

    /// <summary>Открывает редактирование товара по двойному клику для администратора.</summary>
    private void ProductsList_DoubleClick(object sender, MouseButtonEventArgs e)
    {
        if (_user?.RoleId == 1 && ProductsList.SelectedItem is not null)
        {
            int id = (int)ProductsList.SelectedItem.GetType().GetProperty("Id")!.GetValue(ProductsList.SelectedItem)!;
            if (new ProductWindow(id) { Owner = this }.ShowDialog() == true) LoadData();
        }
    }
}
```

---

### 3.5. `ProductWindow.xaml`
```xml
<Window x:Class="ChudoObuv.ProductWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Товар" Width="520" Height="560" WindowStartupLocation="CenterOwner" Background="{StaticResource MintBrush}">
    <Border Margin="12" Padding="14" Background="White" CornerRadius="8">
        <ScrollViewer VerticalScrollBarVisibility="Auto">
            <StackPanel>
                <TextBlock Text="Наименование:"/><TextBox x:Name="NameBox" Margin="0,2,0,8" ToolTip="Название модели обуви"/>
                <Grid Margin="0,0,0,8">
                    <Grid.ColumnDefinitions><ColumnDefinition/><ColumnDefinition Width="10"/><ColumnDefinition/></Grid.ColumnDefinitions>
                    <StackPanel><TextBlock Text="Категория:"/><ComboBox x:Name="CategoryBox" DisplayMemberPath="Name" SelectedValuePath="Id"/></StackPanel>
                    <StackPanel Grid.Column="2"><TextBlock Text="Подкатегория:"/><ComboBox x:Name="SubcategoryBox" DisplayMemberPath="Name" SelectedValuePath="Id"/></StackPanel>
                </Grid>
                <Grid Margin="0,0,0,8">
                    <Grid.ColumnDefinitions><ColumnDefinition/><ColumnDefinition Width="10"/><ColumnDefinition/></Grid.ColumnDefinitions>
                    <StackPanel><TextBlock Text="Производитель:"/><ComboBox x:Name="ManufactureBox" DisplayMemberPath="Name" SelectedValuePath="Id"/></StackPanel>
                    <StackPanel Grid.Column="2"><TextBlock Text="Цена (₽):"/><TextBox x:Name="PriceBox" ToolTip="Положительное число"/></StackPanel>
                </Grid>
                <TextBlock Text="Имя файла фото (например, IMG_KS_195217.png):"/><TextBox x:Name="ImageBox" Margin="0,2,0,8"/>
                <TextBlock Text="Описание:"/><TextBox x:Name="DescBox" Height="54" TextWrapping="Wrap" AcceptsReturn="True" Margin="0,2,0,8"/>
                <TextBlock Text="Состав:"/><TextBox x:Name="CompBox" Height="48" TextWrapping="Wrap" AcceptsReturn="True" Margin="0,2,0,10"/>

                <TextBlock Text="Остатки по размерам:" FontWeight="SemiBold" Margin="0,0,0,4"/>
                <StackPanel Orientation="Horizontal" Margin="0,0,0,6">
                    <ComboBox x:Name="SizeBox" Width="90" DisplayMemberPath="Value" SelectedValuePath="Id" Margin="0,0,6,0" ToolTip="Размер"/>
                    <TextBox x:Name="QtyBox" Width="70" Text="1" Margin="0,0,6,0" ToolTip="Количество на складе"/>
                    <Button Content="+ Добавить" Padding="8,2" Click="AddStock_Click"/>
                    <Button Content="Удалить" Padding="8,2" Margin="6,0,0,0" Click="RemoveStock_Click"/>
                </StackPanel>
                <ListBox x:Name="StockList" Height="90" DisplayMemberPath="Display" Margin="0,0,0,12"/>

                <DockPanel>
                    <Button x:Name="DeleteBtn" Content="Удалить товар" Padding="10,6" Background="#C94A4A" Foreground="White" DockPanel.Dock="Left" Click="Delete_Click" ToolTip="Удалить товар из БД"/>
                    <StackPanel Orientation="Horizontal" HorizontalAlignment="Right">
                        <Button Content="Отмена" Padding="12,6" Margin="0,0,8,0" IsCancel="True"/>
                        <Button Content="Сохранить" Padding="14,6" Background="{StaticResource AccentBrush}" Foreground="White" FontWeight="SemiBold" Click="Save_Click"/>
                    </StackPanel>
                </DockPanel>
            </StackPanel>
        </ScrollViewer>
    </Border>
</Window>
```

### 3.6. `ProductWindow.xaml.cs`
```csharp
using System.Collections.ObjectModel;
using System.Linq;
using System.Windows;
using ChudoObuv.Models;
using Microsoft.EntityFrameworkCore;

namespace ChudoObuv;

public partial class ProductWindow : Window
{
    private readonly int? _productId;
    private readonly ObservableCollection<StockRow> _stocks = new();

    private sealed class StockRow
    {
        public int SizeId { get; set; }
        public decimal SizeValue { get; set; }
        public int Quantity { get; set; }
        public string Display => $"Размер {SizeValue:0.#} — {Quantity} шт.";
    }

    /// <summary>Инициализирует окно создания или редактирования товара.</summary>
    public ProductWindow(int? productId)
    {
        InitializeComponent();
        _productId = productId;
        StockList.ItemsSource = _stocks;
        LoadForm();
    }

    /// <summary>Загружает справочники и данные товара при редактировании.</summary>
    private void LoadForm()
    {
        using var db = new ChudoContext();
        CategoryBox.ItemsSource = db.Categories.ToList();
        SubcategoryBox.ItemsSource = db.Subcategories.ToList();
        ManufactureBox.ItemsSource = db.Manufactures.ToList();
        SizeBox.ItemsSource = db.Sizes.OrderBy(s => s.Value).ToList();

        if (_productId == null)
        {
            DeleteBtn.Visibility = Visibility.Collapsed;
            CategoryBox.SelectedIndex = SubcategoryBox.SelectedIndex = ManufactureBox.SelectedIndex = SizeBox.SelectedIndex = 0;
            return;
        }

        var p = db.Products.Include(x => x.StockItems).ThenInclude(s => s.Size).First(x => x.Id == _productId);
        NameBox.Text = p.Name;
        CategoryBox.SelectedValue = p.CategoryId;
        SubcategoryBox.SelectedValue = p.SubcategoryId;
        ManufactureBox.SelectedValue = p.ManufactureId;
        PriceBox.Text = p.Price.ToString("0.##");
        ImageBox.Text = p.Image;
        DescBox.Text = p.Description;
        CompBox.Text = p.Composition;
        SizeBox.SelectedIndex = 0;
        foreach (var s in p.StockItems.OrderBy(x => x.Size.Value))
            _stocks.Add(new StockRow { SizeId = s.SizeId, SizeValue = s.Size.Value, Quantity = s.Quantity });
    }

    /// <summary>Добавляет или обновляет остаток по выбранному размеру.</summary>
    private void AddStock_Click(object sender, RoutedEventArgs e)
    {
        if (SizeBox.SelectedItem is not Size size || !int.TryParse(QtyBox.Text, out int qty) || qty < 0)
        {
            MessageBox.Show("Укажите корректный размер и количество.", "Внимание", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
        var existing = _stocks.FirstOrDefault(x => x.SizeId == size.Id);
        if (existing != null) _stocks.Remove(existing);
        _stocks.Add(new StockRow { SizeId = size.Id, SizeValue = size.Value, Quantity = qty });
    }

    /// <summary>Удаляет выбранный размер из списка остатков.</summary>
    private void RemoveStock_Click(object sender, RoutedEventArgs e)
    {
        if (StockList.SelectedItem is StockRow row) _stocks.Remove(row);
    }

    /// <summary>Сохраняет товар и его остатки в БД.</summary>
    private void Save_Click(object sender, RoutedEventArgs e)
    {
        if (string.IsNullOrWhiteSpace(NameBox.Text) || !decimal.TryParse(PriceBox.Text, out decimal price) || price <= 0)
        {
            MessageBox.Show("Заполните название и корректную цену.", "Ошибка", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }

        using var db = new ChudoContext();
        Product p = _productId == null ? new Product() : db.Products.Include(x => x.StockItems).First(x => x.Id == _productId);
        p.Name = NameBox.Text.Trim();
        p.CategoryId = (int)CategoryBox.SelectedValue;
        p.SubcategoryId = (int)SubcategoryBox.SelectedValue;
        p.ManufactureId = (int)ManufactureBox.SelectedValue;
        p.Price = price;
        p.Image = string.IsNullOrWhiteSpace(ImageBox.Text) ? null : ImageBox.Text.Trim();
        p.Description = DescBox.Text.Trim();
        p.Composition = CompBox.Text.Trim();

        if (_productId == null) db.Products.Add(p);
        db.SaveChanges();

        var keepIds = _stocks.Select(s => s.SizeId).ToHashSet();
        foreach (var old in p.StockItems.Where(x => !keepIds.Contains(x.SizeId)).ToList())
            db.StockItems.Remove(old);

        foreach (var s in _stocks)
        {
            var cur = p.StockItems.FirstOrDefault(x => x.SizeId == s.SizeId);
            if (cur != null) cur.Quantity = s.Quantity;
            else db.StockItems.Add(new StockItem { ProductId = p.Id, SizeId = s.SizeId, Quantity = s.Quantity });
        }

        db.SaveChanges();
        DialogResult = true;
    }

    /// <summary>Удаляет товар, если он не участвует в заказах.</summary>
    private void Delete_Click(object sender, RoutedEventArgs e)
    {
        if (_productId == null) return;
        using var db = new ChudoContext();
        if (db.OrderItems.Any(oi => oi.StockItem.ProductId == _productId))
        {
            MessageBox.Show("Нельзя удалить товар, который есть в заказах.", "Запрещено", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
        if (MessageBox.Show("Удалить товар?", "Подтверждение", MessageBoxButton.YesNo, MessageBoxImage.Question) != MessageBoxResult.Yes) return;
        db.Products.Remove(db.Products.First(p => p.Id == _productId));
        db.SaveChanges();
        DialogResult = true;
    }
}
```

---

### 3.7. `OrdersWindow.xaml`
```xml
<Window x:Class="ChudoObuv.OrdersWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Чудо Обувь — Заказы" Width="960" Height="600" WindowStartupLocation="CenterOwner" Background="{StaticResource MintBrush}">
    <Grid Margin="12">
        <Grid.ColumnDefinitions><ColumnDefinition Width="1.2*"/><ColumnDefinition Width="12"/><ColumnDefinition Width="*"/></Grid.ColumnDefinitions>

        <Border Background="White" CornerRadius="8" Padding="10">
            <DockPanel>
                <DockPanel DockPanel.Dock="Top" Margin="0,0,0,8">
                    <TextBlock Text="Список заказов" FontSize="16" FontWeight="Bold" Foreground="{StaticResource DarkAccentBrush}" VerticalAlignment="Center"/>
                    <Button Content="Удалить заказ" DockPanel.Dock="Right" Padding="10,4" Background="#C94A4A" Foreground="White" Click="DeleteOrder_Click" ToolTip="Удалить выбранный заказ"/>
                </DockPanel>
                <DataGrid x:Name="OrdersGrid" AutoGenerateColumns="False" IsReadOnly="True" SelectionMode="Single">
                    <DataGrid.Columns>
                        <DataGridTextColumn Header="№" Binding="{Binding Id}" Width="45"/>
                        <DataGridTextColumn Header="Дата" Binding="{Binding OrderDate, StringFormat=dd.MM.yyyy}" Width="85"/>
                        <DataGridTextColumn Header="Клиент" Binding="{Binding ClientName}" Width="*"/>
                        <DataGridTextColumn Header="Состав" Binding="{Binding Summary}" Width="1.3*"/>
                        <DataGridTextColumn Header="Сумма" Binding="{Binding Total, StringFormat={}{0:N0} ₽}" Width="85"/>
                    </DataGrid.Columns>
                </DataGrid>
            </DockPanel>
        </Border>

        <Border Grid.Column="2" Background="White" CornerRadius="8" Padding="12">
            <DockPanel>
                <TextBlock DockPanel.Dock="Top" Text="Новый заказ" FontSize="16" FontWeight="Bold" Foreground="{StaticResource DarkAccentBrush}" Margin="0,0,0,10"/>
                <StackPanel DockPanel.Dock="Top">
                    <TextBlock Text="Клиент:"/><ComboBox x:Name="ClientBox" DisplayMemberPath="FullName" SelectedValuePath="Id" Margin="0,2,0,8" ToolTip="Выберите покупателя"/>
                    <TextBlock Text="Дата заказа:"/><DatePicker x:Name="DateBox" Margin="0,2,0,8"/>
                    <TextBlock Text="Позиция на складе:"/>
                    <ComboBox x:Name="StockBox" DisplayMemberPath="Display" Margin="0,2,0,6" ToolTip="Товар, размер и остаток"/>
                    <StackPanel Orientation="Horizontal" Margin="0,0,0,8">
                        <TextBox x:Name="QtyBox" Width="60" Text="1" Margin="0,0,8,0" ToolTip="Количество"/>
                        <Button Content="+ В корзину" Padding="10,4" Background="{StaticResource AccentBrush}" Foreground="White" Click="AddItem_Click"/>
                        <Button Content="Убрать" Padding="10,4" Margin="6,0,0,0" Click="RemoveItem_Click"/>
                    </StackPanel>
                </StackPanel>
                <Button DockPanel.Dock="Bottom" Content="Оформить заказ" Padding="12,8" Background="{StaticResource DarkAccentBrush}" Foreground="White" FontWeight="SemiBold" Click="CreateOrder_Click" ToolTip="Сохранить заказ и списать остатки"/>
                <ListBox x:Name="CartList" DisplayMemberPath="Display" Margin="0,0,0,10"/>
            </DockPanel>
        </Border>
    </Grid>
</Window>
```

### 3.8. `OrdersWindow.xaml.cs`
```csharp
using System;
using System.Collections.ObjectModel;
using System.Linq;
using System.Windows;
using ChudoObuv.Models;
using Microsoft.EntityFrameworkCore;

namespace ChudoObuv;

public partial class OrdersWindow : Window
{
    private readonly User _currentUser;
    private readonly ObservableCollection<CartRow> _cart = new();

    private sealed class OrderRow
    {
        public int Id { get; set; }
        public DateTime OrderDate { get; set; }
        public string ClientName { get; set; } = "";
        public string Summary { get; set; } = "";
        public decimal Total { get; set; }
    }

    private sealed class StockItemChoice
    {
        public int Id { get; set; }
        public string Label { get; set; } = "";
        public int Available { get; set; }
        public decimal Price { get; set; }
        public string Display => $"{Label} (остаток: {Available}, {Price:N0} ₽)";
    }

    private sealed class CartRow
    {
        public int StockItemId { get; set; }
        public string Label { get; set; } = "";
        public int Quantity { get; set; }
        public decimal Price { get; set; }
        public string Display => $"{Label} × {Quantity} = {Price * Quantity:N0} ₽";
    }

    /// <summary>Инициализирует окно управления заказами.</summary>
    public OrdersWindow(User currentUser)
    {
        InitializeComponent();
        _currentUser = currentUser;
        CartList.ItemsSource = _cart;
        DateBox.SelectedDate = DateTime.Today;
        LoadData();
    }

    /// <summary>Загружает список заказов, клиентов и доступные остатки.</summary>
    private void LoadData()
    {
        using var db = new ChudoContext();
        OrdersGrid.ItemsSource = db.Orders
            .Include(o => o.User).Include(o => o.OrderItems).ThenInclude(i => i.StockItem).ThenInclude(s => s.Product)
            .Include(o => o.OrderItems).ThenInclude(i => i.StockItem).ThenInclude(s => s.Size)
            .OrderByDescending(o => o.Id).ToList()
            .Select(o => new OrderRow
            {
                Id = o.Id,
                OrderDate = o.OrderDate,
                ClientName = o.User.FullName,
                Summary = string.Join("; ", o.OrderItems.Select(i => $"{i.StockItem.Product.Name} ({i.StockItem.Size.Value:0.#}) ×{i.Quantity}")),
                Total = o.OrderItems.Sum(i => i.Quantity * i.StockItem.Product.Price)
            }).ToList();

        ClientBox.ItemsSource = db.Users.OrderBy(u => u.LastName).ToList();
        if (ClientBox.SelectedValue == null) ClientBox.SelectedValue = _currentUser.Id;

        StockBox.ItemsSource = db.StockItems.Include(s => s.Product).Include(s => s.Size)
            .Where(s => s.Quantity > 0).OrderBy(s => s.Product.Name).ThenBy(s => s.Size.Value).ToList()
            .Select(s => new StockItemChoice { Id = s.Id, Label = $"{s.Product.Name} — р.{s.Size.Value:0.#}", Available = s.Quantity, Price = s.Product.Price })
            .ToList();
        if (StockBox.Items.Count > 0) StockBox.SelectedIndex = 0;
    }

    /// <summary>Добавляет выбранную позицию в корзину нового заказа.</summary>
    private void AddItem_Click(object sender, RoutedEventArgs e)
    {
        if (StockBox.SelectedItem is not StockItemChoice ch || !int.TryParse(QtyBox.Text, out int qty) || qty <= 0 || qty > ch.Available)
        {
            MessageBox.Show("Проверьте позицию и количество (не больше остатка).", "Внимание", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
        var ex = _cart.FirstOrDefault(c => c.StockItemId == ch.Id);
        if (ex != null) _cart.Remove(ex);
        _cart.Add(new CartRow { StockItemId = ch.Id, Label = ch.Label, Quantity = qty, Price = ch.Price });
    }

    /// <summary>Убирает выбранную позицию из корзины.</summary>
    private void RemoveItem_Click(object sender, RoutedEventArgs e)
    {
        if (CartList.SelectedItem is CartRow row) _cart.Remove(row);
    }

    /// <summary>Сохраняет новый заказ в БД и списывает остатки со склада.</summary>
    private void CreateOrder_Click(object sender, RoutedEventArgs e)
    {
        if (ClientBox.SelectedValue is not int userId || _cart.Count == 0)
        {
            MessageBox.Show("Выберите клиента и добавьте хотя бы одну позицию.", "Внимание", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }

        using var db = new ChudoContext();
        var order = new Order { UserId = userId, OrderDate = DateBox.SelectedDate ?? DateTime.Today };
        foreach (var item in _cart)
        {
            var stock = db.StockItems.First(s => s.Id == item.StockItemId);
            if (stock.Quantity < item.Quantity) { MessageBox.Show($"Недостаточно остатка: {item.Label}"); return; }
            stock.Quantity -= item.Quantity;
            order.OrderItems.Add(new OrderItem { StockItemId = item.StockItemId, Quantity = item.Quantity });
        }
        db.Orders.Add(order);
        db.SaveChanges();
        _cart.Clear();
        LoadData();
    }

    /// <summary>Удаляет выбранный заказ и возвращает остатки на склад.</summary>
    private void DeleteOrder_Click(object sender, RoutedEventArgs e)
    {
        if (OrdersGrid.SelectedItem is not OrderRow row) return;
        if (MessageBox.Show($"Удалить заказ №{row.Id}?", "Подтверждение", MessageBoxButton.YesNo, MessageBoxImage.Question) != MessageBoxResult.Yes) return;

        using var db = new ChudoContext();
        var order = db.Orders.Include(o => o.OrderItems).First(o => o.Id == row.Id);
        foreach (var item in order.OrderItems)
            db.StockItems.First(s => s.Id == item.StockItemId).Quantity += item.Quantity;
        db.Orders.Remove(order);
        db.SaveChanges();
        LoadData();
    }
}
```

---

## 4. Тестовые логины для проверки
* `isivanov` — **Администратор** (доступны заказы, добавление/редактирование/удаление товаров).
* `papetrov` — **Менеджер** (доступны заказы, каталог только просмотр).
* `asidorova` — **Авторизованный пользователь** (только каталог).