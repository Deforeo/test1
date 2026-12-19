# Project Source Codebook — Chudo Obuv (Максимально компактная версия)

Ультракороткая версия проекта под критерии демо-экзамена (~48 из 60 баллов без учёта БД):
* все модели объединены в один файл `Models\Models.cs`;
* XAML-окна переведены с `Grid` на `DockPanel` + `StackPanel`;
* убраны лишние обёртки (`OrderRow`, `StockItemChoice`, `CategoryOption`, `LowStockBrush`);
* `Alert` и `Confirm` вынесены в `App.xaml.cs`;
* добавлены `ToolTip` и однострочные `/// <summary>` над каждым конструктором и методом.

> **Важно:** Оформление заказов изменяет остатки на складе, поэтому тестируйте сохранение заказов только на копии базы данных.

## Оглавление

* [Настройки проекта и точка входа](#настройки-проекта-и-точка-входа)
  * [ChudoОбувь.УчебныйПрототип.csproj](#chudoобувьучебныйпрототипcsproj)
  * [App.xaml](#appxaml)
  * [App.xaml.cs](#appxamlcs)
* [Модели и контекст БД (Models)](#модели-и-контекст-бд-models)
  * [Models\ChudoContext.cs](#modelschudocontextcs)
  * [Models\Models.cs](#modelsmodelscs)
* [Окна приложения](#окна-приложения)
  * [LoginWindow.xaml](#loginwindowxaml)
  * [LoginWindow.xaml.cs](#loginwindowxamlcs)
  * [MainWindow.xaml](#mainwindowxaml)
  * [MainWindow.xaml.cs](#mainwindowxamlcs)
  * [ProductWindow.xaml](#productwindowxaml)
  * [ProductWindow.xaml.cs](#productwindowxamlcs)
  * [OrdersWindow.xaml](#orderswindowxaml)
  * [OrdersWindow.xaml.cs](#orderswindowxamlcs)

---

## Настройки проекта и точка входа

### `ChudoОбувь.УчебныйПрототип.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <RootNamespace>ChudoObuv</RootNamespace>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <UseWPF>true</UseWPF>
    <ApplicationIcon>Images\app.ico</ApplicationIcon>
    <AssemblyTitle>Чудо Обувь</AssemblyTitle>
    <Product>Чудо Обувь</Product>
    <Company>Чудо Обувь</Company>
    <Version>1.0.0</Version>
  </PropertyGroup>

  <ItemGroup>
    <Resource Include="Images\*.png" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.1" />
  </ItemGroup>

</Project>
```

### `App.xaml`

```xml
<Application x:Class="ChudoObuv.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             StartupUri="MainWindow.xaml">
    <Application.Resources>
        <SolidColorBrush x:Key="MintBrush" Color="#D2F6E7"/>
        <SolidColorBrush x:Key="AccentBrush" Color="#70B2AF"/>
        <SolidColorBrush x:Key="DarkAccentBrush" Color="#397E7C"/>
        <SolidColorBrush x:Key="MutedBrush" Color="#52635F"/>
    </Application.Resources>
</Application>
```

### `App.xaml.cs`

```csharp
using System.Windows;

namespace ChudoObuv;

/// <summary>Точка входа приложения и общие диалоговые уведомления.</summary>
public partial class App : Application
{
    /// <summary>Показывает информационное или предупреждающее сообщение.</summary>
    public static void Alert(string text, string title, MessageBoxImage icon = MessageBoxImage.Warning) =>
        MessageBox.Show(text, title, MessageBoxButton.OK, icon);

    /// <summary>Запрашивает подтверждение необратимого действия у пользователя.</summary>
    public static bool Confirm(string text, string title, MessageBoxImage icon = MessageBoxImage.Warning) =>
        MessageBox.Show(text, title, MessageBoxButton.YesNo, icon) == MessageBoxResult.Yes;
}
```

---

## Модели и контекст БД (Models)

### `Models\ChudoContext.cs`

```csharp
using System.Text.RegularExpressions;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata;

namespace ChudoObuv.Models;

/// <summary>Контекст EF Core для базы данных «Чудо Обувь».</summary>
public partial class ChudoContext : DbContext
{
    public DbSet<Category> Categories => Set<Category>();
    public DbSet<Manufacture> Manufactures => Set<Manufacture>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Role> Roles => Set<Role>();
    public DbSet<Size> Sizes => Set<Size>();
    public DbSet<StockItem> StockItems => Set<StockItem>();
    public DbSet<User> Users => Set<User>();

    /// <summary>Настраивает подключение к локальному SQL Server.</summary>
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder) =>
        optionsBuilder.UseSqlServer("Server=(local);Database=ChudoObuv;Trusted_Connection=True;TrustServerCertificate=True;");

    /// <summary>Сопоставляет имена таблиц и столбцов модели со схемой snake_case в БД.</summary>
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        foreach (IMutableEntityType entity in modelBuilder.Model.GetEntityTypes())
        {
            if (entity.GetTableName() is not string table) continue;
            entity.SetTableName(ToSnakeCase(table));
            StoreObjectIdentifier store = StoreObjectIdentifier.Table(table, entity.GetSchema());
            foreach (IMutableProperty prop in entity.GetProperties())
                prop.SetColumnName(ToSnakeCase(prop.GetColumnName(store) ?? prop.Name));
        }
    }

    /// <summary>Преобразует имя из PascalCase в snake_case.</summary>
    private static string ToSnakeCase(string name) =>
        Regex.Replace(name, "(?<!^)[A-Z]", "_$0").ToLowerInvariant();
}
```

### `Models\Models.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Категория обуви.</summary>
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = null!;
}

/// <summary>Производитель обуви.</summary>
public class Manufacture
{
    public int Id { get; set; }
    public string Name { get; set; } = null!;
}

/// <summary>Роль пользователя системы.</summary>
public class Role
{
    public int Id { get; set; }
    public string Name { get; set; } = null!;
}

/// <summary>Размер обуви.</summary>
public class Size
{
    public int Id { get; set; }
    public decimal Value { get; set; }
}

/// <summary>Пользователь системы.</summary>
public class User
{
    public int Id { get; set; }
    public string LastName { get; set; } = null!;
    public string FirstName { get; set; } = null!;
    public string? MiddleName { get; set; }
    public string Login { get; set; } = null!;
    public int RoleId { get; set; }
    public Role Role { get; set; } = null!;

    public string FullName => $"{LastName} {FirstName} {MiddleName}".Trim();
}

/// <summary>Модель обуви из каталога.</summary>
public class Product
{
    public int Id { get; set; }
    public int CategoryId { get; set; }
    public int ManufactureId { get; set; }
    public string Name { get; set; } = null!;
    public string? Description { get; set; }
    public string? Composition { get; set; }
    public decimal Price { get; set; }
    public string? Image { get; set; }

    public Category Category { get; set; } = null!;
    public Manufacture Manufacture { get; set; } = null!;
    public ICollection<StockItem> StockItems { get; set; } = [];
}

/// <summary>Складская позиция: модель, размер и остаток.</summary>
public class StockItem
{
    public int Id { get; set; }
    public int ProductId { get; set; }
    public int SizeId { get; set; }
    public int Quantity { get; set; }

    public Product Product { get; set; } = null!;
    public Size Size { get; set; } = null!;

    /// <summary>Форматирует размер и доступный остаток для выпадающего списка.</summary>
    public override string ToString() => $"{Size.Value} · доступно {Quantity}";
}

/// <summary>Заказ обуви.</summary>
public class Order
{
    public int Id { get; set; }
    public DateTime OrderDate { get; set; }
    public int UserId { get; set; }

    public User User { get; set; } = null!;
    public ICollection<OrderItem> OrderItems { get; set; } = [];

    public decimal Total => OrderItems.Sum(i => i.Quantity * i.StockItem.Product.Price);
}

/// <summary>Позиция заказа.</summary>
public class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int StockItemId { get; set; }
    public int Quantity { get; set; }

    public Order Order { get; set; } = null!;
    public StockItem StockItem { get; set; } = null!;
}
```

---

## Окна приложения

### `LoginWindow.xaml`

```xml
<Window x:Class="ChudoObuv.LoginWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Чудо Обувь — вход" Width="430" Height="230"
        WindowStartupLocation="CenterOwner" ResizeMode="NoResize" Background="White" FontFamily="Calibri">
    <StackPanel Margin="25">
        <TextBlock Text="Вход в систему" FontSize="24" FontWeight="Bold" Margin="0,0,0,15"/>
        <TextBlock Text="Логин из списка пользователей"/>
        <TextBox x:Name="LoginInput" Margin="0,5,0,10" Padding="8" ToolTip="Введите логин пользователя из БД"/>
        <TextBlock Text="Введите логин из таблицы пользователей. Пароль по требованиям не нужен."
                   Foreground="{StaticResource MutedBrush}" TextWrapping="Wrap" Margin="0,0,0,10"/>
        <StackPanel Orientation="Horizontal" HorizontalAlignment="Right">
            <Button Content="Отмена" IsCancel="True" Padding="12,7" Margin="0,0,8,0"/>
            <Button Content="Войти" IsDefault="True" Click="Login_Click" Padding="16,7"
                    Background="{StaticResource DarkAccentBrush}" Foreground="White"/>
        </StackPanel>
    </StackPanel>
</Window>
```

### `LoginWindow.xaml.cs`

```csharp
using System.Windows;
using Microsoft.EntityFrameworkCore;
using ChudoObuv.Models;

namespace ChudoObuv;

/// <summary>Окно авторизации по логину без пароля.</summary>
public partial class LoginWindow : Window
{
    public User? AuthenticatedUser { get; private set; }

    /// <summary>Инициализирует окно входа и устанавливает фокус на поле логина.</summary>
    public LoginWindow()
    {
        InitializeComponent();
        LoginInput.Focus();
    }

    /// <summary>Проверяет логин пользователя в базе данных и завершает авторизацию.</summary>
    private void Login_Click(object sender, RoutedEventArgs e)
    {
        string login = LoginInput.Text.Trim();
        if (login.Length == 0)
        {
            App.Alert("Введите логин пользователя.", "Проверка ввода");
            return;
        }
        try
        {
            using ChudoContext db = new();
            AuthenticatedUser = db.Users.Include(u => u.Role).FirstOrDefault(u => u.Login == login);
            if (AuthenticatedUser is null)
            {
                App.Alert("Пользователь с таким логином не найден. Проверьте логин и попробуйте ещё раз.", "Вход не выполнен");
                return;
            }
            DialogResult = true;
        }
        catch (Exception ex)
        {
            App.Alert($"Не удалось выполнить вход. Проверьте подключение к БД.\n\n{ex.Message}", "Ошибка входа", MessageBoxImage.Error);
        }
    }
}
```

### `MainWindow.xaml`

```xml
<Window x:Class="ChudoObuv.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xml:lang="ru-RU"
        Title="Чудо Обувь — каталог" Height="800" Width="1200"
        WindowStartupLocation="CenterScreen" Background="White" FontFamily="Calibri"
        Loaded="Window_Loaded">
    <DockPanel Margin="15">
        <DockPanel DockPanel.Dock="Top">
            <StackPanel DockPanel.Dock="Right" HorizontalAlignment="Right">
                <TextBlock x:Name="UserNameText" Text="Не авторизован" FontWeight="Bold" HorizontalAlignment="Right"/>
                <TextBlock x:Name="RoleText" Foreground="{StaticResource MutedBrush}" HorizontalAlignment="Right"/>
                <StackPanel Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,4,0,0">
                    <Button x:Name="OrdersButton" Content="Заказы" Click="OrdersButton_Click" Visibility="Collapsed" Margin="0,0,8,0" ToolTip="Открыть список заказов"/>
                    <Button Content="Сменить пользователя" Click="SwitchUserButton_Click" ToolTip="Войти под другим логином"/>
                </StackPanel>
            </StackPanel>
            <StackPanel Orientation="Horizontal">
                <Image Source="/Images/logo.png" Width="120" Height="45" Margin="0,0,10,0"/>
                <StackPanel VerticalAlignment="Center">
                    <TextBlock Text="Чудо Обувь" FontSize="20" FontWeight="Bold"/>
                    <TextBlock Text="Магазин обуви" Foreground="{StaticResource MutedBrush}"/>
                </StackPanel>
            </StackPanel>
        </DockPanel>

        <StackPanel DockPanel.Dock="Top" Orientation="Horizontal" Margin="0,10" Background="{StaticResource MintBrush}">
            <TextBlock Text="Поиск" VerticalAlignment="Center" Margin="10,0,5,0"/>
            <TextBox x:Name="SearchBox" Width="200" Margin="0,8" ToolTip="Поиск по названию и описанию" TextChanged="Filters_Changed"/>
            <TextBlock Text="Категория" VerticalAlignment="Center" Margin="10,0,5,0"/>
            <ComboBox x:Name="CategoryBox" Width="160" Margin="0,8" DisplayMemberPath="Name" SelectedValuePath="Id" ToolTip="Фильтр по категории" SelectionChanged="Filters_Changed"/>
            <TextBlock Text="Сортировка" VerticalAlignment="Center" Margin="10,0,5,0"/>
            <ComboBox x:Name="SortBox" Width="180" Margin="0,8" SelectedIndex="0" ToolTip="Сортировка по цене" SelectionChanged="Filters_Changed">
                <ComboBoxItem Content="Без сортировки"/>
                <ComboBoxItem Content="Цена: по возрастанию"/>
                <ComboBoxItem Content="Цена: по убыванию"/>
            </ComboBox>
        </StackPanel>

        <TextBlock DockPanel.Dock="Bottom" Text="Каталог обновляется автоматически после каждой операции с базой данных." Foreground="{StaticResource MutedBrush}" Margin="0,8,0,0"/>

        <DockPanel DockPanel.Dock="Right" Width="320" Background="{StaticResource MintBrush}" Margin="12,0,0,0">
            <StackPanel DockPanel.Dock="Top" Margin="10,10,10,8">
                <TextBlock Text="Текущий заказ" FontSize="18" FontWeight="Bold"/>
                <TextBlock x:Name="CartCountText" Text="Корзина пуста" Foreground="{StaticResource MutedBrush}"/>
            </StackPanel>
            <StackPanel DockPanel.Dock="Bottom" Margin="10">
                <DockPanel Margin="0,0,0,8">
                    <TextBlock Text="Итого" FontWeight="Bold"/>
                    <TextBlock x:Name="CartTotalText" Text="0,00 ₽" FontWeight="Bold" HorizontalAlignment="Right"/>
                </DockPanel>
                <Button Content="Подтвердить заказ" Click="CheckoutButton_Click" Background="{StaticResource AccentBrush}" Foreground="White" FontWeight="Bold" ToolTip="Сохранить заказ и списать остатки"/>
                <Button Content="Очистить заказ" Click="ClearCartButton_Click" Margin="0,5,0,0" ToolTip="Удалить все позиции из корзины"/>
            </StackPanel>
            <ListBox x:Name="CartList" Margin="10,0"/>
        </DockPanel>

        <DockPanel>
            <TextBlock x:Name="CatalogStatusText" DockPanel.Dock="Bottom" Foreground="{StaticResource MutedBrush}" TextWrapping="Wrap"/>
            <ScrollViewer VerticalScrollBarVisibility="Auto">
                <ItemsControl x:Name="ProductsList">
                    <ItemsControl.ItemsPanel>
                        <ItemsPanelTemplate><WrapPanel/></ItemsPanelTemplate>
                    </ItemsControl.ItemsPanel>
                    <ItemsControl.ItemTemplate>
                        <DataTemplate>
                            <Button Tag="{Binding}" Click="ProductCard_Click" Padding="0" Margin="0,0,10,10" BorderThickness="0" Background="Transparent" ToolTip="Открыть карточку товара">
                                <StackPanel Width="240">
                                    <Image Source="{Binding ImagePath}" Height="120"/>
                                    <TextBlock Text="{Binding Product.Category.Name}" Foreground="{StaticResource MutedBrush}"/>
                                    <TextBlock Text="{Binding Product.Name}" FontWeight="Bold" TextWrapping="Wrap"/>
                                    <TextBlock Text="{Binding Product.Manufacture.Name, StringFormat='Производитель: {0}'}" TextWrapping="Wrap"/>
                                    <TextBlock Text="{Binding Product.Composition, StringFormat='Состав: {0}', TargetNullValue='Состав: не указан'}" TextWrapping="Wrap" Foreground="{StaticResource MutedBrush}"/>
                                    <TextBlock Text="{Binding PriceWithDiscount, StringFormat='{}{0:N2} ₽'}" FontWeight="Bold" Foreground="{StaticResource DarkAccentBrush}"/>
                                    <TextBlock Text="25% скидка" Visibility="{Binding DiscountVisibility}" Foreground="{StaticResource DarkAccentBrush}"/>
                                    <TextBlock Text="{Binding StockText}" FontWeight="Bold" Background="{Binding StockBackground}"/>
                                </StackPanel>
                            </Button>
                        </DataTemplate>
                    </ItemsControl.ItemTemplate>
                </ItemsControl>
            </ScrollViewer>
        </DockPanel>
    </DockPanel>
</Window>
```

### `MainWindow.xaml.cs`

```csharp
using System.Windows;
using System.Windows.Controls;
using Microsoft.EntityFrameworkCore;
using ChudoObuv.Models;

namespace ChudoObuv;

/// <summary>Главное окно каталога, поисковых фильтров и текущего заказа.</summary>
public partial class MainWindow : Window
{
    private List<ProductCard> _allProducts = [];
    private readonly List<CartLine> _cart = [];
    private User? _currentUser;

    /// <summary>Инициализирует главное окно и привязывает список корзины.</summary>
    public MainWindow()
    {
        InitializeComponent();
        CartList.ItemsSource = _cart;
    }

    /// <summary>Выполняет вход при запуске и загружает каталог.</summary>
    private void Window_Loaded(object sender, RoutedEventArgs e)
    {
        if (Login()) ReloadCatalog();
        else Close();
    }

    /// <summary>Открывает окно входа и обновляет отображение текущего пользователя и роли.</summary>
    private bool Login()
    {
        LoginWindow dialog = new() { Owner = this };
        if (dialog.ShowDialog() != true || dialog.AuthenticatedUser is null)
            return false;

        _currentUser = dialog.AuthenticatedUser;
        UserNameText.Text = _currentUser.FullName;
        RoleText.Text = _currentUser.Role.Name;
        OrdersButton.Visibility = IsManagerOrAdmin(_currentUser.Role.Name)
            ? Visibility.Visible
            : Visibility.Collapsed;
        return true;
    }

    /// <summary>Проверяет, имеет ли роль доступ к управлению заказами.</summary>
    private static bool IsManagerOrAdmin(string roleName) =>
        roleName.Contains("менедж", StringComparison.OrdinalIgnoreCase) ||
        roleName.Contains("админист", StringComparison.OrdinalIgnoreCase);

    /// <summary>Запускает повторную авторизацию пользователя.</summary>
    private void SwitchUserButton_Click(object sender, RoutedEventArgs e) => Login();

    /// <summary>Загружает товары, категории и вычисляет скидки по продажам прошлого месяца.</summary>
    private void ReloadCatalog()
    {
        try
        {
            using ChudoContext db = new();
            DateTime monthStart = new(DateTime.Today.Year, DateTime.Today.Month, 1);
            HashSet<int> soldLastMonth = db.OrderItems.AsNoTracking()
                .Where(i => i.Order.OrderDate >= monthStart.AddMonths(-1) && i.Order.OrderDate < monthStart)
                .Select(i => i.StockItem.ProductId)
                .Distinct()
                .ToHashSet();

            _allProducts = db.Products.AsNoTracking()
                .Include(p => p.Category)
                .Include(p => p.Manufacture)
                .Include(p => p.StockItems).ThenInclude(s => s.Size)
                .OrderBy(p => p.Name)
                .AsEnumerable()
                .Select(p => new ProductCard(p, !soldLastMonth.Contains(p.Id)))
                .ToList();

            CategoryBox.ItemsSource = db.Categories.AsNoTracking()
                .OrderBy(c => c.Name)
                .ToList()
                .Prepend(new Category { Id = 0, Name = "Все категории" })
                .ToList();
            CategoryBox.SelectedValue = 0;
        }
        catch (Exception ex)
        {
            App.Alert($"Не удалось загрузить каталог. Проверьте SQL Server.\n\nПодробности: {ex.Message}", "Ошибка", MessageBoxImage.Error);
        }
        ApplyFilters();
    }

    /// <summary>Применяет поиск, фильтр по категории и сортировку по цене в реальном времени.</summary>
    private void ApplyFilters()
    {
        if (!IsLoaded) return;

        IEnumerable<ProductCard> result = _allProducts;
        string query = SearchBox.Text.Trim();
        if (query.Length > 0)
            result = result.Where(c =>
                c.Product.Name.Contains(query, StringComparison.CurrentCultureIgnoreCase) ||
                (c.Product.Description ?? "").Contains(query, StringComparison.CurrentCultureIgnoreCase));

        if (CategoryBox.SelectedValue is int categoryId && categoryId != 0)
            result = result.Where(c => c.Product.CategoryId == categoryId);

        result = SortBox.SelectedIndex switch
        {
            1 => result.OrderBy(c => c.PriceWithDiscount),
            2 => result.OrderByDescending(c => c.PriceWithDiscount),
            _ => result
        };

        List<ProductCard> filtered = result.ToList();
        ProductsList.ItemsSource = filtered;
        CatalogStatusText.Text = $"Найдено товаров: {filtered.Count}. «Много» — больше 5 пар; «мало» — 5 или меньше. Красным отмечен остаток до 3 пар.";
    }

    /// <summary>Обрабатывает изменение текста поиска, категории или сортировки.</summary>
    private void Filters_Changed(object sender, RoutedEventArgs e) => ApplyFilters();

    /// <summary>Открывает карточку товара и добавляет выбранную позицию в корзину.</summary>
    private void ProductCard_Click(object sender, RoutedEventArgs e)
    {
        if (sender is not Button { Tag: ProductCard card }) return;
        ProductWindow dialog = new(card.Product, card.PriceWithDiscount) { Owner = this };
        if (dialog.ShowDialog() == true && dialog.SelectedStock is StockItem stock)
            AddToCart(stock, dialog.SelectedQuantity, card.PriceWithDiscount);
    }

    /// <summary>Добавляет позицию в корзину с проверкой доступного остатка.</summary>
    private void AddToCart(StockItem stock, int quantity, decimal unitPrice)
    {
        CartLine? existing = _cart.FirstOrDefault(l => l.Stock.Id == stock.Id);
        int totalQuantity = quantity + (existing?.Quantity ?? 0);
        if (totalQuantity > stock.Quantity)
        {
            App.Alert($"Доступно только {stock.Quantity} пар выбранного размера. В корзине уже {existing?.Quantity ?? 0}.", "Недостаточный остаток");
            return;
        }

        if (existing is null) _cart.Add(new CartLine(stock, quantity, unitPrice));
        else existing.Quantity = totalQuantity;
        RefreshCart();
    }

    /// <summary>Обновляет список, счётчик позиций и итоговую сумму корзины.</summary>
    private void RefreshCart()
    {
        CartList.Items.Refresh();
        CartCountText.Text = _cart.Count == 0
            ? "Корзина пуста"
            : $"{_cart.Count} позиций · {_cart.Sum(l => l.Quantity)} пар";
        CartTotalText.Text = $"{_cart.Sum(l => l.Quantity * l.UnitPrice):N2} ₽";
    }

    /// <summary>Очищает текущую корзину после подтверждения пользователя.</summary>
    private void ClearCartButton_Click(object sender, RoutedEventArgs e)
    {
        if (_cart.Count == 0 || !App.Confirm("Удалить все товары из текущего заказа?", "Очистка заказа", MessageBoxImage.Question))
            return;
        _cart.Clear();
        RefreshCart();
    }

    /// <summary>Сохраняет заказ в БД и списывает остатки со склада.</summary>
    private void CheckoutButton_Click(object sender, RoutedEventArgs e)
    {
        if (_cart.Count == 0) { App.Alert("Добавьте товар в заказ перед подтверждением.", "Пустой заказ", MessageBoxImage.Information); return; }

        decimal total = _cart.Sum(l => l.Quantity * l.UnitPrice);
        if (!App.Confirm($"Подтвердить заказ на сумму {total:N2} ₽? После подтверждения остатки будут списаны.", "Подтверждение заказа"))
            return;

        try
        {
            using ChudoContext db = new();
            List<int> stockIds = _cart.Select(l => l.Stock.Id).ToList();
            Dictionary<int, StockItem> stocks = db.StockItems
                .Where(s => stockIds.Contains(s.Id))
                .ToDictionary(s => s.Id);

            Order order = new() { OrderDate = DateTime.Now, UserId = _currentUser!.Id };
            foreach (CartLine line in _cart)
            {
                StockItem stock = stocks[line.Stock.Id];
                if (stock.Quantity < line.Quantity)
                    throw new InvalidOperationException($"Остаток товара «{line.Stock.Product.Name}», размер {line.Stock.Size.Value}, изменился. Обновите корзину.");

                stock.Quantity -= line.Quantity;
                order.OrderItems.Add(new OrderItem { StockItemId = stock.Id, Quantity = line.Quantity });
            }

            db.Orders.Add(order);
            db.SaveChanges();

            _cart.Clear();
            RefreshCart();
            ReloadCatalog();
            App.Alert($"Заказ №{order.Id} сохранён. Каталог обновлён.", "Заказ оформлен", MessageBoxImage.Information);
        }
        catch (Exception ex)
        {
            App.Alert($"Заказ не сохранён; транзакция отменена.\n\nПодробности: {ex.Message}", "Ошибка", MessageBoxImage.Error);
        }
    }

    /// <summary>Открывает окно списка заказов для менеджера или администратора.</summary>
    private void OrdersButton_Click(object sender, RoutedEventArgs e)
    {
        if (_currentUser is null || !IsManagerOrAdmin(_currentUser.Role.Name)) return;
        new OrdersWindow { Owner = this }.ShowDialog();
        ReloadCatalog();
    }

    /// <summary>Модель карточки товара с расчётом скидки и статуса остатка.</summary>
    private sealed record ProductCard(Product Product, bool HasDiscount)
    {
        public decimal PriceWithDiscount => HasDiscount ? Product.Price * 0.75m : Product.Price;
        public Visibility DiscountVisibility => HasDiscount ? Visibility.Visible : Visibility.Collapsed;
        public int TotalStock => Product.StockItems.Sum(s => s.Quantity);
        public string StockText => $"Наличие: {(TotalStock > 5 ? "Много" : "Мало")} · {TotalStock} пар";
        public string StockBackground => TotalStock <= 3 ? "#FFFF8080" : "Transparent";
        public string ImagePath => $"/Images/{(string.IsNullOrWhiteSpace(Product.Image) ? "picture.png" : Product.Image)}";
    }

    /// <summary>Строка текущего заказа в корзине.</summary>
    private sealed class CartLine(StockItem stock, int quantity, decimal unitPrice)
    {
        public StockItem Stock => stock;
        public decimal UnitPrice => unitPrice;
        public int Quantity { get; set; } = quantity;

        /// <summary>Возвращает текстовое представление позиции для списка корзины.</summary>
        public override string ToString() =>
            $"{stock.Product.Name} · {stock.Size.Value} размер · {Quantity} пар · {Quantity * unitPrice:N2} ₽";
    }
}
```

### `ProductWindow.xaml`

```xml
<Window x:Class="ChudoObuv.ProductWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Чудо Обувь — карточка товара" Height="520" Width="760"
        WindowStartupLocation="CenterOwner" Background="White" FontFamily="Calibri">
    <DockPanel Margin="15">
        <Image x:Name="ProductImage" DockPanel.Dock="Left" Width="200" Height="240" VerticalAlignment="Top" Margin="0,0,15,0"/>
        <DockPanel>
            <StackPanel DockPanel.Dock="Bottom" Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,10,0,0">
                <Button Content="Назад" IsCancel="True" Margin="0,0,8,0" Padding="10,4"/>
                <Button x:Name="AddButton" Content="Добавить в заказ" Click="Add_Click"
                        Background="{StaticResource AccentBrush}" Foreground="White" FontWeight="Bold" Padding="10,4"/>
            </StackPanel>
            <ScrollViewer VerticalScrollBarVisibility="Auto">
                <StackPanel>
                    <TextBlock Text="{Binding Name}" FontSize="23" FontWeight="Bold" TextWrapping="Wrap"/>
                    <TextBlock Text="{Binding Category.Name}" Foreground="{StaticResource MutedBrush}" Margin="0,5"/>
                    <TextBlock Text="{Binding Manufacture.Name}" FontWeight="Bold"/>
                    <TextBlock x:Name="PriceText" FontSize="20" Foreground="{StaticResource DarkAccentBrush}" FontWeight="Bold" Margin="0,9"/>
                    <TextBlock Text="Описание" FontWeight="Bold"/>
                    <TextBlock Text="{Binding Description, TargetNullValue='Описание отсутствует.'}" TextWrapping="Wrap" Margin="0,3,0,10"/>
                    <TextBlock Text="Состав" FontWeight="Bold"/>
                    <TextBlock Text="{Binding Composition, TargetNullValue='Состав не указан.'}" TextWrapping="Wrap" Margin="0,3,0,10"/>
                    <TextBlock Text="Выберите размер" FontWeight="Bold"/>
                    <ComboBox x:Name="StockBox" Margin="0,5,0,10" ToolTip="Доступные размеры на складе"/>
                    <TextBlock Text="Количество пар" FontWeight="Bold"/>
                    <TextBox x:Name="QuantityBox" Text="1" Width="100" HorizontalAlignment="Left" Margin="0,5" ToolTip="Укажите количество пар"/>
                </StackPanel>
            </ScrollViewer>
        </DockPanel>
    </DockPanel>
</Window>
```

### `ProductWindow.xaml.cs`

```csharp
using System.Windows;
using System.Windows.Media.Imaging;
using ChudoObuv.Models;

namespace ChudoObuv;

/// <summary>Карточка товара с выбором размера и количества пар.</summary>
public partial class ProductWindow : Window
{
    public StockItem? SelectedStock { get; private set; }
    public int SelectedQuantity { get; private set; }

    /// <summary>Заполняет карточку данными товара и списком доступных размеров.</summary>
    public ProductWindow(Product product, decimal price)
    {
        InitializeComponent();
        DataContext = product;
        PriceText.Text = $"Цена: {price:N2} ₽";

        string image = string.IsNullOrWhiteSpace(product.Image) ? "picture.png" : product.Image;
        ProductImage.Source = new BitmapImage(new Uri($"pack://application:,,,/Images/{image}"));

        StockBox.ItemsSource = product.StockItems
            .Where(s => s.Quantity > 0)
            .OrderBy(s => s.Size.Value)
            .ToList();

        if (StockBox.Items.Count > 0) StockBox.SelectedIndex = 0;
        else AddButton.IsEnabled = false;
    }

    /// <summary>Проверяет выбранный размер и количество перед добавлением в заказ.</summary>
    private void Add_Click(object sender, RoutedEventArgs e)
    {
        if (StockBox.SelectedItem is not StockItem stock)
        {
            App.Alert("Для товара нет доступных размеров.", "Нет в наличии");
            return;
        }
        if (!int.TryParse(QuantityBox.Text, out int quantity) || quantity < 1 || quantity > stock.Quantity)
        {
            App.Alert($"Введите целое количество пар от 1 до {stock.Quantity}.", "Неверное количество");
            return;
        }

        SelectedStock = stock;
        SelectedQuantity = quantity;
        DialogResult = true;
    }
}
```

### `OrdersWindow.xaml`

```xml
<Window x:Class="ChudoObuv.OrdersWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xml:lang="ru-RU"
        Title="Чудо Обувь — список заказов" Height="560" Width="850"
        WindowStartupLocation="CenterOwner" Background="White" FontFamily="Calibri">
    <DockPanel Margin="15">
        <TextBlock DockPanel.Dock="Top" Text="Заказы" FontSize="23" FontWeight="Bold" Margin="0,0,0,12"/>
        <StackPanel DockPanel.Dock="Bottom" Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,12,0,0">
            <Button Content="Состав заказа" Click="Details_Click" Margin="0,0,8,0" Padding="10,4" ToolTip="Показать товары выбранного заказа"/>
            <Button Content="Закрыть" IsCancel="True" Padding="10,4"/>
        </StackPanel>
        <DataGrid x:Name="OrdersGrid" AutoGenerateColumns="False" IsReadOnly="True" CanUserAddRows="False" SelectionMode="Single">
            <DataGrid.Columns>
                <DataGridTextColumn Header="№" Binding="{Binding Id}" Width="60"/>
                <DataGridTextColumn Header="Дата" Binding="{Binding OrderDate, StringFormat=dd.MM.yyyy HH:mm}" Width="150"/>
                <DataGridTextColumn Header="Клиент" Binding="{Binding User.FullName}" Width="*"/>
                <DataGridTextColumn Header="Позиций" Binding="{Binding OrderItems.Count}" Width="90"/>
                <DataGridTextColumn Header="Сумма" Binding="{Binding Total, StringFormat=N2}" Width="110"/>
            </DataGrid.Columns>
        </DataGrid>
    </DockPanel>
</Window>
```

### `OrdersWindow.xaml.cs`

```csharp
using System.Windows;
using ChudoObuv.Models;
using Microsoft.EntityFrameworkCore;

namespace ChudoObuv;

/// <summary>Окно просмотра списка заказов и их состава для сотрудников.</summary>
public partial class OrdersWindow : Window
{
    /// <summary>Инициализирует окно и загружает список заказов.</summary>
    public OrdersWindow()
    {
        InitializeComponent();
        LoadOrders();
    }

    /// <summary>Загружает заказы вместе с клиентами и товарными позициями из БД.</summary>
    private void LoadOrders()
    {
        try
        {
            using ChudoContext db = new();
            OrdersGrid.ItemsSource = db.Orders.AsNoTracking()
                .Include(o => o.User)
                .Include(o => o.OrderItems).ThenInclude(i => i.StockItem).ThenInclude(s => s.Product).ThenInclude(p => p.Manufacture)
                .Include(o => o.OrderItems).ThenInclude(i => i.StockItem).ThenInclude(s => s.Size)
                .OrderByDescending(o => o.OrderDate)
                .ToList();
        }
        catch (Exception ex)
        {
            App.Alert($"Не удалось загрузить заказы.\n{ex.Message}", "Ошибка базы данных", MessageBoxImage.Error);
        }
    }

    /// <summary>Показывает подробный состав выбранного заказа.</summary>
    private void Details_Click(object sender, RoutedEventArgs e)
    {
        if (OrdersGrid.SelectedItem is not Order order)
        {
            App.Alert("Выберите заказ в списке.", "Заказ не выбран");
            return;
        }

        string text = order.OrderItems.Count == 0
            ? "В заказе пока нет товаров."
            : string.Join(Environment.NewLine, order.OrderItems.Select(i =>
                $"{i.StockItem.Product.Name} — {i.StockItem.Product.Manufacture.Name}, " +
                $"размер {i.StockItem.Size.Value}, {i.Quantity} пар, " +
                $"{i.StockItem.Product.Price:N2} ₽ за пару"));

        App.Alert($"Заказ №{order.Id}\nКлиент: {order.User.FullName}\nДата: {order.OrderDate:g}\n\n{text}\n\nИтого: {order.Total:N2} ₽",
            "Состав заказа", MessageBoxImage.Information);
    }
}
```