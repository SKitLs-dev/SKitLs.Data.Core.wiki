# Overview

The SKitLs.Data.Core library is designed to facilitate seamless data management in C# applications. It introduces a structured approach to handling data through the use of data banks and a centralized data manager. This guide will walk you through the setup and usage of the library, including customization options and practical examples.

# Contents
- [Key Concepts](#Key-Concepts)
- [Setting Up the Data Manager](#Setting-Up-the-Data-Manager)
  - [Define Data Models](#Define-Your-Data-Models)
  - [Initialize the Data Manager](#Initialize-the-Data-Manager)
- [Using the Data Manager](#Using-the-Data-Manager)
  - [Adding Data](#Adding-Data)
  - [Updating Data](#Updating-Data)
  - [Deleting Data](#Deleting-Data)
  - [Retrieving Data Banks and Notations](#Retrieving-Data-Banks-and-Notations)
  - [Subscribing to Updates](#Subscribing-to-Updates)
- [Customizing ID Generation](#Customizing-ID-Generation)
- [Explorable (Beta)](#Explorable-Beta)


# Key Concepts

- Data Manager (`DataManager`): Centralized access point for managing various data banks.
- Data Banks (`DataBank<TId, TData>`): Encapsulate large volumes of data and provide functionalities for reading, writing, and updating data.
- ID Generators (`IIdGenerator<TId>`): Ensure uniqueness of data entries by generating unique identifiers.

_[Back to contents](#Contents)_


# Setting Up the Data Manager

## Define Your Data Models

Create classes for the data you want to manage. These classes should inherit from `ModelDso<TId>`, where TId is the type of your identifier.

```C#
public class SubjectModelDso : ModelDso<long>
{
    public long Id { get; set; }
    public override long GetId() => Id;
    public override void SetId(long id) => Id = id;

    public string Name { get; set; }
    public string Description { get; set; }
}

public class ClassModelDso : ModelDso<long>
{
    public long Id { get; set; }
    public override long GetId() => Id;
    public override void SetId(long id) => Id = id;

    public string ClassName { get; set; }
    public int Grade { get; set; }
}

public class TeacherModelDso : ModelDso<Guid>
{
    public Guid Id { get; set; }
    public override Guid GetId() => Id;
    public override void SetId(Guid id) => Id = id;

    public string FullName { get; set; }
    public string Subject { get; set; }
}
```

## Initialize the Data Manager

Set up the `DataManager` and the required data banks. Each data bank should be initialized with appropriate readers, writers, and ID generators.

```C#
public static IDataManager DataManager { get; private set; }

public static long DefaultLongId { get; private set; } = -1;

public static void Run()
{
    DataManager = new DataManager();
    var path = "core/data/";
    if (!Directory.Exists(path))
        Directory.CreateDirectory(path);

    var subjectsBank = new DataBank<long, SubjectModelDso>("Subjects", "Taught Subjects", DropStrategy.Disable)
    {
        Reader = new JsonReader<SubjectModelDso>(path + "subjects.json") { CreateNewFile = true },
        Writer = new JsonWriter<SubjectModelDso, long>(path + "subjects.json"),
        IdGenerator = new SolidLongIdGen(DefaultLongId),
        NewInstanceGenerator = () => new SubjectModelDso(),
    };

    var classesBank = new DataBank<long, ClassModelDso>("Classes", "Classes, Groups, and Subgroups", DropStrategy.Disable)
    {
        Reader = new JsonReader<ClassModelDso>(path + "classes.json") { CreateNewFile = true },
        Writer = new JsonWriter<ClassModelDso, long>(path + "classes.json"),
        IdGenerator = new SolidLongIdGen(DefaultLongId),
        NewInstanceGenerator = () => new ClassModelDso(),
    };

    var teachersBank = new DataBank<Guid, TeacherModelDso>("Teachers", "Teachers and Their Schedules", DropStrategy.Delete)
    {
        Reader = new JsonReader<TeacherModelDso>(path + "teachers.json") { CreateNewFile = true },
        Writer = new JsonWriter<TeacherModelDso, Guid>(path + "teachers.json"),
        IdGenerator = new GuidIdGenerator(),
        NewInstanceGenerator = () => new TeacherModelDso(),
    };

    DataManager.Declare(subjectsBank);
    DataManager.Declare(classesBank);
    DataManager.Declare(teachersBank);

    DataManager.Initialize();
}
```

_[Back to contents](#Contents)_


# Using the Data Manager

## Adding Data

To add data to a data bank, create an instance of your data model and use the appropriate method from the data bank.

```C#
var resolvedSubjectsBank = DataManager.ResolveBank<long, SubjectModelDso>();
var newSubject = resolvedSubjectsBank.BuildNewData();
newSubject.Name = "Mathematics";
newSubject.Description = "Basic Mathematics course";

resolvedSubjectsBank.UpdateSave(newSubject);
Console.WriteLine(resolvedSubjectsBank.Count);
```

## Updating Data

Retrieve the data entity you want to update, modify its properties, and then save the changes.

```C#
var resolvedSubjectsBank = DataManager.ResolveBank<SubjectModelDso>();
var subject = resolvedSubjectsBank.GetValue(1);
subject.Description = "Advanced Mathematics course";
resolvedSubjectsBank.UpdateSave(subject);
Console.WriteLine(resolvedSubjectsBank.Count);
```

## Deleting Data

To delete data, simply call the `Drop()` method.

```C#
var resolvedSubjectsBank = DataManager.ResolveBank<SubjectModelDso>();
var subject = resolvedSubjectsBank.GetValue(1);
resolvedSubjectsBank.DropSave(subject);
Console.WriteLine(resolvedSubjectsBank.Count);
```

## Retrieving Data Banks and Notations

To get a list of all data banks or their notations:

```C#
var banks = DataManager.GetBanks();
var notations = DataManager.GetNotations().Select(x => x.Name);
Console.WriteLine("Declared banks: " + notations.JoinAll(", "));
// >>> Declared banks: Subjects, Classes, Teachers
```

## Subscribing to Updates

You can subscribe to data update events to receive notifications when data changes.

```C#
var resolvedSubjectsBank = DataManager.ResolveBank<SubjectModelDso>();
resolvedSubjectsBank .OnBankDataUpdated += (count) =>
{
    Console.WriteLine($"{count} subject(s) updated.");
};
```

_[Back to contents](#Contents)_


# Customizing ID Generation

You can implement your own ID generator by creating a class that implements the `IIdGenerator<TId>` interface.

```C#
public class CustomIdGenerator : IIdGenerator<long>
{
    private long currentId = 0;

    public long GetDefaultId() => -1;

    public bool IsDefaultID(long id) => id == GetDefaultId();

    public long GenerateId() => ++currentId;

    public long GenerateIdFor<TData>(IDataBank<long, TData> bank) where TData : ModelDso<long>
    {
        return GenerateId();
    }
}
```

To use the custom ID generator:

```C#
var teachersBank = new DataBank<Guid, TeacherModelDso>("Teachers", "Teachers and Their Schedules", DropStrategy.Delete)
{
    Reader = new JsonReader<TeacherModelDso>(path + "teachers.json") { CreateNewFile = true },
    Writer = new JsonWriter<TeacherModelDso, Guid>(path + "teachers.json"),
    IdGenerator = new CustomIdGenerator(),
    NewInstanceGenerator = () => new TeacherModelDso(),
    };
```

_[Back to contents](#Contents)_


# Explorable (Beta)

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