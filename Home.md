Welcome to the SKitLs.Data.Core wiki!

# Quick Start

* Banks - Банки данных, хранят сущности данных. Коллекция данных с автоматическими чтением/сохранением при инициализации. События обновления данных.
* Core - Общие сущности / Менеджер, Id-оболочка, базовый абстрактный класс модели.
* IdGenerator - генераторы id для разных целевых типов
* IO - Сокращения для ввода/вывода (EfDb, Excel, JSON, todo:XML)
* View - Способы представления данных / витрины + фильтры и маски поверх исходной коллекции

## Init Data

```C#
DataManager = new DataManager();
DbContext = new App_DbContext();

var fooBank = new DataBank<long, FooModelDso>(new DbReader<FooModelDso>(DbContext), new DbWriter<FooModelDso, long>(DbContext), "Название", "Описание")
{
    IdGenerator = new ConstantLongIdGen(DefaultLongId = -1),
    NewInstanceGenerator = () => new FooModelDso(),
};
DataManager.Add(fooBank);
await DataManager.InitializeAsync(); // DataManager.Initialize();
```

```C#
var bank = DataHelper.DataManager.ResolveBank<long, FooModelDso>();
bank.AddNSave(data);
bank.DropNSave(e.Argument);

// New Object
Bank.BuildNewObject()
```

## Explorable
```C#
public ExplorableEnum<object> Explorable { get; set; }

// ...

Explorable = new ExplorableEnum<object>(Bank.GetReadonlyObjects);
foreach (var f in DataPresentHeader.GetFilters())
{
    Explorable.AddFilter(f);
}
Explorable.FiltersChanged += (s, e) =>
{
    OnPropertyChanged(nameof(SubjectsDisplay));
    OnPropertyChanged(nameof(DataVisible));
};

Bank.OnBankDataUpdated += (c) =>
{
    Explorable.SourceObsolete();
    OnPropertyChanged(nameof(SubjectsDisplay));
    OnPropertyChanged(nameof(DataVisible));
};
```

```C#
private IDataFilter NameOrdering = new PropOrder(nameof(FooModelDso.Name), typeof(FooModelDso));
public IEnumerable<IDataFilter> GetFilters()
{
    return [NameOrdering];
}
```

# ENG

SKitLs.Data.Core is a comprehensive C# library designed for seamless data management. It introduces data banks, specialized classes for encapsulating large volumes of data, which are all managed under a single access point called the DataManager. The library ensures the uniqueness of data entries through automatic ID assignment and supports automatic data reading and writing using the Reader/Writer classes. Additionally, DataManager enables automatic notifications via events when data is modified, allowing subscribed methods to respond promptly to changes.

Features:

    Automatic ID Assignment: Ensures unique identifiers for data entries.
    Data Uniqueness: Maintains the uniqueness of data across data banks.
    Automatic Persistence: Automatically reads and saves data when changes occur using Reader/Writer classes.
    Event Notification System: Notifies subscribed methods of data changes in real-time.

Usage Scenarios:

    Ideal for applications requiring robust data management solutions.
    Perfect for systems where automatic data persistence and event-driven updates are crucial.
    Suitable for developers looking to simplify data handling in their applications.