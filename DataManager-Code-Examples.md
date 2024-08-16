# Contents
* [Class-Oriented Model](#Class-Oriented-Model) (v1.1+)
* [Object-Oriented Model](#Object-Oriented-Model) (v1.0+)


# Class-Oriented Model

_**Note: required v1.1 or upper**_

To use the class-oriented model, create your own class and inherit it from `DateManager`. For declaration, you can override the `InitializeDeclarations()` method. In addition, starting with version 1.1, some shortcuts in declarations are supported (`JsonBank()`, `EfBank()`).

```C#
DataManager = new MyDataManager("core/data/");
DataManager.Initialize();
```

```C#
public class MyDataManager(string dataFolderPath) : DataManager(dataFolderPath)
{
    public static long DefaultLongId { get; private set; } = -1;

    public override void InitializeDeclarations()
    {
        base.InitializeDeclarations();

        var solid = new SolidLongIdGen(DefaultLongId);
        var guid = new GuidIdGenerator();

        // -> dataFolderPath/Subjects.json
        var subjectsBank = JsonBank<long, SubjectModelDso>(solid, "Subjects", "Taught Subjects");
        subjectsBank.OnBankDataUpdated += (count) =>
        {
            Console.WriteLine($"{count} subject(s) updated.");
        };
        JsonBank<long, ClassModelDso>(solid, "Classes", "Classes, Groups, and Subgroups", DropStrategy.Disable);
        JsonBank<Guid, TeacherModelDso>(guid, "Teachers", "Teachers and Their Schedules", DropStrategy.Delete);

        // >> Same for the ef
        // EfBank<TId, TData>(context: , idGenerator: , dbName: , dbDescription: , dropStrategy: );
    }
}
```


_[Back to contents](#Contents)_


# Object-Oriented Model

The project supports the Object-Oriented model of creating a `DataManager`. To do this, you need to create an object of the `DataManager` type, create data banks and declare them in the data manager.

Set up the DataManager and the required data banks. Each data bank should be initialized with appropriate readers, writers, and ID generators.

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