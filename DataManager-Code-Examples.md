# Contents
* [Class-Oriented Model](#Class-Oriented-Model) (v1.1+)
* [Object-Oriented Model](#Object-Oriented-Model) (V1.0+)


# Class-Oriented Model

_**Note: required v1.1 or upper**_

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