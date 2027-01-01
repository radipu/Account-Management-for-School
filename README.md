# Account Management for School (OurEdu)

OurEdu is a web-based school accounts and administration system developed as part of my bachelor's degree internship project. It brings student fee management, staff payroll, school expenses and administrative records together in a single application.

> **Project status:** Legacy academic project, preserved for educational and portfolio purposes. It is not actively maintained or intended for production use.

## Features

- Student registration, records, class management and promotions
- Fee types, fee structures, payment terms, student payments and discounts
- Staff records, designations, pay scales, salaries and salary increments
- School expenses and expense categories
- User accounts, login and role-based permissions
- PDF reporting using Rotativa

## Technology Stack

| Technology | Purpose |
| --- | --- |
| C# / ASP.NET Core MVC 3.1 | Web application |
| Entity Framework Core 3.1.9 | Data access and object-relational mapping |
| Microsoft SQL Server | Relational database |
| Razor, HTML, CSS, JavaScript and Bootstrap | User interface |
| AutoMapper | Object mapping |
| Rotativa.AspNetCore | PDF report generation |

## Project Structure

```text
Account-Management-for-School/
├── OE.Data/       # Entities and database mappings
├── OE.Repo/       # DbContext and repository layer
├── OE.Service/    # Business logic and services
├── OE.Web/        # MVC controllers, views, configuration and static assets
└── OurEdu.sln     # Visual Studio solution
```

## Getting Started

### 1. Prerequisites

- Visual Studio with ASP.NET and web development support (originally a Visual Studio 2019-era project)
- .NET Core 3.1 SDK and ASP.NET Core 3.1 runtime
- Microsoft SQL Server or SQL Server Express
- SQL Server Management Studio (SSMS), recommended for database setup

.NET Core 3.1 is out of support. Use an isolated local development environment when running this legacy project.

### 2. Download the project

Clone this repository using its GitHub **Code** menu, or download and extract the ZIP archive. Open `OurEdu.sln` in Visual Studio and restore the NuGet packages.

### 3. Set up the database

The original database and historical records are not included. Create a new SQL Server database named `OurEduDbV4`:

```sql
CREATE DATABASE [OurEduDbV4];
GO
```

Create the required tables before launching the application. If `CreateTables.sql` is included with this repository, open it in SSMS and execute it against `OurEduDbV4`. Otherwise, the schema must be reconstructed from the entities and mappings in `OE.Data` and the context in `OE.Repo/OurEduMediaContext.cs`.

The table-creation script does not restore historical records or insert initial data.

### 4. Configure the database connection (required)

Open `OE.Web/appsettings.json` and locate `ConnectionStrings.DefaultConnection`.

The repository uses placeholder connection details:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=(LocalUser)\\SQLEXPRESS;Initial Catalog=OurEduDbV4;User ID=*; Password=*"
  }
}
```

Replace `(LocalUser)`, the SQL Server instance name if necessary, and both `*` placeholders with your own SQL Server connection details. `(LocalUser)` is a placeholder, not a standard SQL Server hostname. The SQL login must have access to `OurEduDbV4`.

For example, using SQL Server authentication:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=localhost\\SQLEXPRESS;Initial Catalog=OurEduDbV4;User ID=YOUR_SQL_USERNAME;Password=YOUR_SQL_PASSWORD;"
  }
}
```

Alternatively, for a local Windows-authenticated SQL Server Express instance:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=.\\SQLEXPRESS;Initial Catalog=OurEduDbV4;Integrated Security=True;"
  }
}
```

Keep the rest of `appsettings.json` unchanged. The double backslash (`\\`) is required in JSON. Check `appsettings.Development.json` for any overriding connection setting. Never commit actual database credentials; the application also supports the environment variable `ConnectionStrings__DefaultConnection`.

### 5. Create the first application user

The OurEdu ID and password on the login screen are separate from the SQL Server credentials. There is no built-in default administrator login in the application. A new database needs an active user and an administrator role assignment before you can sign in.

For a fresh, empty database with the reconstructed schema, the following example creates an administrator. Replace the password placeholder with a unique, local-test-only password before executing it in SSMS.

```sql
USE [OurEduDbV4];
GO

INSERT INTO dbo.Actors (Id, Name, OrderNo, IsActive)
VALUES (11, N'Admin', 1, 1);

INSERT INTO dbo.Users
    (Id, FirstName, LastName, GenderId, OurEduId, Password, IsForgetPassword, IsActive)
VALUES
    (1, N'System', N'Administrator', 1, N'admin', N'REPLACE_WITH_UNIQUE_PASSWORD', 0, 1);

INSERT INTO dbo.UserAuthentications (Id, ActorId, UserId, IsActive)
VALUES (1, 11, 1, 1);
GO
```

This example assumes the specified IDs are unused. Administrator role ID `11` is defined by the original application logic. Additional reference data (such as genders and institution details) may be needed for individual screens. If the optional `02_SeedData.sql` and `03_CreateAdmin.sql` recovery scripts are supplied, use them in that order instead of the example above.

### 6. Run the application

1. Set `OE.Web` as the startup project in Visual Studio.
2. Build the solution.
3. Press **F5** or **Ctrl+F5** to launch the web application.
4. Log in using the OurEdu ID and password created in the previous step.

Alternatively, from the repository root with a compatible SDK installed:

```bash
dotnet restore OurEdu.sln
dotnet build OurEdu.sln
dotnet run --project OE.Web/OE.Web.csproj
```

## Known Limitations and Security Notice

- This is an older internship project using unsupported framework and package versions.
- The original database backup and migration history are unavailable. A reconstructed schema may require adjustments, and a fresh installation has not been fully integration-tested.
- The original login implementation compares plaintext passwords. Do not use real or reused passwords, expose the application to the public internet, or store sensitive student or financial data in it.
- The legacy data access code manually assigns IDs; concurrent inserts and certain Entity Framework mappings may require fixes.
- Before any production use, upgrade the framework and dependencies, redesign authentication and authorization, and test the database schema and application thoroughly.

## About the Project

This repository documents my practical experience building a multi-layered, database-driven ASP.NET Core application during my bachelor's internship. It is retained as a record of my early software development work and for educational reference.
