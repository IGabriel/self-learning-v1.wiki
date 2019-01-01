### Prerequisite
Download and install [Visual Studio Code](https://code.visualstudio.com).  
Download and install [.Net Core](https://dotnet.microsoft.com/).   
Download and install [Azure Functions Core Tools](https://github.com/Azure/azure-functions-core-tools), there are two [approaches](https://github.com/Azure/azure-functions-core-tools/blob/master/README.md#windows):      
* [npm](https://www.npmjs.com/):  
  * download and install [Node.js](https://nodejs.org/en/download/)   
  * Check Node.js version by cmdlet: `node -v`  
  * Check npm version by cmdlet: `npm -v`  
  * Run the cmdlet to install Azure Functions Core Tools： `npm i -g azure-functions-core-tools --unsafe-perm true`
* [chocolatey](https://chocolatey.org/)  
  * Run PowerShell.exe as administrator  
  * Paste the text into your shell and press Enter: `Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))`  
  * Check chocolatey version by cmdlet: `choco-v`  
  * Run the cmdlet ton install Azure Functions Core Tools： `choco install azure-functions-core-tools`  

Run Visual Studio code, install the extensions:  
> [C#](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp)  
> [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp)  
> [C# XML Documentation Comments](https://marketplace.visualstudio.com/items?itemName=k--kato.docomment)  
> [Code Runner](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner)  
> [Azure Functions for Visual Studio Code ](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions)  
***
### Create, run and publish Azure function
[Create an Azure Functions project](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code#create-an-azure-functions-project)  
[Create an HTTP triggered function](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code#create-an-http-triggered-function)  
[Test the function locally](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code#test-the-function-locally)  
[Sign in to Azure](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code#sign-in-to-azure)  
[Publish the project to Azure](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code#publish-the-project-to-azure)  
[Test your function in Azure](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code#test-your-function-in-azure)  
***  
Example code:  
[AzureFunctionLearning](https://github.com/IGabriel/AzureFunctionLearning)  

***  
### Reference  
* [Create your first function using Visual Studio Code](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code)
