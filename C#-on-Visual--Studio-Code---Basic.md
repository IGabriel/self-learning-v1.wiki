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
* On window file resource explorer, open context menu and select  **Open with Code**

***
### dotnet.exe
Can be run on cmd, PowerShell and Visual Studio Code Terminal  
* Create subfolder "MySoluiton", and create a solution file "MySoluiton.sln" in the subfolder:   
`dotnet new sln -o MySolution`  

* Create subfolder "MyConsole", and create C# console project in the subfolder:  
`dotnet new console -o MyConsole`  

* Add a exists project into solution:  
`dotnet sln MySolution.sln add MyConsole/MyConsole.csproj`

