# BookStoreAppMVC

ASP.NET Core MVC alapú könyváruház-alkalmazás .NET 8 platformon. A projekt könyvek böngészését, részletes adatlapjait, felhasználói regisztrációt és bejelentkezést, kosárkezelést, valamint adminisztrátori termék- és kategóriakezelést biztosít.

## Főbb funkciók

- Könyvek listázása reszponzív kártyanézetben
- Könyvek részletes adatlapja
- Felhasználói regisztráció és bejelentkezés ASP.NET Core Identity segítségével
- Szerepkör-alapú hozzáférés:
  - `Customer` – könyvek megtekintése és kosár használata
  - `Admin` – termékek és kategóriák kezelése
- Kosárba helyezés, tétel törlése és kosár ürítése
- Kategóriák és termékek CRUD műveletei az admin felületen
- SQL Server adatbázis Entity Framework Core migrációkkal
- Bootstrap-alapú, mobilbarát felhasználói felület

## Technológiai háttér

- .NET 8 / ASP.NET Core MVC
- C#
- Entity Framework Core 8
- Microsoft SQL Server / LocalDB
- ASP.NET Core Identity
- Bootstrap 5.3
- jQuery és jQuery Validation
- Repository és Unit of Work minták

## Előfeltételek

- Visual Studio 2022/2026 megfelelő ASP.NET és webfejlesztési workloaddal, vagy .NET 8 SDK
- SQL Server LocalDB vagy elérhető SQL Server példány
- Git – opcionális, a forráskód klónozásához

## Projekt futtatása

1. Klónozd a repository-t:

   ```powershell
   git clone https://github.com/haragaakos/BookStoreAppMVCFinal.git
   cd BookStoreAppMVCFinal
   ```

2. Ellenőrizd a kapcsolatot az adatbázishoz a `BookStoreAppMVC/appsettings.json` fájlban. Az alapértelmezett kapcsolat LocalDB-t használ:

   ```json
   "DefaultConnection": "Server=(Localdb)\\MSSQLLocalDB;Database=BookStore;Trusted_Connection=True;TrustServerCertificate=True"
   ```

3. Állítsd vissza a NuGet-csomagokat és alkalmazd az adatbázis-migrációkat:

   ```powershell
   dotnet restore
   dotnet ef database update --project BookStoreAppMVC/BookStoreAppMVC.csproj
   ```

4. Indítsd el az alkalmazást:

   ```powershell
   dotnet run --project BookStoreAppMVC/BookStoreAppMVC.csproj
   ```

   Alternatívaként nyisd meg a `BookStoreAppMVC.sln` solutiont Visual Studióban, majd futtasd a `BookStoreAppMVC` projektet.

## Adatbázis-migrációk

Új migráció létrehozása a modell módosítása után:

```powershell
dotnet ef migrations add MigrationName --project BookStoreAppMVC/BookStoreAppMVC.csproj
```

Migrációk alkalmazása:

```powershell
dotnet ef database update --project BookStoreAppMVC/BookStoreAppMVC.csproj
```

A meglévő migrációk a `BookStoreAppMVC/Migrations` könyvtárban találhatók.

## Projektstruktúra

```text
BookStoreAppMVC/
├── Areas/
│   ├── Admin/          # Adminisztrációs controllerek és nézetek
│   ├── Customer/       # Vásárlói oldalak és kosár
│   └── Identity/       # ASP.NET Core Identity oldalak
├── Data/               # AppDbContext és adatbázis-konfiguráció
├── Migrations/         # EF Core adatbázis-migrációk
├── Models/             # Entitások és view modellek
├── Repository/         # Repository és Unit of Work réteg
├── Utilities/          # Segédosztályok és kosárszolgáltatás
├── Views/              # Megosztott MVC nézetek
└── wwwroot/            # CSS, JavaScript és statikus könyvtárak
```

## Konfiguráció és biztonság

- Éles környezetben ne tárold a valódi connection stringet a forráskódban.
- Használj User Secrets-t fejlesztéshez, környezeti változókat vagy biztonságos konfigurációs szolgáltatást telepített környezetben.
- A `UserSecretsId` már be van állítva a projektben.
- Az alkalmazás HTTPS-átirányítást használ.

## Build és ellenőrzés

A projekt fordítása:

```powershell
dotnet build BookStoreAppMVC/BookStoreAppMVC.csproj
```

A solution Visual Studióban is buildelhető a `BookStoreAppMVC.sln` fájl megnyitása után.
