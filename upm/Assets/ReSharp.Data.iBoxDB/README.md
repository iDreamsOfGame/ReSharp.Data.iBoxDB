# ReSharp.Data.iBoxDB
[![License](https://img.shields.io/github/license/iDreamsOfGame/ReSharp.Data.iBoxDB)](https://github.com/iDreamsOfGame/ReSharp.Data.iBoxDB/blob/master/LICENSE)
[![openupm](https://img.shields.io/npm/v/io.github.idreamsofgame.resharp.data.iboxdb?label=openupm&registry_uri=https://package.openupm.com)](https://openupm.com/packages/io.github.idreamsofgame.resharp.data.iboxdb)

A lightweight data access adapter for [iBoxDB](https://www.iboxdb.com/) — a fast, transactional, table-style document NoSQL application database. It makes working with iBoxDB in Unity and .NET projects easy through a clean, object-oriented API.

## About

iBoxDB is an embeddable, transactional NoSQL database that stores documents in table style and supports SQL-like queries. **ReSharp.Data.iBoxDB** wraps the iBoxDB engine (v4.1.0) and exposes it through a single, easy-to-use adapter class, so you can persist game data, application data, and other local data without writing boilerplate code.

The library contains:

| Member | Description |
| --- | --- |
| `IBoxDBAdapter` | Represents a session with the iBoxDB database. Provides methods to create tables and indexes, and to insert, get, find, query, and count your entities. Also exposes the underlying `Database` and `Box` objects for advanced operations. Implements `IDisposable`. |
| `QueryLogicalOperator` | Enum that defines the logical operator (`And`, `Or`, `None`) used to combine dictionary-based query conditions. |

### Features

- Multiple constructor options: cache-only database, database folder path, database file raw data (`byte[]`), or folder path with a local address.
- Simple table and index management with `EnsureTable` and `EnsureIndex`.
- Generic CRUD operations: `Insert`, `Get`, `GetAll`, `Find`, `Query`, `Count`, and `CountByQuery`.
- Flexible querying: SQL-like query strings with `?` parameter placeholders, or dictionary-based conditions combined with a logical operator.
- Export the database as raw bytes with `GetBuffer` for saving, syncing, or transmitting the database.
- Targets `.NET Framework 4.5` and `.NET Standard 2.0`, ready for Unity 2021.3+.

## Requirements

- Unity 2021.3 or later (for Unity installation)
- .NET Framework 4.5+ / .NET Standard 2.0+ compatible runtime

## Installation

### Option 1: Install via Git URL

1. Open your Unity project.
2. Open **Edit → Project Settings → Package Manager**.
3. Click the **+** button in the top-left corner of the *Package Manager* window and choose **Add package from git URL...**.
4. Enter the following URL and click **Add**:

   ```text
   https://github.com/iDreamsOfGame/ReSharp.Data.iBoxDB.git?path=upm/Assets/ReSharp.Data.iBoxDB#upm/3.0.0
   ```

   You can also add it by editing your project's `Packages/manifest.json` directly:

   ```json
   {
     "dependencies": {
       "io.github.idreamsofgame.resharp.data.iboxdb": "https://github.com/iDreamsOfGame/ReSharp.Data.iBoxDB.git?path=upm/Assets/ReSharp.Data.iBoxDB#upm/3.0.0"
     }
   }
   ```

> **Tip:** To install a specific version, replace `upm/3.0.0` in the URL with another tagged version, e.g. `upm/2.0.3`. To always get the latest changes, omit the `#upm/3.0.0` suffix (not recommended for production).

### Option 2: Install via OpenUPM

The package is available on the [OpenUPM](https://openupm.com/packages/io.github.idreamsofgame.resharp.data.iboxdb/) registry.

**Method A — Using the Package Manager UI:**

1. Open **Edit → Project Settings → Package Manager**.
2. Add a new **Scoped Registry** with the following values:
   - **Name:** `OpenUPM`
   - **URL:** `https://package.openupm.com`
   - **Scope(s):** `io.github.idreamsofgame`
3. Click **Apply**.
4. Open **Window → Package Manager**, switch to **My Registries**, find **ReSharp.Data.iBoxDB**, and click **Install**.

**Method B — Using the openupm-cli:**

```sh
openupm add io.github.idreamsofgame.resharp.data.iboxdb
```

**Method C — Editing `Packages/manifest.json` manually:**

```json
{
  "scopedRegistries": [
    {
      "name": "OpenUPM",
      "url": "https://package.openupm.com",
      "scopes": [
        "io.github.idreamsofgame"
      ]
    }
  ],
  "dependencies": {
    "io.github.idreamsofgame.resharp.data.iboxdb": "3.0.0"
  }
}
```

## Usage

### Creating the Adapter

`IBoxDBAdapter` provides several constructors depending on how you want the database to be stored:

```csharp
using ReSharp.Data.IBoxDB;

// A cache-only database (data is not persisted to disk).
var adapter = new IBoxDBAdapter();

// A database persisted in a specific folder.
var adapter = new IBoxDBAdapter(dbFolderPath);

// In Unity, use a writable location such as Application.persistentDataPath.
var adapter = new IBoxDBAdapter(Path.Combine(Application.persistentDataPath, "MyGameDB"));

// A database loaded from raw bytes (e.g., downloaded or embedded data).
var adapter = new IBoxDBAdapter(dbFileRawData);

// A database loaded from raw bytes, persisted into a specific folder.
var adapter = new IBoxDBAdapter(dbFolderPath, dbFileRawData);

// A database with a specific local address persisted in a folder.
var adapter = new IBoxDBAdapter(dbFolderPath, localAddress);
```

### Configuring Tables and Indexes

Before opening the database, declare the tables and indexes you need. Tables are mapped from your entity class names by default, or you can specify a custom table name:

```csharp
public class Player
{
    public long Id { get; set; }
    public string Name { get; set; }
    public int Level { get; set; }
}

// Create a table with a single primary key, named after the entity type ("Player").
adapter.EnsureTable<Player>("Id");

// Create a table with a custom name.
adapter.EnsureTable<Player>("Players", "Id");

// Create a table with a composite (multi-field) primary key.
adapter.EnsureTable<Player>(new[] { "Id", "Name" });

// Create an index on a field to speed up queries against it.
adapter.EnsureIndex<Player>("Name");
```

### Opening the Database

Call `Open()` after configuring tables and indexes. All other operations require the database to be open:

```csharp
adapter.Open();
```

### Inserting Data

```csharp
var player = new Player { Id = 1, Name = "Jerry", Level = 10 };
adapter.Insert(player);
```

### Retrieving Data

```csharp
// Get one record by primary key.
Player player = adapter.Get<Player>(1L);

// Get all records in the table.
List<Player> allPlayers = adapter.GetAll<Player>();

// Find records by a field value (the field should be indexed).
List<Player> players = adapter.Find<Player>("Name", "Jerry");
```

### Querying Data

Use SQL-like queries with `?` parameter placeholders, or build conditions from a dictionary:

```csharp
// Query with a query string and arguments.
List<Player> highLevels = adapter.Query<Player>("Level > ? & Level < ?", 5, 20);

// Query with dictionary-based conditions.
var conditions = new Dictionary<string, object>
{
    { "Name", "Jerry" },
    { "Level", 10 }
};

// Combine conditions with a logical operator: And (default) or Or.
List<Player> matches = adapter.Query<Player>(conditions, QueryLogicalOperator.And);
```

### Counting Data

```csharp
// Count all records in the table.
long total = adapter.Count<Player>();

// Count records matching a key-value condition.
long jerryCount = adapter.Count<Player>("Name", "Jerry");

// Count records matching a query string.
long veterans = adapter.CountByQuery<Player>("Level > ?", 20);

// Count records matching dictionary-based conditions.
long count = adapter.CountByQuery<Player>(conditions, QueryLogicalOperator.And);
```

### Exporting the Database

The raw bytes of the database can be retrieved at any time, which is useful for backups or uploading the database to a server:

```csharp
byte[] buffer = adapter.GetBuffer();
```

### Releasing Resources

`IBoxDBAdapter` implements `IDisposable`. Always dispose the adapter when it is no longer needed:

```csharp
using (var adapter = new IBoxDBAdapter(dbFolderPath))
{
    adapter.EnsureTable<Player>("Id");
    adapter.Open();
    // ... database operations ...
}
```

## License

This project is licensed under the [MIT License](https://github.com/iDreamsOfGame/ReSharp.Data.iBoxDB/blob/master/LICENSE).

iBoxDB is dual-licensed; see the [iBoxDB official website](https://www.iboxdb.com/) for its licensing terms.
