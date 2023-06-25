mkdir NetCore-Docker
cd NetCore-Docker
mkdir src
cd src
mkdir AspMVC
cd AspMVC

dotnet new MVC

dotnet publish -o ./publish

cd publish
dotnet AspMVC.dll

dotnet run