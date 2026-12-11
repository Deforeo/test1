# Project Source Codebook — Chudo Obuv (Оптимизированная версия)

Содержит очищенные и сокращённые исходники проекта: настройки, `App`, модели/контекст БД и все рабочие окна. Удалены неиспользуемый черновик `Window1`, лишние запросы к БД, дублирующиеся обёртки и шаблонный код скаффолдинга.

> **Важно:** Оформление заказов изменяет остатки на складе, поэтому тестируйте сохранение заказов только на копии базы данных.

**Рекомендуемый порядок чтения:**
`Models и DbContext` → `LoginWindow` → `ProductWindow` → `MainWindow` → `OrdersWindow`

> Следите за тем, чтобы значения `x:Name` в XAML и имена обработчиков событий совпадали с кодом в файлах code-behind (`.xaml.cs`).

## Оглавление

* [Настройки проекта и точка входа](#настройки-проекта-и-точка-входа)
  * [ChudoОбувь.УчебныйПрототип.csproj](#chudoобувьучебныйпрототипcsproj)
  * [App.xaml](#appxaml)
  * [App.xaml.cs](#appxamlcs)
* [Модели и контекст БД (Models)](#модели-и-контекст-бд-models)
  * [Models\ChudoContext.cs](#modelschudocontextcs)
  * [Models\Category.cs](#modelscategorycs)
  * [Models\Manufacture.cs](#modelsmanufacturecs)
  * [Models\Order.cs](#modelsordercs)
  * [Models\OrderItem.cs](#modelsorderitemcs)
  * [Models\Product.cs](#modelsproductcs)
  * [Models\Role.cs](#modelsrolecs)
  * [Models\Size.cs](#modelssizecs)
  * [Models\StockItem.cs](#modelsstockitemcs)
  * [Models\Subcategory.cs](#modelssubcategorycs)
  * [Models\User.cs](#modelsusercs)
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

public partial class App : Application
{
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

/// <summary>Контекст Entity Framework Core для базы данных «Чудо Обувь» на Microsoft SQL Server.</summary>
public partial class ChudoContext : DbContext
{
    private const string DefaultConnectionString =
        "Server=(local);Database=ChudoObuv;Trusted_Connection=True;TrustServerCertificate=True;";

    public DbSet<Category> Categories { get; set; } = null!;
    public DbSet<Manufacture> Manufactures { get; set; } = null!;
    public DbSet<Order> Orders { get; set; } = null!;
    public DbSet<OrderItem> OrderItems { get; set; } = null!;
    public DbSet<Product> Products { get; set; } = null!;
    public DbSet<Role> Roles { get; set; } = null!;
    public DbSet<Size> Sizes { get; set; } = null!;
    public DbSet<StockItem> StockItems { get; set; } = null!;
    public DbSet<Subcategory> Subcategories { get; set; } = null!;
    public DbSet<User> Users { get; set; } = null!;

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        if (!optionsBuilder.IsConfigured)
        {
            string connectionString =
                Environment.GetEnvironmentVariable("CHUDO_OBUV_CONNECTION")
                ?? DefaultConnectionString;
            optionsBuilder.UseSqlServer(connectionString);
        }
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>().Property(p => p.Price).HasPrecision(10, 2);
        modelBuilder.Entity<Size>().Property(s => s.Value).HasPrecision(4, 1);

        modelBuilder.Entity<OrderItem>()
            .HasOne(d => d.Order).WithMany(p => p.OrderItems)
            .HasForeignKey(d => d.OrderId).OnDelete(DeleteBehavior.Cascade);

        modelBuilder.Entity<OrderItem>()
            .HasOne(d => d.StockItem).WithMany(p => p.OrderItems)
            .HasForeignKey(d => d.StockItemId).OnDelete(DeleteBehavior.Restrict);

        modelBuilder.Entity<StockItem>()
            .HasOne(d => d.Product).WithMany(p => p.StockItems)
            .HasForeignKey(d => d.ProductId).OnDelete(DeleteBehavior.Cascade);

        // Имена таблиц и столбцов в базе заданы в snake_case.
        foreach (IMutableEntityType entity in modelBuilder.Model.GetEntityTypes())
        {
            if (entity.GetTableName() is not string tableName) continue;

            entity.SetTableName(ToSnakeCase(tableName));
            StoreObjectIdentifier store = StoreObjectIdentifier.Table(tableName, entity.GetSchema());
            foreach (IMutableProperty property in entity.GetProperties())
            {
                property.SetColumnName(ToSnakeCase(property.GetColumnName(store) ?? property.Name));
            }
        }
    }

    private static string ToSnakeCase(string name) =>
        Regex.Replace(name, "(?<!^)[A-Z]", "_$0").ToLowerInvariant();
}
```

### `Models\Category.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Категория обуви (детская, женская, мужская).</summary>
public partial class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = null!;
    public ICollection<Product> Products { get; set; } = [];
}
```

### `Models\Manufacture.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Производитель обуви.</summary>
public partial class Manufacture
{
    public int Id { get; set; }
    public string Name { get; set; } = null!;
    public ICollection<Product> Products { get; set; } = [];
}
```

### `Models\Order.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Заказ обуви.</summary>
public partial class Order
{
    public int Id { get; set; }
    public DateTime OrderDate { get; set; }
    public int UserId { get; set; }
    public User User { get; set; } = null!;
    public ICollection<OrderItem> OrderItems { get; set; } = [];
}
```

### `Models\OrderItem.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Позиция заказа: товарная позиция каталога и количество пар.</summary>
public partial class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int StockItemId { get; set; }
    public int Quantity { get; set; }
    public Order Order { get; set; } = null!;
    public StockItem StockItem { get; set; } = null!;
}
```

### `Models\Product.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Модель обуви из каталога.</summary>
public partial class Product
{
    public int Id { get; set; }
    public int CategoryId { get; set; }
    public int SubcategoryId { get; set; }
    public int ManufactureId { get; set; }
    public string Name { get; set; } = null!;
    public string? Description { get; set; }
    public string? Composition { get; set; }
    public decimal Price { get; set; }
    public string? Image { get; set; }

    public Category Category { get; set; } = null!;
    public Subcategory Subcategory { get; set; } = null!;
    public Manufacture Manufacture { get; set; } = null!;
    public ICollection<StockItem> StockItems { get; set; } = [];
}
```

### `Models\Role.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Роль пользователя системы.</summary>
public partial class Role
{
    public int Id { get; set; }
    public string Name { get; set; } = null!;
    public ICollection<User> Users { get; set; } = [];
}
```

### `Models\Size.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Размер обуви.</summary>
public partial class Size
{
    public int Id { get; set; }
    public decimal Value { get; set; }
    public ICollection<StockItem> StockItems { get; set; } = [];
}
```

### `Models\StockItem.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Товарная позиция каталога: сочетание модели и размера с остатком.</summary>
public partial class StockItem
{
    public int Id { get; set; }
    public int ProductId { get; set; }
    public int SizeId { get; set; }
    public int Quantity { get; set; }

    public Product Product { get; set; } = null!;
    public Size Size { get; set; } = null!;
    public ICollection<OrderItem> OrderItems { get; set; } = [];
}
```

### `Models\Subcategory.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Подкатегория обуви (кроссовки, сапоги, туфли и т.д.).</summary>
public partial class Subcategory
{
    public int Id { get; set; }
    public string Name { get; set; } = null!;
    public ICollection<Product> Products { get; set; } = [];
}
```

### `Models\User.cs`

```csharp
namespace ChudoObuv.Models;

/// <summary>Пользователь системы (администратор, менеджер, клиент).</summary>
public partial class User
{
    public int Id { get; set; }
    public string LastName { get; set; } = null!;
    public string FirstName { get; set; } = null!;
    public string? MiddleName { get; set; }
    public string Login { get; set; } = null!;
    public int RoleId { get; set; }

    public Role Role { get; set; } = null!;
    public ICollection<Order> Orders { get; set; } = [];

    /// <summary>ФИО пользователя для отображения в интерфейсе.</summary>
    public string FullName => $"{LastName} {FirstName} {MiddleName}".Trim();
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
        <TextBox x:Name="LoginInput" Margin="0,5,0,10" Padding="8"/>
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

/// <summary>Авторизация по логину, соответствующая КИМ 2027: пароль не запрашивается.</summary>
public partial class LoginWindow : Window
{
    public User? AuthenticatedUser { get; private set; }

    public LoginWindow()
    {
        InitializeComponent();
        LoginInput.Focus();
    }

    private void Login_Click(object sender, RoutedEventArgs e)
    {
        string login = LoginInput.Text.Trim();
        if (login.Length == 0)
        {
            MessageBox.Show("Введите логин пользователя.", "Проверка ввода", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
        try
        {
            using ChudoContext db = new();
            AuthenticatedUser = db.Users.Include(u => u.Role).FirstOrDefault(u => u.Login == login);
            if (AuthenticatedUser is null)
            {
                MessageBox.Show("Пользователь с таким логином не найден. Проверьте логин и попробуйте ещё раз.", "Вход не выполнен", MessageBoxButton.OK, MessageBoxImage.Warning);
                return;
            }
            DialogResult = true;
        }
        catch (Exception ex)
        {
            MessageBox.Show($"Не удалось выполнить вход. Проверьте подключение к базе данных.\n\n{ex.Message}", "Ошибка входа", MessageBoxButton.OK, MessageBoxImage.Error);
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
    <Grid Margin="15">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition Width="Auto"/>
            </Grid.ColumnDefinitions>
            <StackPanel Orientation="Horizontal">
                <Image Source="/Images/logo.png" Width="120" Height="45" Stretch="Uniform" Margin="0,0,10,0"/>
                <StackPanel VerticalAlignment="Center">
                    <TextBlock Text="Чудо Обувь" FontSize="20" FontWeight="Bold"/>
                    <TextBlock Text="Магазин обуви" Foreground="{StaticResource MutedBrush}"/>
                </StackPanel>
            </StackPanel>
            <StackPanel Grid.Column="1" HorizontalAlignment="Right">
                <TextBlock x:Name="UserNameText" Text="Не авторизован" FontWeight="Bold" HorizontalAlignment="Right"/>
                <TextBlock x:Name="RoleText" Foreground="{StaticResource MutedBrush}" HorizontalAlignment="Right"/>
                <StackPanel Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,5,0,0">
                    <Button x:Name="OrdersButton" Content="Заказы" Click="OrdersButton_Click" Visibility="Collapsed" Margin="0,0,8,0"/>
                    <Button Content="Сменить пользователя" Click="SwitchUserButton_Click"/>
                </StackPanel>
            </StackPanel>
        </Grid>

        <StackPanel Grid.Row="1" Orientation="Horizontal" Margin="0,12" Background="{StaticResource MintBrush}">
            <TextBlock Text="Поиск" VerticalAlignment="Center" Margin="10,0,5,0"/>
            <TextBox x:Name="SearchBox" Width="200" Margin="0,8" ToolTip="Поиск по названию и описанию" TextChanged="Filters_Changed"/>
            <TextBlock Text="Категория" VerticalAlignment="Center" Margin="10,0,5,0"/>
            <ComboBox x:Name="CategoryBox" Width="160" Margin="0,8" DisplayMemberPath="Name" SelectedValuePath="Id" SelectionChanged="Filters_Changed"/>
            <TextBlock Text="Сортировка" VerticalAlignment="Center" Margin="10,0,5,0"/>
            <ComboBox x:Name="SortBox" Width="180" Margin="0,8" SelectedIndex="0" SelectionChanged="Filters_Changed">
                <ComboBoxItem Content="Без сортировки"/>
                <ComboBoxItem Content="Цена: по возрастанию"/>
                <ComboBoxItem Content="Цена: по убыванию"/>
            </ComboBox>
        </StackPanel>

        <Grid Grid.Row="2">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition Width="320"/>
            </Grid.ColumnDefinitions>
            <DockPanel Margin="0,0,12,0">
                <TextBlock x:Name="CatalogStatusText" DockPanel.Dock="Bottom" Foreground="{StaticResource MutedBrush}" TextWrapping="Wrap"/>
                <ScrollViewer VerticalScrollBarVisibility="Auto">
                    <ItemsControl x:Name="ProductsList">
                        <ItemsControl.ItemsPanel>
                            <ItemsPanelTemplate><WrapPanel/></ItemsPanelTemplate>
                        </ItemsControl.ItemsPanel>
                        <ItemsControl.ItemTemplate>
                            <DataTemplate>
                                <Button Tag="{Binding}" Click="ProductCard_Click" Padding="0" Margin="0,0,10,10" BorderThickness="0" Background="Transparent">
                                    <StackPanel Width="240" Margin="0,0,0,10">
                                        <Image Source="{Binding ImagePath}" Height="120" Stretch="Uniform"/>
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

            <Border Grid.Column="1" Background="{StaticResource MintBrush}" Padding="10">
                <DockPanel>
                    <StackPanel DockPanel.Dock="Top">
                        <TextBlock Text="Текущий заказ" FontSize="18" FontWeight="Bold"/>
                        <TextBlock x:Name="CartCountText" Text="Корзина пуста" Foreground="{StaticResource MutedBrush}" Margin="0,0,0,8"/>
                    </StackPanel>
                    <StackPanel DockPanel.Dock="Bottom">
                        <DockPanel Margin="0,8">
                            <TextBlock Text="Итого" FontWeight="Bold"/>
                            <TextBlock x:Name="CartTotalText" Text="0,00 ₽" FontWeight="Bold" HorizontalAlignment="Right"/>
                        </DockPanel>
                        <Button Content="Подтвердить заказ" Click="CheckoutButton_Click" Background="{StaticResource AccentBrush}" Foreground="White" FontWeight="Bold"/>
                        <Button Content="Очистить заказ" Click="ClearCartButton_Click" Margin="0,5,0,0"/>
                    </StackPanel>
                    <ListBox x:Name="CartList"/>
                </DockPanel>
            </Border>
        </Grid>

        <TextBlock Grid.Row="3" Text="Каталог обновляется автоматически после каждой операции с базой данных." Foreground="{StaticResource MutedBrush}" Margin="0,8,0,0"/>
    </Grid>
</Window>
```

### `MainWindow.xaml.cs`

```csharp
using System.Collections.ObjectModel;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using Microsoft.EntityFrameworkCore;
using ChudoObuv.Models;

namespace ChudoObuv;

/// <summary>Главное окно каталога, поисковых фильтров и текущего заказа.</summary>
public partial class MainWindow : Window
{
    private static readonly Brush LowStockBrush = new SolidColorBrush(Color.FromRgb(255, 128, 128));

    private List<ProductCard> _allProducts = [];
    private readonly ObservableCollection<CartLine> _cart = [];
    private User? _currentUser;
    private bool _isLoading;

    public MainWindow()
    {
        InitializeComponent();
        CartList.ItemsSource = _cart;
    }

    private void Window_Loaded(object sender, RoutedEventArgs e)
    {
        if (Login()) ReloadCatalog();
        else Close();
    }

    private bool Login()
    {
        LoginWindow loginWindow = new() { Owner = this };
        if (loginWindow.ShowDialog() != true || loginWindow.AuthenticatedUser is null)
            return false;

        _currentUser = loginWindow.AuthenticatedUser;
        UserNameText.Text = _currentUser.FullName;
        RoleText.Text = _currentUser.Role.Name;
        OrdersButton.Visibility = IsManagerOrAdmin(_currentUser.Role.Name)
            ? Visibility.Visible
            : Visibility.Collapsed;
        return true;
    }

    private static bool IsManagerOrAdmin(string roleName) =>
        roleName.Contains("менедж", StringComparison.OrdinalIgnoreCase) ||
        roleName.Contains("админист", StringComparison.OrdinalIgnoreCase);

    private void SwitchUserButton_Click(object sender, RoutedEventArgs e)
    {
        if (Login()) ApplyFilters();
    }

    private void ReloadCatalog()
    {
        _isLoading = true;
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
            Alert($"Не удалось загрузить каталог. Проверьте SQL Server и базу ChudoObuv.\n\nПодробности: {ex.Message}", "Ошибка", MessageBoxImage.Error);
        }
        finally
        {
            _isLoading = false;
        }
        ApplyFilters();
    }

    private void ApplyFilters()
    {
        if (_isLoading || !IsLoaded) return;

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

    private void Filters_Changed(object sender, RoutedEventArgs e) => ApplyFilters();

    private void ProductCard_Click(object sender, RoutedEventArgs e)
    {
        if (sender is not Button { Tag: ProductCard card }) return;
        ProductWindow dialog = new(card.Product, card.HasDiscount) { Owner = this };
        if (dialog.ShowDialog() == true && dialog.SelectedStock is StockItem stock)
            AddToCart(stock, dialog.SelectedQuantity, dialog.SelectedUnitPrice);
    }

    private void AddToCart(StockItem stock, int quantity, decimal unitPrice)
    {
        CartLine? existing = _cart.FirstOrDefault(l => l.Stock.Id == stock.Id);
        int totalQuantity = quantity + (existing?.Quantity ?? 0);
        if (totalQuantity > stock.Quantity)
        {
            Alert($"Доступно только {stock.Quantity} пар выбранного размера. В корзине уже {existing?.Quantity ?? 0}.", "Недостаточный остаток");
            return;
        }

        if (existing is null) _cart.Add(new CartLine(stock, quantity, unitPrice));
        else existing.Quantity = totalQuantity;
        RefreshCart();
    }

    private void RefreshCart()
    {
        CartList.Items.Refresh();
        CartCountText.Text = _cart.Count == 0
            ? "Корзина пуста"
            : $"{_cart.Count} позиций · {_cart.Sum(l => l.Quantity)} пар";
        CartTotalText.Text = $"{_cart.Sum(l => l.Quantity * l.UnitPrice):N2} ₽";
    }

    private void ClearCartButton_Click(object sender, RoutedEventArgs e)
    {
        if (_cart.Count == 0 || !Confirm("Удалить все товары из текущего заказа?", "Очистка заказа", MessageBoxImage.Question))
            return;
        _cart.Clear();
        RefreshCart();
    }

    private void CheckoutButton_Click(object sender, RoutedEventArgs e)
    {
        if (_cart.Count == 0) { Alert("Добавьте товар в заказ перед подтверждением.", "Пустой заказ", MessageBoxImage.Information); return; }
        if (_currentUser is null) { Alert("Сначала войдите по логину пользователя.", "Требуется вход"); return; }

        decimal total = _cart.Sum(l => l.Quantity * l.UnitPrice);
        if (!Confirm($"Подтвердить заказ на сумму {total:N2} ₽? После подтверждения остатки будут списаны.", "Подтверждение заказа"))
            return;

        try
        {
            using ChudoContext db = new();
            List<int> stockIds = _cart.Select(l => l.Stock.Id).ToList();
            Dictionary<int, StockItem> stocks = db.StockItems
                .Where(s => stockIds.Contains(s.Id))
                .ToDictionary(s => s.Id);

            Order order = new() { OrderDate = DateTime.Now, UserId = _currentUser.Id };
            foreach (CartLine line in _cart)
            {
                StockItem stock = stocks[line.Stock.Id];
                if (stock.Quantity < line.Quantity)
                    throw new InvalidOperationException($"Остаток товара «{line.Stock.Product.Name}», размер {line.Stock.Size.Value}, изменился. Обновите корзину и повторите заказ.");

                stock.Quantity -= line.Quantity;
                order.OrderItems.Add(new OrderItem { StockItemId = stock.Id, Quantity = line.Quantity });
            }

            db.Orders.Add(order);
            db.SaveChanges();

            _cart.Clear();
            RefreshCart();
            ReloadCatalog();
            Alert($"Заказ №{order.Id} сохранён. Каталог обновлён.", "Заказ оформлен", MessageBoxImage.Information);
        }
        catch (Exception ex)
        {
            Alert($"Заказ не сохранён; транзакция отменена.\n\nПодробности: {ex.Message}", "Ошибка", MessageBoxImage.Error);
        }
    }

    private void OrdersButton_Click(object sender, RoutedEventArgs e)
    {
        if (_currentUser is null || !IsManagerOrAdmin(_currentUser.Role.Name))
        {
            Alert("У вашей роли нет доступа к управлению заказами.", "Доступ запрещён");
            return;
        }
        new OrdersWindow { Owner = this }.ShowDialog();
        ReloadCatalog();
    }

    private static void Alert(string text, string title, MessageBoxImage icon = MessageBoxImage.Warning) =>
        MessageBox.Show(text, title, MessageBoxButton.OK, icon);

    private static bool Confirm(string text, string title, MessageBoxImage icon = MessageBoxImage.Warning) =>
        MessageBox.Show(text, title, MessageBoxButton.YesNo, icon) == MessageBoxResult.Yes;

    private sealed record ProductCard(Product Product, bool HasDiscount)
    {
        public decimal PriceWithDiscount => HasDiscount ? Product.Price * 0.75m : Product.Price;
        public Visibility DiscountVisibility => HasDiscount ? Visibility.Visible : Visibility.Collapsed;
        public int TotalStock => Product.StockItems.Sum(s => s.Quantity);
        public string StockText => $"Наличие: {(TotalStock > 5 ? "Много" : "Мало")} · {TotalStock} пар";
        public Brush StockBackground => TotalStock <= 3 ? LowStockBrush : Brushes.Transparent;
        public string ImagePath => $"/Images/{(string.IsNullOrWhiteSpace(Product.Image) ? "picture.png" : Product.Image)}";
    }

    private sealed class CartLine(StockItem stock, int quantity, decimal unitPrice)
    {
        public StockItem Stock => stock;
        public decimal UnitPrice => unitPrice;
        public int Quantity { get; set; } = quantity;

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
    <Grid Margin="15">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="220"/>
            <ColumnDefinition Width="*"/>
        </Grid.ColumnDefinitions>
        <Image x:Name="ProductImage" Width="200" Height="240" VerticalAlignment="Top" Stretch="Uniform"/>
        <StackPanel Grid.Column="1">
            <TextBlock Text="{Binding Name}" FontSize="23" FontWeight="Bold" TextWrapping="Wrap"/>
            <TextBlock Text="{Binding Category.Name}" Foreground="{StaticResource MutedBrush}" Margin="0,5"/>
            <TextBlock Text="{Binding Manufacture.Name}" FontWeight="Bold"/>
            <TextBlock x:Name="PriceText" FontSize="20" Foreground="{StaticResource DarkAccentBrush}" FontWeight="Bold" Margin="0,9"/>
            <ScrollViewer Height="270" VerticalScrollBarVisibility="Auto">
                <StackPanel>
                    <TextBlock Text="Описание" FontWeight="Bold"/>
                    <TextBlock Text="{Binding Description, TargetNullValue='Описание отсутствует.'}" TextWrapping="Wrap" Margin="0,3,0,10"/>
                    <TextBlock Text="Состав" FontWeight="Bold"/>
                    <TextBlock Text="{Binding Composition, TargetNullValue='Состав не указан.'}" TextWrapping="Wrap" Margin="0,3,0,10"/>
                    <TextBlock Text="Выберите размер" FontWeight="Bold"/>
                    <ComboBox x:Name="StockBox" DisplayMemberPath="Text" Margin="0,5,0,10"/>
                    <TextBlock Text="Количество пар" FontWeight="Bold"/>
                    <TextBox x:Name="QuantityBox" Text="1" Width="100" HorizontalAlignment="Left" Margin="0,5"/>
                </StackPanel>
            </ScrollViewer>
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,8,0,0">
                <Button Content="Назад" IsCancel="True" Margin="0,0,8,0"/>
                <Button x:Name="AddButton" Content="Добавить в заказ" Click="Add_Click"
                        Background="{StaticResource AccentBrush}" Foreground="White" FontWeight="Bold"/>
            </StackPanel>
        </StackPanel>
    </Grid>
</Window>
```

### `ProductWindow.xaml.cs`

```csharp
using System.Windows;
using System.Windows.Media.Imaging;
using ChudoObuv.Models;

namespace ChudoObuv;

/// <summary>Показывает сведения о модели, доступные размеры и ввод количества.</summary>
public partial class ProductWindow : Window
{
    public StockItem? SelectedStock { get; private set; }
    public int SelectedQuantity { get; private set; }
    public decimal SelectedUnitPrice { get; }

    public ProductWindow(Product product, bool hasDiscount)
    {
        InitializeComponent();
        DataContext = product;
        SelectedUnitPrice = product.Price * (hasDiscount ? 0.75m : 1m);
        PriceText.Text = $"Цена: {SelectedUnitPrice:N2} ₽";

        string image = string.IsNullOrWhiteSpace(product.Image) ? "picture.png" : product.Image;
        ProductImage.Source = new BitmapImage(new Uri($"pack://application:,,,/Images/{image}"));

        StockBox.ItemsSource = product.StockItems
            .Where(s => s.Quantity > 0)
            .OrderBy(s => s.Size.Value)
            .Select(s => new StockItemChoice(s, $"{s.Size.Value} · доступно {s.Quantity}"))
            .ToList();

        if (StockBox.Items.Count > 0) StockBox.SelectedIndex = 0;
        else AddButton.IsEnabled = false;
    }

    private void Add_Click(object sender, RoutedEventArgs e)
    {
        if (StockBox.SelectedItem is not StockItemChoice choice)
        {
            MessageBox.Show("Для товара нет доступных размеров.", "Нет в наличии", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
        if (!int.TryParse(QuantityBox.Text, out int quantity) || quantity < 1)
        {
            MessageBox.Show("Введите целое количество пар больше нуля.", "Неверное количество", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
        if (quantity > choice.Stock.Quantity)
        {
            MessageBox.Show($"Для размера {choice.Stock.Size.Value} доступно {choice.Stock.Quantity} пар. Уменьшите количество.", "Недостаточный остаток", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }

        SelectedStock = choice.Stock;
        SelectedQuantity = quantity;
        DialogResult = true;
    }

    private sealed record StockItemChoice(StockItem Stock, string Text);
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
    <Grid Margin="15">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>
        <TextBlock Text="Заказы" FontSize="23" FontWeight="Bold" Margin="0,0,0,12"/>
        <DataGrid x:Name="OrdersGrid" Grid.Row="1" AutoGenerateColumns="False"
                  IsReadOnly="True" CanUserAddRows="False" SelectionMode="Single">
            <DataGrid.Columns>
                <DataGridTextColumn Header="№" Binding="{Binding Id}" Width="60"/>
                <DataGridTextColumn Header="Дата" Binding="{Binding OrderDate, StringFormat=dd.MM.yyyy HH:mm}" Width="150"/>
                <DataGridTextColumn Header="Клиент" Binding="{Binding CustomerName}" Width="*"/>
                <DataGridTextColumn Header="Позиций" Binding="{Binding ItemCount}" Width="90"/>
                <DataGridTextColumn Header="Сумма" Binding="{Binding Total, StringFormat=N2}" Width="110"/>
            </DataGrid.Columns>
        </DataGrid>
        <StackPanel Grid.Row="2" Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,12,0,0">
            <Button Content="Состав заказа" Click="Details_Click" Margin="0,0,8,0"/>
            <Button Content="Закрыть" IsCancel="True"/>
        </StackPanel>
    </Grid>
</Window>
```

### `OrdersWindow.xaml.cs`

```csharp
using System.Windows;
using ChudoObuv.Models;
using Microsoft.EntityFrameworkCore;

namespace ChudoObuv;

/// <summary>Простой список заказов и просмотр их состава для сотрудника.</summary>
public partial class OrdersWindow : Window
{
    public OrdersWindow()
    {
        InitializeComponent();
        LoadOrders();
    }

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
                .AsEnumerable()
                .Select(o => new OrderRow(
                    o.Id,
                    o.OrderDate,
                    o.User.FullName,
                    o.OrderItems.Count,
                    o.OrderItems.Sum(i => i.Quantity * i.StockItem.Product.Price),
                    o.OrderItems.ToList()))
                .ToList();
        }
        catch (Exception ex)
        {
            MessageBox.Show($"Не удалось загрузить заказы.\n{ex.Message}", "Ошибка базы данных", MessageBoxButton.OK, MessageBoxImage.Error);
        }
    }

    private void Details_Click(object sender, RoutedEventArgs e)
    {
        if (OrdersGrid.SelectedItem is not OrderRow order)
        {
            MessageBox.Show("Выберите заказ в списке.", "Заказ не выбран", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }

        string text = order.Items.Count == 0
            ? "В заказе пока нет товаров."
            : string.Join(Environment.NewLine, order.Items.Select(i =>
                $"{i.StockItem.Product.Name} — {i.StockItem.Product.Manufacture.Name}, " +
                $"размер {i.StockItem.Size.Value}, {i.Quantity} пар, " +
                $"{i.StockItem.Product.Price:N2} ₽ за пару"));

        MessageBox.Show($"Заказ №{order.Id}\nКлиент: {order.CustomerName}\nДата: {order.OrderDate:g}\n\n{text}\n\nИтого: {order.Total:N2} ₽",
            "Состав заказа", MessageBoxButton.OK, MessageBoxImage.Information);
    }

    private sealed record OrderRow(int Id, DateTime OrderDate, string CustomerName, int ItemCount, decimal Total, List<OrderItem> Items);
}
```