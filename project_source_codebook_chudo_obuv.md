# Project Source Codebook — Chudo Obuv (Учебный проект)

Содержит снимки исходного кода для настроек проекта, `App`, моделей/контекста базы данных и активных окон. Сгенерированные файлы из папок `bin/`, `obj/` и бинарные файлы изображений исключены.

> **Важно:** Оформление заказов изменяет остатки на складе, поэтому тестируйте сохранение заказов только на копии базы данных.

**Рекомендуемый порядок чтения:**  
`Models и DbContext` → `LoginWindow` → `ProductWindow` → `MainWindow` → `OrdersWindow`

> Следите за тем, чтобы значения `x:Name` в XAML и имена обработчиков событий совпадали с кодом в файлах code-behind (`.xaml.cs`).

---

## Оглавление

- [Настройки проекта и точка входа](#настройки-проекта-и-точка-входа)
  - [App.xaml](#appxaml)
  - [App.xaml.cs](#appxamlcs)
  - [ChudoОбувь.УчебныйПрототип.csproj](#chudoобувьучебныйпрототипcsproj)
- [Модели и контекст БД (Models)](#модели-и-контекст-бд-models)
  - [Models\ChudoContext.cs](#modelschudocontextcs)
  - [Models\Category.cs](#modelscategorycs)
  - [Models\Manufacture.cs](#modelsmanufacturecs)
  - [Models\Order.cs](#modelsordercs)
  - [Models\OrderItem.cs](#modelsorderitemcs)
  - [Models\Product.cs](#modelsproductcs)
  - [Models\Role.cs](#modelsrolecs)
  - [Models\Size.cs](#modelssizecs)
  - [Models\StockItem.cs](#modelsstockitemcs)
  - [Models\Subcategory.cs](#modelssubcategorycs)
  - [Models\User.cs](#modelsusercs)
- [Окна приложения](#окна-приложения)
  - [LoginWindow.xaml](#loginwindowxaml)
  - [LoginWindow.xaml.cs](#loginwindowxamlcs)
  - [MainWindow.xaml](#mainwindowxaml)
  - [MainWindow.xaml.cs](#mainwindowxamlcs)
  - [ProductWindow.xaml](#productwindowxaml)
  - [ProductWindow.xaml.cs](#productwindowxamlcs)
  - [OrdersWindow.xaml](#orderswindowxaml)
  - [OrdersWindow.xaml.cs](#orderswindowxamlcs)
  - [Window1.xaml](#window1xaml)
  - [Window1.xaml.cs](#window1xamlcs)

---

## Настройки проекта и точка входа

### `App.xaml`

```xml
<Application x:Class="ChudoObuv.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             StartupUri="MainWindow.xaml">
    <Application.Resources>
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

### `ChudoОбувь.УчебныйПрототип.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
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

---

## Модели и контекст БД (Models)

### `Models\ChudoContext.cs`

```csharp
using System.Text;
using ChudoObuv.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata;

namespace ChudoObuv.Models;

/// <summary>
/// Контекст Entity Framework Core для базы данных «Чудо Обувь» на Microsoft SQL Server.
/// Модели получены обратным проектированием (scaffold) схемы базы данных.
/// </summary>
public partial class ChudoContext : DbContext
{
    /// <summary>Строка подключения к локальному SQL Server (экземпляр по умолчанию).</summary>
    private const string DefaultConnectionString =
        "Server=(local);Database=ChudoObuv;Trusted_Connection=True;TrustServerCertificate=True;";

    public ChudoContext()
    {
    }

    public ChudoContext(DbContextOptions<ChudoContext> options)
        : base(options)
    {
    }

    public virtual DbSet<Category> Categories { get; set; } = null!;
    public virtual DbSet<Manufacture> Manufactures { get; set; } = null!;
    public virtual DbSet<Order> Orders { get; set; } = null!;
    public virtual DbSet<OrderItem> OrderItems { get; set; } = null!;
    public virtual DbSet<Product> Products { get; set; } = null!;
    public virtual DbSet<Role> Roles { get; set; } = null!;
    public virtual DbSet<Size> Sizes { get; set; } = null!;
    public virtual DbSet<StockItem> StockItems { get; set; } = null!;
    public virtual DbSet<Subcategory> Subcategories { get; set; } = null!;
    public virtual DbSet<User> Users { get; set; } = null!;

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        if (!optionsBuilder.IsConfigured)
        {
            // Строку подключения можно переопределить переменной среды CHUDO_OBUV_CONNECTION.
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

        // Имена таблиц и столбцов в базе заданы в snake_case, как принято в схеме.
        foreach (IMutableEntityType entity in modelBuilder.Model.GetEntityTypes())
        {
            string? tableName = entity.GetTableName();
            if (tableName is null)
            {
                continue;
            }

            entity.SetTableName(ToSnakeCase(tableName));
            StoreObjectIdentifier store = StoreObjectIdentifier.Table(tableName, entity.GetSchema());
            foreach (IMutableProperty property in entity.GetProperties())
            {
                property.SetColumnName(ToSnakeCase(property.GetColumnName(store) ?? property.Name));
            }
        }

        OnModelCreatingPartial(modelBuilder);
    }

    private static string ToSnakeCase(string name)
    {
        StringBuilder builder = new(name.Length + 8);
        for (int index = 0; index < name.Length; index++)
        {
            char symbol = name[index];
            if (char.IsUpper(symbol))
            {
                if (index > 0)
                {
                    builder.Append('_');
                }

                builder.Append(char.ToLowerInvariant(symbol));
            }
            else
            {
                builder.Append(symbol);
            }
        }

        return builder.ToString();
    }

    partial void OnModelCreatingPartial(ModelBuilder modelBuilder);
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

    public virtual ICollection<Product> Products { get; set; } = new HashSet<Product>();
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

    public virtual ICollection<Product> Products { get; set; } = new HashSet<Product>();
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

    public virtual User User { get; set; } = null!;

    public virtual ICollection<OrderItem> OrderItems { get; set; } = new HashSet<OrderItem>();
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

    public virtual Order Order { get; set; } = null!;

    public virtual StockItem StockItem { get; set; } = null!;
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

    public virtual Category Category { get; set; } = null!;

    public virtual Subcategory Subcategory { get; set; } = null!;

    public virtual Manufacture Manufacture { get; set; } = null!;

    public virtual ICollection<StockItem> StockItems { get; set; } = new HashSet<StockItem>();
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

    public virtual ICollection<User> Users { get; set; } = new HashSet<User>();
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

    public virtual ICollection<StockItem> StockItems { get; set; } = new HashSet<StockItem>();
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

    public virtual Product Product { get; set; } = null!;

    public virtual Size Size { get; set; } = null!;

    public virtual ICollection<OrderItem> OrderItems { get; set; } = new HashSet<OrderItem>();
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

    public virtual ICollection<Product> Products { get; set; } = new HashSet<Product>();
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

    public virtual Role Role { get; set; } = null!;

    public virtual ICollection<Order> Orders { get; set; } = new HashSet<Order>();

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
        <TextBlock x:Name="Hint" Foreground="#657572" TextWrapping="Wrap" Margin="0,0,0,10"/>
        <StackPanel Orientation="Horizontal" HorizontalAlignment="Right">
            <Button Content="Отмена" IsCancel="True" Padding="12,7" Margin="0,0,8,0"/>
            <Button Content="Войти" IsDefault="True" Click="Login_Click" Padding="16,7" Background="#397E7C" Foreground="White"/>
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
        Hint.Text = "Введите логин из таблицы пользователей. Пароль по требованиям не нужен.";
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
        Title="Чудо Обувь — каталог" Height="800" Width="1200"
        WindowStartupLocation="CenterScreen" Background="White" FontFamily="Calibri"
        Loaded="Window_Loaded">
    <Window.Resources>
        <SolidColorBrush x:Key="MintBrush" Color="#D2F6E7"/>
        <SolidColorBrush x:Key="AccentBrush" Color="#70B2AF"/>
    </Window.Resources>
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
                <Image x:Name="LogoImage" Width="120" Height="45" Stretch="Uniform" Margin="0,0,10,0"/>
                <StackPanel VerticalAlignment="Center">
                    <TextBlock Text="Чудо Обувь" FontSize="20" FontWeight="Bold"/>
                    <TextBlock Text="Магазин обуви" Foreground="#52635F"/>
                </StackPanel>
            </StackPanel>
            <StackPanel Grid.Column="1" HorizontalAlignment="Right">
                <TextBlock x:Name="UserNameText" Text="Не авторизован" FontWeight="Bold" HorizontalAlignment="Right"/>
                <TextBlock x:Name="RoleText" Foreground="#52635F" HorizontalAlignment="Right"/>
                <StackPanel Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,5,0,0">
                    <Button x:Name="OrdersButton" Content="Заказы" Click="OrdersButton_Click" Visibility="Collapsed" Margin="0,0,8,0"/>
                    <Button x:Name="SwitchUserButton" Content="Сменить пользователя" Click="SwitchUserButton_Click"/>
                </StackPanel>
            </StackPanel>
        </Grid>

        <StackPanel Grid.Row="1" Orientation="Horizontal" Margin="0,12" Background="{StaticResource MintBrush}">
            <TextBlock Text="Поиск" VerticalAlignment="Center" Margin="10,0,5,0"/>
            <TextBox x:Name="SearchBox" Width="200" Margin="0,8" ToolTip="Поиск по названию и описанию" TextChanged="SearchBox_TextChanged"/>
            <TextBlock Text="Категория" VerticalAlignment="Center" Margin="10,0,5,0"/>
            <ComboBox x:Name="CategoryBox" Width="160" Margin="0,8" SelectionChanged="Filters_Changed"/>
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
                <TextBlock x:Name="CatalogStatusText" DockPanel.Dock="Bottom" Foreground="#52635F" TextWrapping="Wrap"/>
                <ScrollViewer VerticalScrollBarVisibility="Auto">
                    <ItemsControl x:Name="ProductsList">
                        <ItemsControl.ItemsPanel>
                            <ItemsPanelTemplate><WrapPanel/></ItemsPanelTemplate>
                        </ItemsControl.ItemsPanel>
                        <ItemsControl.ItemTemplate>
                            <DataTemplate>
                                <Button Tag="{Binding}" Click="ProductCard_Click" Padding="0" Margin="0,0,10,10" BorderThickness="0" Background="Transparent">
                                    <StackPanel Background="{Binding CardBackground}" Width="240" Margin="0,0,0,10">
                                        <Image Source="{Binding ImagePath}" Height="120" Stretch="Uniform"/>
                                        <TextBlock Text="{Binding CategoryName}" Foreground="#52635F"/>
                                        <TextBlock Text="{Binding Name}" FontWeight="Bold" TextWrapping="Wrap"/>
                                        <TextBlock Text="{Binding ManufacturerText}" TextWrapping="Wrap"/>
                                        <TextBlock Text="{Binding CompositionText}" TextWrapping="Wrap" Foreground="#52635F"/>
                                        <TextBlock Text="{Binding PriceText}" FontWeight="Bold" Foreground="#397E7C"/>
                                        <TextBlock Text="25% скидка" Visibility="{Binding DiscountVisibility}" Foreground="#397E7C"/>
                                        <TextBlock Text="{Binding StockText}" FontWeight="Bold">
                                            <TextBlock.Style>
                                                <Style TargetType="TextBlock">
                                                    <Style.Triggers>
                                                        <DataTrigger Binding="{Binding IsLowStock}" Value="True">
                                                            <Setter Property="Background" Value="#FFFF8080"/>
                                                        </DataTrigger>
                                                    </Style.Triggers>
                                                </Style>
                                            </TextBlock.Style>
                                        </TextBlock>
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
                        <TextBlock x:Name="CartCountText" Text="Корзина пуста" Foreground="#52635F" Margin="0,0,0,8"/>
                    </StackPanel>
                    <StackPanel DockPanel.Dock="Bottom">
                        <DockPanel Margin="0,8">
                            <TextBlock Text="Итого" FontWeight="Bold"/>
                            <TextBlock x:Name="CartTotalText" Text="0,00 ₽" FontWeight="Bold" HorizontalAlignment="Right"/>
                        </DockPanel>
                        <Button Content="Подтвердить заказ" Click="CheckoutButton_Click" Background="{StaticResource AccentBrush}" Foreground="White" FontWeight="Bold"/>
                        <Button Content="Очистить заказ" Click="ClearCartButton_Click" Margin="0,5,0,0"/>
                    </StackPanel>
                    <ListBox x:Name="CartList" DisplayMemberPath="DisplayText"/>
                </DockPanel>
            </Border>
        </Grid>

        <TextBlock Grid.Row="3" Text="Каталог обновляется автоматически после каждой операции с базой данных." Foreground="#52635F" Margin="0,8,0,0"/>
    </Grid>
</Window>
```

### `MainWindow.xaml.cs`

```csharp
using System.Collections.ObjectModel;
using System.Windows;
using System.Windows.Controls;
using Microsoft.EntityFrameworkCore;
using ChudoObuv.Models;

namespace ChudoObuv;

/// <summary>Главное окно каталога, поисковых фильтров и текущего заказа.</summary>
public partial class MainWindow : Window
{
    private readonly ObservableCollection<ProductCard> _visibleProducts = [];
    private readonly ObservableCollection<CartLine> _cart = [];
    private User? _currentUser;
    private bool _isLoading;

    public MainWindow()
    {
        InitializeComponent();
        LogoImage.Source = new System.Windows.Media.Imaging.BitmapImage(
            new Uri("pack://application:,,,/Images/logo.png"));
        ProductsList.ItemsSource = _visibleProducts;
        CartList.ItemsSource = _cart;
    }

    /// <summary>При старте выполняет вход и загружает каталог.</summary>
    private void Window_Loaded(object sender, RoutedEventArgs e)
    {
        if (Login()) ReloadCatalog();
        else Close();
    }

    /// <summary>Вход без пароля, как предписано КИМ 2027.</summary>
    private bool Login()
    {
        LoginWindow loginWindow = new() { Owner = this };
        if (loginWindow.ShowDialog() != true || loginWindow.AuthenticatedUser is null)
        {
            return false;
        }
        _currentUser = loginWindow.AuthenticatedUser;
        UserNameText.Text = _currentUser.FullName;
        RoleText.Text = _currentUser.Role.Name;
        OrdersButton.Visibility = IsManagerOrAdmin(_currentUser.Role.Name)
            ? Visibility.Visible
            : Visibility.Collapsed;
        return true;
    }

    /// <summary>Определяет доступ к операциями управления заказами по названию роли.</summary>
    private static bool IsManagerOrAdmin(string roleName) =>
        roleName.Contains("менедж", StringComparison.OrdinalIgnoreCase) ||
        roleName.Contains("админист", StringComparison.OrdinalIgnoreCase);

    /// <summary>Повторно запрашивает пользователя, не теряя состояние каталога.</summary>
    private void SwitchUserButton_Click(object sender, RoutedEventArgs e)
    {
        if (Login())
        {
            ApplyFilters();
        }
    }

    /// <summary>Загружает каталог и вычисляет скидки по заказам предыдущего календарного месяца.</summary>
    private void ReloadCatalog()
    {
        _isLoading = true;
        try
        {
            using ChudoContext db = new();
            List<Product> products = db.Products.AsNoTracking()
                .Include(product => product.Category)
                .Include(product => product.Manufacture)
                .Include(product => product.StockItems).ThenInclude(stock => stock.Size)
                .OrderBy(product => product.Name)
                .ToList();

            DateTime monthStart = new(DateTime.Today.Year, DateTime.Today.Month, 1);
            DateTime previousMonthStart = monthStart.AddMonths(-1);
            HashSet<int> productsSoldPreviousMonth = db.OrderItems.AsNoTracking()
                .Where(item => item.Order.OrderDate >= previousMonthStart && item.Order.OrderDate < monthStart)
                .Select(item => item.StockItem.ProductId)
                .Distinct()
                .ToHashSet();

            _visibleProducts.Clear();
            foreach (Product product in products)
            {
                _visibleProducts.Add(new ProductCard(product, !productsSoldPreviousMonth.Contains(product.Id)));
            }
            CategoryBox.ItemsSource = new[] { new CategoryOption(0, "Все категории") }
                .Concat(db.Categories.AsNoTracking().OrderBy(category => category.Name)
                    .Select(category => new CategoryOption(category.Id, category.Name)).ToList())
                .ToList();
            CategoryBox.DisplayMemberPath = nameof(CategoryOption.Name);
            CategoryBox.SelectedValuePath = nameof(CategoryOption.Id);
            CategoryBox.SelectedValue = 0;
        }
        catch (Exception exception)
        {
            ShowError("Не удалось загрузить каталог. Проверьте SQL Server и соединение с базой ChudoObuv.", exception);
        }
        finally
        {
            _isLoading = false;
        }
        ApplyFilters();
    }

    /// <summary>Совместно применяет поиск, категорию и порядок сортировки в реальном времени.</summary>
    private void ApplyFilters()
    {
        if (_isLoading || SearchBox is null || CategoryBox is null || SortBox is null || ProductsList is null)
        {
            return;
        }
        IEnumerable<ProductCard> result = _visibleProducts;
        string query = SearchBox.Text.Trim();
        if (query.Length > 0)
            result = result.Where(card => card.Product.Name.Contains(query, StringComparison.CurrentCultureIgnoreCase) ||
                                          (card.Product.Description ?? "").Contains(query, StringComparison.CurrentCultureIgnoreCase));

        if (CategoryBox.SelectedValue is int categoryId && categoryId != 0)
            result = result.Where(card => card.Product.CategoryId == categoryId);

        result = SortBox.SelectedIndex switch
        {
            1 => result.OrderBy(card => card.PriceWithDiscount),
            2 => result.OrderByDescending(card => card.PriceWithDiscount),
            _ => result
        };
        ProductsList.ItemsSource = result.ToList();
        CatalogStatusText.Text = $"Найдено товаров: {ProductsList.Items.Count}. «Много» — больше 5 пар; «мало» — 5 или меньше. Красным отмечен остаток до 3 пар.";
    }

    private void Filters_Changed(object sender, SelectionChangedEventArgs e) => ApplyFilters();
    private void SearchBox_TextChanged(object sender, TextChangedEventArgs e) => ApplyFilters();

    /// <summary>Открывает карточку товара по нажатию на его карточку в каталоге.</summary>
    private void ProductCard_Click(object sender, RoutedEventArgs e)
    {
        if (sender is not Button { Tag: ProductCard card })
        {
            return;
        }
        ProductWindow productWindow = new(card.Product, card.HasDiscount) { Owner = this };
        if (productWindow.ShowDialog() == true && productWindow.SelectedStock is StockItem stock)
            AddToCart(stock, productWindow.SelectedQuantity, productWindow.SelectedUnitPrice);
    }

    /// <summary>Добавляет размер в корзину только в пределах текущего доступного остатка.</summary>
    private void AddToCart(StockItem stock, int quantity, decimal unitPrice)
    {
        CartLine? existing = _cart.FirstOrDefault(line => line.StockItemId == stock.Id);
        int totalQuantity = quantity + (existing?.Quantity ?? 0);
        if (totalQuantity > stock.Quantity)
        {
            MessageBox.Show($"Доступно только {stock.Quantity} пар выбранного размера. В корзине уже {existing?.Quantity ?? 0}.",
                "Недостаточный остаток", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
        if (existing is null) _cart.Add(new CartLine(stock, quantity, unitPrice));
        else existing.Quantity = totalQuantity;
        RefreshCart();
    }

    /// <summary>Пересчитывает количество строк и общую стоимость корзины.</summary>
    private void RefreshCart()
    {
        CartList.Items.Refresh();
        int pairs = _cart.Sum(line => line.Quantity);
        CartCountText.Text = _cart.Count == 0 ? "Корзина пуста" : $"{_cart.Count} позиций · {pairs} пар";
        CartTotalText.Text = $"{_cart.Sum(line => line.Quantity * line.UnitPrice):N2} ₽";
    }

    /// <summary>Очищает корзину после подтверждения пользователя.</summary>
    private void ClearCartButton_Click(object sender, RoutedEventArgs e)
    {
        if (_cart.Count > 0 && MessageBox.Show("Удалить все товары из текущего заказа?", "Очистка заказа",
                MessageBoxButton.YesNo, MessageBoxImage.Question) == MessageBoxResult.Yes)
        {
            _cart.Clear();
            RefreshCart();
        }
    }

    /// <summary>Создаёт заказ, строки и списывает остаток атомарно в одной транзакции.</summary>
    private void CheckoutButton_Click(object sender, RoutedEventArgs e)
    {
        if (_cart.Count == 0)
        {
            MessageBox.Show("Добавьте товар в заказ перед подтверждением.", "Пустой заказ", MessageBoxButton.OK, MessageBoxImage.Information);
            return;
        }
        if (_currentUser is null)
        {
            MessageBox.Show("Сначала войдите по логину пользователя.", "Требуется вход", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
        decimal total = _cart.Sum(line => line.Quantity * line.UnitPrice);
        if (MessageBox.Show($"Подтвердить заказ на сумму {total:N2} ₽? После подтверждения остатки будут списаны.",
                "Подтверждение заказа", MessageBoxButton.YesNo, MessageBoxImage.Warning) != MessageBoxResult.Yes)
        {
            return;
        }

        try
        {
            using ChudoContext db = new();
            using var transaction = db.Database.BeginTransaction();
            foreach (CartLine line in _cart)
            {
                StockItem stock = db.StockItems.Single(item => item.Id == line.StockItemId);
                if (stock.Quantity < line.Quantity)
                {
                    throw new InvalidOperationException($"Остаток товара «{line.ProductName}», размер {line.SizeValue}, изменился. Корзина не сохранена; обновите её и повторите заказ.");
                }
            }

            Order order = new() { OrderDate = DateTime.Now, UserId = _currentUser.Id };
            db.Orders.Add(order);
            db.SaveChanges();
            foreach (CartLine line in _cart)
            {
                StockItem stock = db.StockItems.Single(item => item.Id == line.StockItemId);
                stock.Quantity -= line.Quantity;
                db.OrderItems.Add(new OrderItem { OrderId = order.Id, StockItemId = stock.Id, Quantity = line.Quantity });
            }
            db.SaveChanges();
            transaction.Commit();

            _cart.Clear();
            RefreshCart();
            ReloadCatalog();
            MessageBox.Show($"Заказ №{order.Id} сохранён. Каталог обновлён.", "Заказ оформлен", MessageBoxButton.OK, MessageBoxImage.Information);
        }
        catch (Exception exception)
        {
            ShowError("Заказ не сохранён; транзакция отменена.", exception);
        }
    }

    /// <summary>Показывает заказы сотрудникам и обновляет список после возврата из окна.</summary>
    private void OrdersButton_Click(object sender, RoutedEventArgs e)
    {
        if (_currentUser is null || !IsManagerOrAdmin(_currentUser.Role.Name))
        {
            MessageBox.Show("У вашей роли нет доступа к управлению заказами.", "Доступ запрещён", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
        OrdersWindow ordersWindow = new() { Owner = this };
        ordersWindow.ShowDialog();
        ReloadCatalog();
    }

    private static void ShowError(string message, Exception exception) =>
        MessageBox.Show($"{message}\n\nПодробности: {exception.Message}", "Ошибка", MessageBoxButton.OK, MessageBoxImage.Error);

    private sealed record CategoryOption(int Id, string Name);

    /// <summary>Модель представления карточки с расчётными значениями каталога.</summary>
    private sealed class ProductCard
    {
        public Product Product { get; }
        public bool HasDiscount { get; }
        public string Name => Product.Name;
        public string CategoryName => Product.Category.Name;
        public string ManufacturerText => $"Производитель: {Product.Manufacture.Name}";
        public string CompositionText => $"Состав: {Product.Composition ?? "не указан"}";
        public decimal PriceWithDiscount => HasDiscount ? Product.Price * 0.75m : Product.Price;
        public string PriceText => $"{PriceWithDiscount:N2} ₽";
        public Visibility DiscountVisibility => HasDiscount ? Visibility.Visible : Visibility.Collapsed;
        public int TotalStock => Product.StockItems.Sum(stock => stock.Quantity);
        public string StockLabel => TotalStock > 5 ? "Много" : "Мало";
        public string StockText => $"Наличие: {StockLabel} · {TotalStock} пар";
        public bool IsLowStock => TotalStock <= 3;
        public string ImagePath => $"/Images/{(string.IsNullOrWhiteSpace(Product.Image) ? "picture.png" : Product.Image)}";
        public ProductCard(Product product, bool hasDiscount)
        {
            Product = product;
            HasDiscount = hasDiscount;
        }
    }

    /// <summary>Строка заказа в памяти до подтверждения.</summary>
    private sealed class CartLine
    {
        public int StockItemId { get; }
        public string ProductName { get; }
        public decimal SizeValue { get; }
        public decimal UnitPrice { get; }
        public int Quantity { get; set; }
        public string DisplayText => $"{ProductName} · {SizeValue} размер · {Quantity} пар · {Quantity * UnitPrice:N2} ₽";
        public CartLine(StockItem stock, int quantity, decimal unitPrice)
        {
            StockItemId = stock.Id;
            ProductName = stock.Product.Name;
            SizeValue = stock.Size.Value;
            UnitPrice = unitPrice;
            Quantity = quantity;
        }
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
            <TextBlock x:Name="NameText" FontSize="23" FontWeight="Bold" TextWrapping="Wrap"/>
            <TextBlock x:Name="CategoryText" Foreground="#52635F" Margin="0,5"/>
            <TextBlock x:Name="ManufacturerText" FontWeight="Bold"/>
            <TextBlock x:Name="PriceText" FontSize="20" Foreground="#397E7C" FontWeight="Bold" Margin="0,9"/>
            <ScrollViewer Height="270" VerticalScrollBarVisibility="Auto">
                <StackPanel>
                    <TextBlock Text="Описание" FontWeight="Bold"/>
                    <TextBlock x:Name="DescriptionText" TextWrapping="Wrap" Margin="0,3,0,10"/>
                    <TextBlock Text="Состав" FontWeight="Bold"/>
                    <TextBlock x:Name="CompositionText" TextWrapping="Wrap" Margin="0,3,0,10"/>
                    <TextBlock Text="Выберите размер" FontWeight="Bold"/>
                    <ComboBox x:Name="StockBox" DisplayMemberPath="Text" Margin="0,5,0,10"/>
                    <TextBlock Text="Количество пар" FontWeight="Bold"/>
                    <TextBox x:Name="QuantityBox" Text="1" Width="100" HorizontalAlignment="Left" Margin="0,5"/>
                </StackPanel>
            </ScrollViewer>
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,8,0,0">
                <Button Content="Назад" Click="Back_Click"/>
                <Button x:Name="AddButton" Content="Добавить в заказ" Click="Add_Click" Background="#70B2AF" Foreground="White" FontWeight="Bold"/>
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
    private readonly Product _product;
    private readonly bool _hasDiscount;
    private decimal UnitPrice => _product.Price * (_hasDiscount ? 0.75m : 1m);

    public StockItem? SelectedStock { get; private set; }
    public int SelectedQuantity { get; private set; }
    public decimal SelectedUnitPrice { get; private set; }

    public ProductWindow(Product product, bool hasDiscount)
    {
        InitializeComponent();
        _product = product;
        _hasDiscount = hasDiscount;
        NameText.Text = product.Name;
        CategoryText.Text = product.Category.Name;
        ManufacturerText.Text = product.Manufacture.Name;
        DescriptionText.Text = product.Description ?? "Описание отсутствует.";
        CompositionText.Text = product.Composition ?? "Состав не указан.";
        PriceText.Text = $"Цена: {UnitPrice:N2} ₽";
        string image = string.IsNullOrWhiteSpace(product.Image) ? "picture.png" : product.Image;
        ProductImage.Source = new BitmapImage(new Uri($"pack://application:,,,/Images/{image}"));
        StockBox.ItemsSource = product.StockItems.Where(stock => stock.Quantity > 0).OrderBy(stock => stock.Size.Value)
            .Select(stock => new StockItemChoice(stock, $"{stock.Size.Value} · доступно {stock.Quantity}")).ToList();
        if (StockBox.Items.Count > 0) StockBox.SelectedIndex = 0;
        else AddButton.IsEnabled = false;
    }

    /// <summary>Проверяет ввод и возвращает выбранную складскую позицию каталогу.</summary>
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
        SelectedUnitPrice = UnitPrice;
        DialogResult = true;
    }

    private void Back_Click(object sender, RoutedEventArgs e) => Close();

    private sealed record StockItemChoice(StockItem Stock, string Text);
}
```

### `OrdersWindow.xaml`

```xml
<Window x:Class="ChudoObuv.OrdersWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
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
            <Button Content="Состав заказа" Click="Details_Click"/>
            <Button Content="Закрыть" IsCancel="True"/>
        </StackPanel>
    </Grid>
</Window>
```

### `OrdersWindow.xaml.cs`

```csharp
using System.Collections.ObjectModel;
using System.Windows;
using ChudoObuv.Models;
using Microsoft.EntityFrameworkCore;

namespace ChudoObuv;

/// <summary>Простой список заказов и просмотр их состава для сотрудника.</summary>
public partial class OrdersWindow : Window
{
    private readonly ObservableCollection<OrderRow> _orders = [];

    public OrdersWindow()
    {
        InitializeComponent();
        OrdersGrid.ItemsSource = _orders;
        LoadOrders();
    }

    /// <summary>Читает заказы, клиентов и строки из базы.</summary>
    private void LoadOrders()
    {
        try
        {
            using ChudoContext db = new();
            List<Order> orders = db.Orders.AsNoTracking()
                .Include(order => order.User)
                .Include(order => order.OrderItems)
                    .ThenInclude(item => item.StockItem)
                    .ThenInclude(stock => stock.Product)
                .OrderByDescending(order => order.OrderDate)
                .ToList();

            _orders.Clear();
            foreach (Order order in orders)
            {
                decimal total = order.OrderItems.Sum(item => item.Quantity * item.StockItem.Product.Price);
                _orders.Add(new OrderRow(order.Id, order.OrderDate, order.User.FullName, order.OrderItems.Count, total));
            }
        }
        catch (Exception exception)
        {
            MessageBox.Show($"Не удалось загрузить заказы.\n{exception.Message}",
                "Ошибка базы данных", MessageBoxButton.OK, MessageBoxImage.Error);
        }
    }

    /// <summary>Показывает позиции выбранного заказа в простом информационном окне.</summary>
    private void Details_Click(object sender, RoutedEventArgs e)
    {
        if (OrdersGrid.SelectedItem is not OrderRow order)
        {
            MessageBox.Show("Выберите заказ в списке.", "Заказ не выбран",
                MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }

        try
        {
            using ChudoContext db = new();
            List<OrderItem> items = db.OrderItems.AsNoTracking()
                .Include(item => item.StockItem)
                    .ThenInclude(stock => stock.Product)
                    .ThenInclude(product => product.Manufacture)
                .Include(item => item.StockItem)
                    .ThenInclude(stock => stock.Size)
                .Where(item => item.OrderId == order.Id)
                .ToList();

            string text = items.Count == 0
                ? "В заказе пока нет товаров."
                : string.Join(Environment.NewLine, items.Select(item =>
                    $"{item.StockItem.Product.Name} — {item.StockItem.Product.Manufacture.Name}, " +
                    $"размер {item.StockItem.Size.Value}, {item.Quantity} пар, " +
                    $"{item.StockItem.Product.Price:N2} ₽ за пару"));

            MessageBox.Show($"Заказ №{order.Id}\nКлиент: {order.CustomerName}\nДата: {order.OrderDate:g}\n\n{text}\n\nИтого: {order.Total:N2} ₽",
                "Состав заказа", MessageBoxButton.OK, MessageBoxImage.Information);
        }
        catch (Exception exception)
        {
            MessageBox.Show($"Не удалось прочитать состав заказа.\n{exception.Message}",
                "Ошибка базы данных", MessageBoxButton.OK, MessageBoxImage.Error);
        }
    }

    private sealed record OrderRow(int Id, DateTime OrderDate, string CustomerName, int ItemCount, decimal Total);
}
```

### `Window1.xaml`

```xml
<Window x:Class="ChudoОбувь.УчебныйПрототип.Window1"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:ChudoОбувь.УчебныйПрототип"
        mc:Ignorable="d"
        Title="ChudoObuv" Height="260" Width="260"
        WindowStartupLocation="CenterOwner"
        FontFamily="Calibri" ResizeMode="NoResize">
    <Grid Margin="25">
        <Grid.RowDefinitions>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="*"/>
        </Grid.RowDefinitions>
        <TextBlock FontSize="24" Text="Vhjod v Sistemu" FontWeight="Bold" Margin="0,0,0,18" />
        <TextBlock Grid.Row="1" Text="Kjuby bp cgbcrf gjkmpjdfntktq" />
        <TextBox x:Name="Logininput" Grid.Row="2" Margin="0,24,0,12" Padding="8"/>
        <TextBlock x:Name="Hind" Foreground="#FF444444" TextWrapping="Wrap" />
        <StackPanel Grid.Row="3" Orientation="Horizontal" HorizontalAlignment="Right" VerticalAlignment="Bottom">
            <Button Content="Cancel " IsCancel="True" Margin="0,0,8,0" Padding="12,7" />
            <Button Content="Войти" IsDefault="True" Padding="16,7" Background="#397E7C" Foreground="White"/>
        </StackPanel>
    </Grid>
</Window>
```

### `Window1.xaml.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Shapes;

namespace ChudoОбувь.УчебныйПрототип
{
    /// <summary>
    /// Логика взаимодействия для Window1.xaml
    /// </summary>
    public partial class Window1 : Window
    {
        public Window1()
        {
            InitializeComponent();
        }
    }
}
```