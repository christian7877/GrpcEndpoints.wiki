Welcome to the GrpcEndpoints wiki!
Name: .NET Core

auf:
  Push:
    Zweige: [ Master ]
  pull_request:
    Zweige: [ Master ]

Arbeitsplätze:
  Build:

    Durchläufe: ubuntu-latest

    Schritte:
    - verwendet: Aktionen/checkout@v2
    - Name: Setup .NET Core
      verwendet: Aktionen/Einrichtungs-dotnet@v1
      mit:
        dotnet-Version: 3.1.101
    - Name: Build mit dotnet
      Ausführen: dotnet build --configuration Release