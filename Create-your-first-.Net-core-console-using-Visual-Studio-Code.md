### Prerequisite
Download and install [Visual Studio Code](https://code.visualstudio.com).  
Download and install [.Net Core](https://dotnet.microsoft.com/).  
Run Visual Studio code, install the extensions:  
> [C#](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp)  
> [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp)  
> [C# XML Documentation Comments](https://marketplace.visualstudio.com/items?itemName=k--kato.docomment)  
> [Code Runner](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner)  
***

### Integrate with GitHub
1. Create your repository on GitHub  
2. Clone the repository from GitHub  
3. Navigate to the root folder of the repository  
4. Open Visual Studio Code
* On command line windows, type: **code**
* On File Explorer, open context menu and select  **Open with Code**

***
### dotnet.exe
Can be run on cmd, PowerShell or Visual Studio Code Terminal  
* Create a solution "MyFirstDotNetCoreSoluiton" (subfolder will be created too):   
`dotnet new sln -o MyFirstDotNetCoreSoluiton`  

* Create a console project"MyConsole", (subfolder will be created too):  
`dotnet new console -o MyConsole`  

* Add the exists console project into solution:  
`dotnet sln MyFirstDotNetCoreSoluiton.sln add MyConsole/MyConsole.csproj`  

* Create a class library project "MyLibrary"(subfolder will be created too):  
`dotnet new classlib -o MyLibrary`  

* Add the exists console project into solution. (The same as the console project)  
* Make MyConsole reference MyLibrary  
`dotnet add MyConsole\MyConsole.csproj reference MyLibrary/MyLibrary.csproj`  

* List all reference for the project  
`dotnet list MyConsole\MyConsole.csproj reference`  

* Remove a reference from the project  
`dotnet remove MyConsole\MyConsole.csproj reference MyLibrary\MyLibrary.csproj`  

* Build the solution  
`dotnet build MyFirstDotNetCoreSoluiton.sln`  

* Build the project:  
`dotnet build MyConsole\MyConsole.csproj`  

* Run the project:  
`dotnet run --project MyConsole\MyConsole.csproj`  

* Add xUnit project:  
`dotnet new xunit -o MyLibrary.Test`  
`dotnet sln MyFirstDotNetCoreSoluiton.sln add MyLibrary.Test\MyLibrary.Test.csproj`  
`dotnet add MyLibrary.Test\MyLibrary.Test.csproj reference MyLibrary/MyLibrary.csproj`  

* Install Moq from [NuGet](https://www.nuget.org/):  
`dotnet add MyLibrary.Test\MyLibrary.Test.csproj package moq`  

* Run and debug xUnit test case:  
  It is a built-in function.  

* Run all the xUnit projects in the solution:   
`dotnet test MyFirstDotNetCoreSoluiton.sln`  
`dotnet test MyLibrary.Test\MyLibrary.Test.csproj`  

* List all project in solution:  
`dotnet sln MyFirstDotNetCoreSoluiton.sln list`  

* Remove a project from solution:  
`dotnet sln MyFirstDotNetCoreSoluiton.sln remove MyLibrary\MyLibrary.csproj`  

***  
Example code: [MyFirstDotNetCoreSoluiton](https://github.com/IGabriel/self-learning-v1/tree/master/MyFirstDotNetCoreSoluiton)  

***
### References
* [Using .NET Core in Visual Studio Code](https://code.visualstudio.com/docs/other/dotnet)  
* [Working with C#](https://code.visualstudio.com/docs/languages/csharp)  
* [dotnet command](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet?tabs=netcore21)  
* [Desktop .NET Framework](https://github.com/OmniSharp/omnisharp-vscode/wiki/Desktop-.NET-Framework)  


dotnet sln .\EncryptedClientServer.sln remove .\Common\Common.csproj
dotnet remove .\ClientConsole\ClientConsole.csproj reference .\EncryptedClient\EncryptedClient.csproj