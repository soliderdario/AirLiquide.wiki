### \Backend

Nesta pasta contém a API construída ASPNET CORE, com swagger e versionamento.

> Para gerar o banco de dados

* Selecione o Project Air.Liquide.Person 
* Abre a linha de comando no diretório do projeto ex: C:\Projects\Backend\AirLiquide\src\Air.Liquede.Person>
* Execute a seguinte linha de comando: dotnet ef database update  --project ../air.liquid.data --context Context



Caso necessário configure a connection string localizada no appsettings.json**

  **"ConnectionStrings": {**
    **"DefaultConnection": "Data Source=localhost;Initial Catalog=AirLiquide;User Id=sa;Password=Developer@;"**
  **}**

***

### \Frontend
Nesta pasta contém uma aplicação cliente construída em angular 10 onde permitirá acessar todos os recursos da API.

> Para conectar com a API
* Caso queira alterar a configuração, acesse a pasta environments e altere a propriedade ApiUrl: 'https://localhost:44325/api/v1/' dos arquivos existentes.
* Na linha de comando do diretório da aplicação será necessário restaurar o node_modules. Execute o comando: npm install
* Para executar aplicação execute o comando: ng serve

**Lembrado que o ambiente do angular deverá estar configurado na sua máquina para que esses comandos citados acima funcionem.**
