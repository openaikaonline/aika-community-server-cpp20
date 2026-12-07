# Aika C++ Server

Aika server written in C++20 for Windows. This directory contains the source
code, the CMake project, an example configuration and a launcher for the
executable.

## Release

The Windows x64 preview is available at
[Releases](https://github.com/highrooh/AikaCppServer/releases/tag/v0.1.0-preview).
The package contains the executable, runtime DLLs, an example configuration and
instructions. Game data and the database are not part of the package; see
[database/README.md](database/README.md) to prepare a structure-only public
dump.

## Requirements

- Windows 10 or 11, 64-bit.
- Visual Studio with the **Desktop development with C++** workload and MSVC x64.
- CMake 3.24 or newer.
- MySQL 8, including the C client development files (`mysql.h`,
  `libmysql.lib`) and the DLLs needed at runtime.
- The Aika server data files and NPC definitions. These files are not part of
  this directory.
- A MySQL database prepared with the compatible server schema.

## Required data files

Prepare the following files locally, from a server installation you are
authorized to use:

```text
<Aika-Bin>/
  AikaServer.ini
  SL.bin
  Data/
    ItemList.bin
    SkillData.bin
    ExpList.bin
    ...

<NPCs>/
  *.npc
```

Loading also uses CSV and binary files inside `Data`. Keep the original
structure. Do not commit configuration with credentials, player data or game
files to Git.

## Build

Open the **Developer PowerShell for Visual Studio** and run from this folder.
Adjust the paths to your installation:

```powershell
cmake -S . -B build -A x64 `
  -DMYSQL_ROOT="C:/Program Files/MySQL/MySQL Server 8.0" `
  -DAIKA_RUNTIME_ASSET_ROOT="D:/AikaServer/Bin" `
  -DAIKA_NPC_ASSET_ROOT="D:/AikaServer/NPCs"

cmake --build build --config Release --target aika_server
```

`MYSQL_ROOT` must contain `include/mysql.h`, `lib/libmysql.lib`,
`lib/libmysql.dll` and the OpenSSL DLLs used by the MySQL client. CMake copies
the DLLs and the configured data into `build/Release`.

## Configure the database

After building, open `build/Release/AikaServer.ini` and set the connection
values in `[MySQL]`. Use `config/AikaServer.example.ini` as a reference; it
contains no valid credentials. The database must exist and contain the schema
expected by the server. The executable inspects the schema at startup but does
not create or migrate all tables automatically.

Example of the main fields:

```ini
[Server]
Version=290
MAX_USERS=1000
Channels=1

[MySQL]
Server=127.0.0.1
Port=3306
Database=aika_db4
Username=aika_server
Password=CHANGE_ME
UsernameGM=aika_server_gm
PasswordGM=CHANGE_ME
ServerGM=127.0.0.1
```

Create MySQL users with the permissions required by the tables used by the
server. For local development, prefer a dedicated account with access only to
the Aika database instead of using `root`.

## Start

Confirm that `build/Release` contains `AikaServer.ini`, `SL.bin`, `Data`,
`NPCs` and the MySQL DLLs. Run:

```text
Iniciar-Aika-C++.cmd
```

The server writes `AikaServer.log` in `build/Release` and keeps a console
window open. To stop it, use `Ctrl+C`. You can also start it directly:

```powershell
& .\build\Release\aika_server.exe (Resolve-Path .\build\Release).Path
```

The process starts the HTTP/token listeners on port `8090`, login on port
`8831` and game channels on port `8822`. The channel entries and addresses
announced to the client come from `SL.bin`; check that they are reachable by
the client and that the firewall allows the required ports.

If the server closes at startup, check the console text and the last lines of
`AikaServer.log`. The most common failures are a wrong data path, invalid MySQL
configuration, a missing schema or a dependency DLL that was not found.

## Project status

The C++ server already initializes, connects to MySQL and implements parts of
authentication, world entry, movement, combat, NPCs and inventory. The
migration is still in progress: some Delphi server systems and full protocol
equivalence are not complete. Review and validate the behavior in your
environment before using this server in production.

## Structure

```text
include/aika/   C++ interfaces
src/            Server implementations
config/         Example configuration without valid credentials
*.cmd           Windows server launcher
```

## License

No license was declared by the original author; this copy is redistributed for
reference only. See [NOTICE.md](NOTICE.md).
