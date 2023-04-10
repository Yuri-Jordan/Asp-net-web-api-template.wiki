1. Install .NET Core SDK: The .NET Core SDK is required to build and run ASP.NET Core applications. You can download the latest version of the SDK from the official .NET Core website (https://dotnet.microsoft.com/download). On this project was used the [version 6](https://dotnet.microsoft.com/en-us/download/dotnet/6.0). Follow the installation instructions for your platform.

2. Install an Integrated Development Environment (IDE): Although you can create ASP.NET Core applications using any text editor, using an IDE can simplify the development process. Microsoft provides a free IDE called [Visual Studio Code](https://code.visualstudio.com/Download), which is available for Windows, Linux, and macOS, or [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/).

3. Install C# extension for Visual Studio Code: If you're using Visual Studio Code, you'll need to install the C# extension to support C# development. To install the extension, open Visual Studio Code, go to the Extensions view, and search for "C#".

4. Create a new ASP.NET Core API project: You can create a new ASP.NET Core API project using the dotnet command-line tool or through Visual Studio Code. To create a new project using the dotnet tool, open a command prompt or terminal window and run the following command:
`dotnet new webapi -n BooksApi
`
This will create a new ASP.NET Core API project named "BooksApi".

5. Open the project in an IDE: If you're using Visual Studio Code, you can open the project by selecting "File" > "Open Folder" and selecting the project folder. If you're using another IDE, you can open the project by selecting "Open" or "Import" and navigating to the project folder.

6. Run the project: You can run the ASP.NET Core API project by navigating to the project folder in a command prompt or terminal window and running the following command:
`dotnet run
`
This will build and run the API, which you can then access by navigating to ``{{the url's port is generated randomly by Asp Net in: launchSettings.json/profiles/applicationUrl}}/weatherforecast`` in your web browser.

Congratulations, you have now set up your development environment for ASP.NET Core API! You can now start building your API by adding controllers, models, and middleware.