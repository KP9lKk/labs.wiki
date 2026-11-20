# Лабораторная работа: Работа со списками (ItemsControl и привязка данных)

**Цель работы:** Научиться выводить коллекции однотипных данных в интерфейсе Avalonia UI без ручного дублирования разметки. Освоить связку «модель → коллекция → шаблон элемента»: понять, как работает `ItemsSource`, чем `ItemsControl` отличается от `ListBox`, зачем нужны `DataTemplate`, `ObservableCollection` и `INotifyPropertyChanged`. В качестве шаблона элемента списка используется уже сверстанная карточка покемона из первой лабораторной работы.
---
Данные берутся из макета Pokedex (Figma): карточка Мью (#151) с типом `psychic`, описанием и тремя уязвимостями. Все эти значения мы «вытащим» из разметки в свойства модели и будем подставлять через `Binding`.
---

### Техническое задание и ограничения

1. **Разделение данных и разметки (MVVM):** В XAML не должно оставаться «зашитых» строк вроде `"MEW"`, `"#151"`, `"psychic"`. Все значения передаются через `{Binding ...}` из модели.
2. **Одна карточка — один элемент шаблона:** Разметка карточки переносится в `<DataTemplate>` без изменений. Дублировать её вручную для каждого покемона запрещено — количество элементов определяется длиной коллекции.
3. **Коллекция, а не массив:** Источник данных должен быть `ObservableCollection<Pokemon>` — чтобы при добавлении/удалении элементов список в UI обновлялся автоматически.
4. **Прокрутка:** Список карточек должен прокручиваться — оберните его в `ScrollViewer` (или используйте `ListBox`, который прокручивается «из коробки»).

---

### Справочник компонентов и примеры кода

#### 1. ItemsControl и ItemsSource (базовый список)

`ItemsControl` — самый простой контейнер для вывода коллекции. Он принимает коллекцию через свойство `ItemsSource` и для каждого элемента создаёт экземпляр `ItemTemplate`. По умолчанию, если шаблон не задан, элемент выводится через `ToString()` — почти всегда это не то, что нужно.

*Пример минимального списка:*
```xml
<ItemsControl ItemsSource="{Binding PokemonList}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <!-- Здесь описывается ОДИН элемент списка -->
            <TextBlock Text="{Binding Name}" />
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

`ListBox` отличается от `ItemsControl` тем, что добавляет **выделение** и событие `SelectionChanged`. Для прокрутки карточек обычно берут именно `ListBox` — он умеет скроллиться сам.

```xml
<ListBox ItemsSource="{Binding PokemonList}"
         SelectedItem="{Binding SelectedPokemon}">
    <ListBox.ItemTemplate>
        <DataTemplate>
            <TextBlock Text="{Binding Name}" />
        </DataTemplate>
    </ListBox.ItemTemplate>
</ListBox>
```

#### 2. DataTemplate (шаблон элемента)

`DataTemplate` описывает, как выглядит **одна** запись коллекции. Внутри шаблона доступен текущий элемент — его свойства читаются через `{Binding ИмяСвойства}`. Для компилируемых привязок (Avalonia включает их по умолчанию) указывается тип данных:

```xml
<DataTemplate DataType="models:Pokemon">
    <Border Background="White" CornerRadius="24" Padding="20">
        <TextBlock Text="{Binding Name}" FontSize="20" FontWeight="Bold"/>
    </Border>
</DataTemplate>
```

> **Важно:** тип в `DataType` должен быть виден в XAML. Добавьте в корневой элемент окна пространство имён:
> ```xml
> xmlns:models="using:PokedexApp.Models"
> ```

#### 3. ObservableCollection и INotifyPropertyChanged (модель «живых» данных)

Обычный `List<T>` не сообщает интерфейсу об изменениях. `ObservableCollection<T>` генерирует событие `CollectionChanged` — UI сам добавляет/удаляет элементы. А `INotifyPropertyChanged` нужен, чтобы при изменении **свойства** внутри элемента (например, `Name`) интерфейс перерисовал привязку.

*Пример модели:*
```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace PokedexApp.Models;

public class Pokemon : INotifyPropertyChanged
{
    private string _name = "";
    public string Name
    {
        get => _name;
        set { _name = value; OnPropertyChanged(); }
    }

    public string Number { get; set; } = "";
    public string Type { get; set; } = "";
    public string Description { get; set; } = "";
    public string ImagePath { get; set; } = "";
    public List<string> Weaknesses { get; set; } = new();

    public event PropertyChangedEventHandler? PropertyChanged;

    protected void OnPropertyChanged([CallerMemberName] string? prop = null)
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(prop));
}
```

#### 4. ViewModel и DataContext (источник данных для окна)

`DataContext` — это объект, к которому применяются все `{Binding}` в XAML. Проще всего задать его в конструкторе окна:

```csharp
using Avalonia.Controls;
using System.Collections.ObjectModel;
using PokedexApp.Models;

namespace PokedexApp;

public partial class MainWindow : Window
{
    public ObservableCollection<Pokemon> PokemonList { get; } = new()
    {
        new Pokemon
        {
            Name = "MEW",
            Number = "#151",
            Type = "psychic",
            Description = "When viewed through a microscope, this Pokémon's short, fine, delicate hair can be seen.",
            ImagePath = "/Assets/mew.png",
            Weaknesses = new() { "bug", "ghost", "dark" }
        },
        new Pokemon
        {
            Name = "PIKACHU",
            Number = "#025",
            Type = "electric",
            Description = "Pikachu that can generate powerful electricity have cheek sacs that are extra soft and super stretchy.",
            ImagePath = "/Assets/pikachu.png",
            Weaknesses = new() { "ground" }
        }
    };

    public MainWindow()
    {
        InitializeComponent();
        DataContext = this;
    }
}
```

> Если у вас принято держать VM в отдельном классе, вынесите `PokemonList` в `MainWindowViewModel` и создайте его: `DataContext = new MainWindowViewModel();`.

#### 5. ScrollViewer (прокрутка списка)

`ItemsControl` сам по себе не прокручивается. Чтобы карточки не «уезжали» за границы окна при большом количестве, оборачиваем:

```xml
<ScrollViewer VerticalScrollBarVisibility="Auto">
    <ItemsControl ItemsSource="{Binding PokemonList}" ... />
</ScrollViewer>
```

`ListBox` уже содержит `ScrollViewer` внутри — для него обёртка не нужна.

---

### Шаги выполнения

#### Шаг 1. Создайте папки и модель

1. В проекте создайте папку `Models` (Add → New Folder).
2. Добавьте класс `Pokemon.cs` с кодом из примера 3.
3. Аналогично создайте папку `ViewModels` (если хотите вынести VM отдельно) — необязательно.

#### Шаг 2. Наполните коллекцию данными из карточки

Значения всех свойств возьмите **из первой лабораторной**:
- `Name` — `MEW`, `Number` — `#151`;
- `Type` — `psychic`;
- `Description` — текст из макета;
- `Weaknesses` — три строки: `bug`, `ghost`, `dark`;
- `ImagePath` — путь к изображению Мью, например `avares://ИмяПроекта/Assets/mew.png`.

Для проверки списка добавьте второй экземпляр `Pokemon` (любой другой покемон) — чтобы увидеть, что шаблон один, а карточек несколько.

#### Шаг 3. Перенесите карточку из лабы 1 в DataTemplate

Откройте XAML первой лабораторной. Возьмите корневой `Border` карточки (тот, что с розовой подложкой и круглым `Ellipse`) и вставьте его целиком внутрь `<DataTemplate>`. Замените «жёсткие» значения на привязки:

| Было (литерал) | Стало (привязка) |
|---|---|
| `Text="MEW"` | `Text="{Binding Name}"` |
| `Text="#151"` | `Text="{Binding Number}"` |
| `Text="psychic"` | `Text="{Binding Type}"` |
| Текст описания | `Text="{Binding Description}"` |
| `Source="avares://.../mew.png"` | `Source="{Binding ImagePath}"` |

Разметку бейджей уязвимостей **пока оставьте статичной** — динамический вывод `Weaknesses` будет в заданиях.

#### Шаг 4. Подключите ItemsControl

Оберните карточку в контейнер списка. Итоговая структура окна:

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:models="using:PokedexApp.Models"
        x:Class="PokedexApp.MainWindow"
        Title="Pokedex">
    <ScrollViewer VerticalScrollBarVisibility="Auto" Padding="20">
        <ItemsControl ItemsSource="{Binding PokemonList}">
            <ItemsControl.ItemTemplate>
                <DataTemplate DataType="models:Pokemon">
                    <!-- Сюда вставляем карточку из лабы 1 с привязками -->
                    <Border ...> ... </Border>
                </DataTemplate>
            </ItemsControl.ItemTemplate>
        </ItemsControl>
    </ScrollViewer>
</Window>
```

Между карточками для отступов удобно задать `Margin` у корневого `Border` шаблона (например, `Margin="0,0,0,16"`).

#### Шаг 5. Соберите и проверьте

1. **Build → Rebuild Solution**.
2. Запустите проект. В окне должны появиться **две** карточки: Мью и второй покемон.
3. Убедитесь, что прокрутка работает (сожмите окно по высоте).

---

### Возможные проблемы и их решение

- **Пустой список / карточки не отображаются.** В 90% случаев — не задан `DataContext`. Проверьте, что в конструкторе окна есть `DataContext = this;` (или `= new MainWindowViewModel();`), и что имя свойства в `ItemsSource="{Binding PokemonList}"` совпадает с публичным свойством.
- **В карточках пустые поля.** Привязка не находит свойство. Проверьте регистр: `{Binding name}` и `Name` — разные имена. Убедитесь, что `DataType="models:Pokemon"` указывает на правильный namespace модели.
- **Ошибка компиляции привязок (AVLN).** Компилируемые привязки проверяются на этапе сборки. Если пишет «unable to resolve property» — свойство должно быть `public`, а namespace в `xmlns:models` — совпадать с `namespace` в `Pokemon.cs`.
- **Изображение не видно.** Путь в `ImagePath` должен быть либо `avares://ИмяПроекта/Assets/...`, либо `/Assets/...` — как в лабе 1. Не забудьте `<AvaloniaResource Include="Assets\**" />` в `.csproj`.
- **Карточки «наезжают» друг на друга / нет прокрутки.** У `ItemsControl` нет встроенного скролла — оберните в `ScrollViewer` (см. п. 5 справочника) или замените `ItemsControl` на `ListBox`.
- **`ObservableCollection` не обновляет UI при добавлении элемента.** Проверьте, что вы добавляете именно в ту коллекцию, что привязана к `ItemsSource` (а не в новый `List`), и что свойство `PokemonList` — не `null`.

---

### Задания для самостоятельного выполнения

#### Задание 1: Динамические уязвимости (Weaknesses) внутри карточки
Замените три статичных бейджа уязвимостей на `ItemsControl`, привязанный к `Weaknesses` текущего покемона:
- `<ItemsControl ItemsSource="{Binding Weaknesses}">`;
- `ItemTemplate` — тот же `Border` с `CornerRadius`, что и в лабе 1 (бейдж);
- оберните `ItemsControl` в `StackPanel Orientation="Horizontal"` (или задайте `ItemsPanel` горизонтально), чтобы бейджи шли в ряд.

Проверьте: у Мью должно отобразиться три бейджа, у второго покемона — столько, сколько указано в его `Weaknesses`.

#### Задание 2: Выбор покемона через ListBox
Замените `ItemsControl` на `ListBox`. Добавьте в VM свойство `SelectedPokemon` (`Pokemon?`) и привяжите к нему `SelectedItem`. Справа от списка выведите панель с деталями выбранного покемона (например, крупное изображение и описание), привязанную к `SelectedPokemon`. При клике по карточке детали должны обновляться.

#### Задание 3: Кнопка «Добавить»
Добавьте в окно `Button` с обработчиком команды (`Command="{Binding AddPokemonCommand}"`) или через `Click` в code-behind. По нажатию в `PokemonList` должен добавляться новый элемент (можно копию Мью с другим именем). Убедитесь, что карточка появляется в списке **без перезапуска** — благодаря `ObservableCollection`.

#### Задание 4: Разные типы — разные цвета бейджа
Сделайте так, чтобы цвет фона бейджа типа (`psychic`, `electric`, ...) зависел от значения `Type`. Варианты:
- **Простой:** свойство `TypeColor` в модели, возвращающее `IBrush` через `switch`;
- **Правильный:** `IValueConverter`, который принимает строку и возвращает нужный `SolidColorBrush`, и привязка `Background="{Binding Type, Converter={StaticResource TypeToBrushConverter}}"`.

Добейтесь, чтобы у psychic бейдж был розовым (`#E863A1`), у electric — жёлтым.