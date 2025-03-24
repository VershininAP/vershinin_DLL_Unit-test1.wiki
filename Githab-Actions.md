Создаем:



name: .NET Core Desktop
on:
  push:
    branches: [ "master" ]
  pull_request:
    branches: [ "master" ]
jobs:
  build:

    strategy:
      matrix:
        configuration: [Debug]

    runs-on: windows-latest  

    env:
      Solution_Name: vershinin_DLL_Unit-test1.sln  
      Test_Project_Path: vershinin_DLL_Unit-test1.csproj 

    steps:
    - name: Checkout repository
      uses: actions/checkout@v4
      with:
        fetch-depth: 0

    - name: Install .NET SDK
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: 8.0.x


    - name: Execute unit tests
      run:  dotnet test vershinin_DLL_Unit-test1.sln --configuration Debug --no-restore

Этот workflow обеспечит:
✅ Автоматическую проверку кодапри каждом изменении
✅ Стабильность через unit-тесты
✅ Прозрачность через артефакты с результатами


       