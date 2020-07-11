# Para gerar o banco de dados

* Selecione o Project Air.Liquide.Person 
* Abre a linha de comando no diretório do projeto ex: C:\Projects\Backend\AirLiquide\src\Air.Liquede.Person>
* Execute a seguinte linha de comando: dotnet ef database update  --project ../air.liquid.data --context Context

**Caso necessário configure a connection string localizada no appsettings.json**

  **"ConnectionStrings": {**
    **"DefaultConnection": "Data Source=localhost;Initial Catalog=AirLiquide;User Id=sa;Password=Developer@;"**
  **}**



