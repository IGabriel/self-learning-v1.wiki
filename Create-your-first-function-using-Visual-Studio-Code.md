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
### Sign in to Azure  
In Visual Studio Code, select the Azure logo to display the Azure: Functions area  
![select the Azure logo](https://github.com/IGabriel/self-learning-v1/blob/master/Wiki/Create%20your%20first%20function%20using%20Visual%20Studio%20Code/select%20the%20Azure%20logo.png)  
Click "Sign in to Azure"  
When prompted on lower right corner, select **Copy & Open**  
Paste the copied code in the **Device Login** page, verify the sign in for Visual Studio Code, then select **Continue**.  
Complete the sign in using your Azure account credentials. After you have successfully signed in, you can close the browser.  
***  
### Create an Azure Functions project
***

### Reference  
* [Create your first function using Visual Studio Code](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-vs-code)
