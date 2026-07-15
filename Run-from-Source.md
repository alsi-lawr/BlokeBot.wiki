# Run from source

Source execution is intended for development and local evaluation.

## Toolchain

- .NET SDK `10.0.301`, pinned by `global.json`.
- Node.js and npm for the Tailwind CSS build.

## Restore, build, and run

```console
npm ci --prefix src/BlokeBot
dotnet restore BlokeBot.slnx --disable-parallel
dotnet build BlokeBot.slnx --no-restore --disable-parallel
dotnet run --project src/BlokeBot/BlokeBot.csproj --no-build
```

The application build also restores the locked frontend packages and rebuilds CSS. For a live CSS rebuild:

```console
npm run css:watch --prefix src/BlokeBot
```

## Production-style listener

```console
ASPNETCORE_ENVIRONMENT=Production \
ASPNETCORE_URLS=http://127.0.0.1:8080 \
  dotnet run --project src/BlokeBot/BlokeBot.csproj
```

Do not put credentials into tracked development settings. Prefer environment variables or an external production settings file. Continue with [Configuration](Configuration).
