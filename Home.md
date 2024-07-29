_Package version wiki update: 1.0.0_

SKitLs.Data.Core is a comprehensive C# library designed for seamless data management. It introduces data banks, specialized classes for encapsulating large volumes of data, which are all managed under a single access point called the `DataManager`. The library ensures the uniqueness of data entries through automatic ID assignment and supports automatic data reading and writing using the [Reader/Writer classes](https://github.com/SKitLs-dev/SKitLs.Data.IO). Additionally, `DataManager` enables automatic notifications via events when data is modified, allowing subscribed methods to respond promptly to changes.

# Contents
Features
Usage Scenarios
Namespaces review


# Features

- **Automatic ID Assignment:** Ensures unique identifiers for data entries.
- **Data Uniqueness:** Maintains the uniqueness of data across data banks.
- **Automatic Persistence:** Automatically reads and saves data when changes occur using Reader/Writer classes.
- **Event Notification System:** Notifies subscribed methods of data changes in real-time.

_[Back to contents](#Contents)_


# Usage Scenarios

- Ideal for applications requiring robust data management solutions.
- Perfect for systems where automatic data persistence and event-driven updates are crucial.
- Suitable for developers looking to simplify data handling in their applications.

_[Back to contents](#Contents)_


# Namespaces review

- [root](#DataManager) - Common entities / Manager, delegates.
- [.Banks](#Data-Banks) - Data banks (store data entities). Data collection with automatic read/save on initialization. Data update events.
- [.IdGenerator](#Generating-Ids) - id generators for different target types. Needed to ensure integrity and optimization of Id.
- [.View](#View-and-Display-Beta) - Data presentation methods / showcases + filters and masks on top of the original collection **(Beta)**.
- .IO (moved to [a separate project](https://github.com/SKitLs-dev/SKitLs.Data.IO)) - Input/output readers/writers and shortcuts (EfDb, Excel, JSON)

_[Back to contents](#Contents)_


# DataManager

The `DataManager : IDataManager` class serves as the central hub for managing various data banks within the SKitLs.Data.Core library. It is designed to simplify data handling by providing a unified interface for data storage, retrieval, and manipulation. The `DataManager` ensures the uniqueness of data entries through automatic ID assignment and supports automatic data reading and writing using external Reader/Writer classes. Additionally, it allows for automatic notifications via events when data is modified, enabling subscribed methods to respond promptly to changes.

## Key Features

- Centralized Data Management: The `DataManager` consolidates multiple data banks under a single access point, making it easier to manage and interact with different data sets.
- Automatic ID Assignment: Ensures the uniqueness of data entries by automatically assigning IDs to each entry.
- Data Reading/Writing ([foreign project](https://github.com/SKitLs-dev/SKitLs.Data.IO)): Supports automatic data reading and writing through external Reader/Writer classes, facilitating seamless data persistence.
- Event Notifications: Provides automatic notifications via events when data is modified, allowing subscribed methods to respond to changes in real time.

## Interface: IDataManager

The `IDataManager` interface defines the core functionalities required for managing [data banks](#Data-Banks). Below are the key methods and their descriptions:

- `IReadOnlyCollection<DataBankInfo> GetNotations()` - Retrieves a list of notations for all declared data banks.
- `IEnumerable<IDataBank> GetBanks()` - Retrieves a list of all data banks.
- `void Declare<TId, TData>(IDataBank<TId, TData> bank)` - Declares a new data bank to the manager.
- `IDataBank ResolveBank(Type bankType)`
- `IDataBank ResolveBank<TData>()`
- `IDataBank<TId, TData> ResolveBank<TId, TData>()` - Resolves a data bank by the type of data it holds.
- `void Initialize()` - Initializes all data banks synchronously.
- `Task InitializeAsync()` - Initializes all data banks asynchronously.

## Additional Details

- Notations: The `DataManager` keeps track of data banks using `DataBankInfo` objects, which provide metadata about each data bank.
- Bank Resolution: The `ResolveBank()` methods allow for retrieving a specific data bank by its type or the type of data it holds.
- Declaration: The `Declare()` method adds a new data bank to the manager, updating the internal lists and setting up event handlers for data updates.
- Initialization: The `Initialize()` and `InitializeAsync()` methods ensure that all data banks are properly initialized, either synchronously or asynchronously.

_[Back to contents](#Contents)_


# Data Banks

The .Banks namespace in the SKitLs.Data.Core library is dedicated to the management and organization of data entities within data banks. This namespace provides a robust framework for handling data entities through a structured and extensible approach.

## Key Features

- Data Management: The core functionality of this namespace revolves around managing data entities with specific ID and data types. It provides methods to initialize, read, write, and manage these entities efficiently.
- `DataBankBase`: An abstract base class that lays the foundation for data banks, defining essential operations such as initialization, data retrieval, and data update mechanisms. It ensures that derived classes implement specific methods for data handling.
- `DataBank<TId, TData>`: A concrete implementation of the `DataBankBase` class, tailored to manage data with specific ID and data types. It offers additional customization by allowing the specification of [ID generators](#Generating-Ids), [data readers, and data writers](https://github.com/SKitLs-dev/SKitLs.Data.IO), along with strategies for data dropping.

## Components

### DataBankBase

Acts as the foundational class for all data banks, providing core functionalities such as event handling, data counting, and basic data retrieval operations.

Ensures that derived classes implement specific methods for reading, writing, and ID generation.

### DataBank:

Inherits from `DataBankBase` and provides a concrete implementation for managing data

Supports initialization with custom ID generators, data readers, and data writers, enabling flexible data handling

Offers methods to build new data instances and manage the lifecycle of data entities within the bank.

### Event Handling

The namespace includes robust event handling mechanisms to notify changes in the data bank, such as updates, additions, and drops of data entities.

Common event delegates:

```C#
public delegate void DataBankUpdatedHandler();

public delegate void DataBankCollectionUpdatedHandler(int affectedRows);

public delegate void DataBankCollectionUpdatedHandler<TId, TData>(IEnumerable<TData> updatedElements) where TId : notnull, IEquatable<TId>, IComparable<TId> where TData : ModelDso<TId>;
```

### Customization:

Allows extensive customization through the use of generic types for ID and data, ensuring compatibility with various data models.

Provides strategies for data dropping, such as disabling data or completely removing it from the bank.

```C#
public enum DropStrategy
{
    Disable,
    Delete
}
```

The .Banks namespace is designed to offer a comprehensive and flexible approach to data management, ensuring that data entities are handled efficiently and effectively within the SKitLs.Data.Core library.

_[Back to contents](#Contents)_


# Generating Ids

The .IdGenerator namespace in the SKitLs.Data.Core library provides a framework for generating and managing unique identifiers. This namespace is essential for ensuring the integrity and uniqueness of data entries within the data banks, accommodating various types of identifiers and offering flexibility in how IDs are created and handled.

## Key Features

- Flexible ID Generation: Supports multiple types of identifiers, including long integers and GUIDs, allowing developers to choose the most suitable ID type for their data models (see how to extend functionality and implement id generator [here]()).
- Default ID Management: Provides methods to retrieve default identifier values and check if a given identifier is the default, ensuring consistent ID handling.
- Unique ID Generation: Ensures that each generated ID is unique, preventing conflicts and maintaining data integrity across data banks.

## Components

- IIdGenerator<TId>:

  An interface that defines the core functionalities for generating and managing identifiers of type `TId`.

  Provides methods to retrieve default identifier values, check for default IDs, generate new unique IDs, and generate unique IDs specific to a data bank

  Ensures that any ID generator implementing this interface can handle the necessary operations for ID management.

- SolidLongIdGen

  A concrete implementation of the `IIdGenerator<long>` interface, designed for generating long integer identifiers.

  Supports uninterrupted value generation with optional default values, starting IDs, and seed values for random number generation.

  Utilizes a random number generator to produce unique IDs, ensuring no duplication within the specified range.

- GuidIdGenerator

  A concrete implementation of the `IIdGenerator<Guid>` interface, designed for generating GUID (Globally Unique Identifier) type identifiers.

  Relies on the `Guid.NewGuid()` method to generate unique GUIDs, ensuring global uniqueness.

  Provides methods to retrieve the default GUID value (an empty GUID) and check if a given GUID is the default.


The .IdGenerator namespace is designed to offer a flexible and robust solution for ID management, ensuring that each data entry within the SKitLs.Data.Core library has a unique and consistent identifier.

_[Back to contents](#Contents)_


# View and Display _(Beta)_

_[Back to contents](#Contents)_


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

