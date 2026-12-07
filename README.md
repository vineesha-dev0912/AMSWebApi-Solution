# AMSWebApi - Asset Management System API

An ASP.NET Core Web API for managing organisational assets: assets, their definitions and types, and the purchase orders they originate from, with JWT-based login and a SQL Server database accessed through Entity Framework Core.

## Features

- CRUD operations on assets (list, get by id, create, update, delete).
- Search assets by name using an EF Core query, or through the `sp_GetAssetsByName` SQL Server stored procedure.
- Business validation when creating an asset: the referenced purchase order must exist and have the status `Asset Details registered internally`, and the referenced asset definition must exist.
- Login endpoint that validates a user against the database and issues a signed JWT (valid for 30 minutes) together with the user name and role id.
- Layered structure: Controllers, Services, Repositories and EF Core models, wired through dependency injection.
- Swagger UI for exploring the API in the Development environment.

## Tech stack

- .NET 8 (`net8.0`), ASP.NET Core Web API
- Entity Framework Core 7.0.7 (database-first scaffolded models) with the SQL Server provider
- SQL Server
- JWT bearer authentication (`Microsoft.AspNetCore.Authentication.JwtBearer`)
- Swashbuckle (Swagger / OpenAPI)

## Data model

`Role` -> `User`; `AssetType` -> `AssetDefinition` -> `PurchaseOrder` and `Asset`. An `Asset` references one asset definition and one purchase order and carries a `Status` and `CreatedDate`.

## API endpoints

| Method | Route | Description |
| ------ | ----- | ----------- |
| GET | `/api/Logins/{username}/{password}` | Authenticate and receive a JWT |
| GET | `/api/Assets` | List all assets (with definition and purchase order) |
| GET | `/api/Assets/{id}` | Get one asset by id |
| GET | `/api/Assets/search?name=` | Search assets by asset name |
| GET | `/api/Assets/sp-search?name=` | Search assets by name via stored procedure `sp_GetAssetsByName` |
| POST | `/api/Assets` | Create an asset (validated as described above) |
| PUT | `/api/Assets/{id}` | Update an asset |
| DELETE | `/api/Assets/{id}` | Delete an asset |

The project also still contains the default `WeatherForecast` controller from the ASP.NET Core template.

## Getting started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- SQL Server (Express or Developer edition is fine) and SQL Server Management Studio or `sqlcmd`

### 1. Clone

```bash
git clone https://github.com/vineesha-dev0912/AMSWebApi-Solution.git
cd AMSWebApi-Solution
```

### 2. Set up the database

The repository includes a SQL Server backup, `Assets_DB.bak`. Restore it to create the `Assets_DB` database, for example in SSMS: right-click **Databases > Restore Database > Device**, choose `Assets_DB.bak`, and restore. Alternatively use T-SQL, adjusting the path and, if needed, the logical file names (check them with `RESTORE FILELISTONLY`):

```sql
RESTORE DATABASE Assets_DB FROM DISK = N'C:\path\to\Assets_DB.bak' WITH REPLACE;
```

The backup is expected to contain the application's tables and the `sp_GetAssetsByName` stored procedure. The repository has no EF migrations, so the database is not created by the application.

### 3. Configure settings

Edit `AMSWebApi/appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=.;Initial Catalog=Assets_DB;Integrated Security=True;TrustServerCertificate=True"
  },
  "Jwt": {
    "Key": "<a long random secret, at least 32 characters>",
    "Issuer": "vineesha.co.in"
  }
}
```

The default connection string targets a local default SQL Server instance with Windows authentication. Change it to match your server. Replace `Jwt:Key` with your own secret; the value committed in the repository is only a sample.

### 4. Run

```bash
dotnet run --project AMSWebApi
```

In the Development environment Swagger UI is served at `/swagger`. The launch profiles use `http://localhost:5108` and `https://localhost:7241`.

## Screenshots

_Screenshots coming soon._

## Known limitations

This project was built as a learning exercise and has security and robustness gaps that should be fixed before any real use:

- **Login uses GET with credentials in the URL** (`/api/Logins/{username}/{password}`), so passwords can end up in logs, browser history and proxies. It should be a POST with a request body.
- **Passwords are stored and compared as plain text** in the `Users` table; there is no hashing.
- **Asset endpoints are not protected.** JWT authentication is configured and tokens are issued, but no `[Authorize]` attributes are applied, so the `/api/Assets` endpoints can be called without a token. Issued tokens also carry no claims (the role is not used for authorisation).
- **Failed logins are not handled cleanly.** The service throws `UnauthorizedAccessException` for invalid credentials and the controller does not catch it, so a bad login is likely to surface as a server error rather than a 401.
- **A sample JWT signing key and connection string are committed** in `appsettings.json`. Use environment variables or user secrets for real deployments.
- No automated tests, no EF migrations, and no pagination on list/search endpoints. The search endpoints do not validate a missing `name` value.

## License

Released under the [MIT License](LICENSE).

## Author

**Vineesha Albert A**

- GitHub: [vineesha-dev0912](https://github.com/vineesha-dev0912)
- LinkedIn: [vineeshaalbert](https://www.linkedin.com/in/vineeshaalbert/)
