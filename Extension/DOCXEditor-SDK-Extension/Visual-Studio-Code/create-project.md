---
layout: post
title: Create DOCX Projects Using Extension Templates | Syncfusion
description: Learn here about how to create a Syncfusion DOCX Editor SDK application using the Syncfusion DOCX Editor SDK Extension for Visual Studio Code.
platform: extension
control: Syncfusion Extensions
documentation: ug
---

# Creating a Syncfusion® DOCX Editor SDK application

Syncfusion® provides the DOCX Editor SDK Template Studio in Visual Studio Code, which allows you to create a Syncfusion application based on the selected platform (Blazor or .NET MAUI) using the Syncfusion® DOCX Editor SDK component. The Syncfusion® application is created with the required Syncfusion® NuGet references, namespaces, styles, and component render code. The Template Studio provides an easy-to-use project wizard that walks you through the process of creating an application with the Syncfusion® DOCX Editor SDK component.

N> DOCX Editor SDK project templates from `v33.1.44` are supported by the Syncfusion® Visual Studio Code project template. Ensure your extension is updated to this version or later.

The instructions below assist you in creating **Syncfusion® DOCX Editor SDK Applications** using **Visual Studio Code**:

1. Open a folder or workspace in Visual Studio Code where the new project will be created, then open the command palette by pressing **Ctrl+Shift+P**. Search for the word **Syncfusion** in the Visual Studio Code palette to get the templates provided by Syncfusion®.

    ![CreateProjectPalette](images/CreateProjectPalette.png)

2. Select **Syncfusion DOCX Editor SDK Template Studio: Launch**, then press the **Enter** key. The Template Studio wizard for configuring the Syncfusion® DOCX Editor SDK app will be launched. Provide the Project name and Project path.

    ![TemplateStudioWizard](images/ProjectLocationName1.png)

3. Select either **Next** or the **Platform** tab. Syncfusion® DOCX Editor SDK platform types will be displayed. Select the platform to add the Syncfusion® DOCX Editor SDK component.

    ![TemplateStudioWizard](images/PlatformSelection.png)

4. Based on the platform selection, choose the configurations and create the respective application to add the Syncfusion® DOCX Editor SDK component.

    - Blazor Platform:

        - **Project Type section**

            Choose one of the Syncfusion® Blazor application types based on the version of the .NET SDK you are using.

            | .NET SDK version | Supported Syncfusion Blazor Application Type |
            | ---------------- | -------------------------------------------- |
            | [.NET 11.0](https://dotnet.microsoft.com/en-us/download/dotnet/11.0), [.NET 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), [.NET 9.0](https://dotnet.microsoft.com/en-us/download/dotnet/9.0), [.NET 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) | Syncfusion Blazor Web App |
            | [.NET 11.0](https://dotnet.microsoft.com/en-us/download/dotnet/11.0), [.NET 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), [.NET 9.0](https://dotnet.microsoft.com/en-us/download/dotnet/9.0), [.NET 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) | Syncfusion Blazor WebAssembly App |

            In the **Syncfusion Blazor Web App** application type, you can configure the following options:

            <table>
            <tbody>
            <tr>
            <td>
            <a href="https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes?view=aspnetcore-8.0#render-modes" rel="nofollow" aria-label="Select the Interactive Type">Interactivity type</a>
            </td>
            <td>
            Server, WebAssembly, Auto (Server and WebAssembly)
            </td>
            </tr>
            <tr>
            <td>
            <a href="https://learn.microsoft.com/en-us/aspnet/core/blazor/tooling?view=aspnetcore-8.0&pivots=windows" rel="nofollow" aria-label="Select the Interactive Location">Interactivity location</a>
            </td>
            <td>
            Global, Per page/component
            </td>
            </tr>
            </tbody>
            </table>

            ![WebAppTemplate](images/WebAppType1.png)

            In the **Syncfusion Blazor WebAssembly App** application type, you can choose Progressive Web Application.

            ![ProjectType](images/WebAppAssembly.png)

        - **Configuration section**

            Click **Next** or the **Configuration** tab to load the Configuration section. You can choose the required .NET version (.NET 11.0, .NET 10.0, .NET 9.0, or .NET 8.0), themes, and the Blazor Web App or Blazor WebAssembly application type.

            If you choose the **Blazor Web App** application type, you can customize the Interactivity type and Interactivity location options.

            ![WebAppConfiguration](images/WebApp.png)

            If you choose the **Blazor WebAssembly App** application type, you can customize the Progressive Web Application option.

            ![WASMConfiguration](images/WebAssembly.png)

            **Project details section**

            You can change the configuration details below in the Project Details section to change the application type or change the configurations.

            ![ProjectDetails](images/ProjectDetailsRightSide.png)

            Click the **Create** button. The Syncfusion® DOCX Editor SDK Blazor application has been created. The created Syncfusion® DOCX Editor SDK Blazor app has the Syncfusion NuGet packages, styles, and the render code for the Syncfusion® DOCX Editor SDK component.

    - .NET MAUI Platform

        - **Configuration section**

            You can select the required .NET version (.NET 10.0 or .NET 11.0) and themes.

            ![Configuration](images/ConfigMaui.png)

            Click the **Create** button. The Syncfusion® DOCX Editor SDK .NET MAUI application has been created and has the Syncfusion NuGet packages, styles, and the render code for the Syncfusion® DOCX Editor SDK component.

5. You can run the application to see the Syncfusion® component. Press **F5** or go to **Run > Start Debugging**. If F5 is not configured, you can run from the terminal with `dotnet run`.

     ![Readme](images/RunProject.png)

7. The Syncfusion® DOCX Editor SDK application configures with the most recent Syncfusion® DOCX Editor SDK NuGet package version, selected style, namespaces, and component render code for the Syncfusion® component.

8. If you installed the trial setup or NuGet packages from nuget.org, you must register the Syncfusion® license key to your application since Syncfusion® introduced the licensing system from 2018 Volume 2 (v16.2.0.41) Essential Studio® release. Navigate to the [help topic](https://help.syncfusion.com/common/essential-studio/licensing/license-key#how-to-generate-syncfusion-license-key) to generate and register the Syncfusion® license key to your application. Refer to this [UG](https://blazor.syncfusion.com/documentation/getting-started/license-key/overview) topic to understand the licensing details in Essential Studio® for DOCX Editor SDK.

## Syncfusion® integration

The Syncfusion® DOCX Editor SDK Blazor application is configured with the latest Syncfusion® DOCX Editor SDK NuGet packages, styles, namespaces, and component render code for the Syncfusion® DOCX Editor SDK component, which are added in the created application.

### Blazor

- ## NuGet Packages

    The NuGet package will be added as NuGet references for all application types.

    ![NuGetPackage](images/NuGetPackage.png)

- ## Style

    The selected theme is added from Syncfusion® NuGet and its reference at these locations in the DOCX Editor SDK application.

    | Application type  | File location  |
    |---|---|
    | Syncfusion Blazor Web App | ~/Components/App.razor |
    | Syncfusion Blazor WebAssembly App (Progressive Web Application) | {Client Project location}/wwwroot/index.html  |
    | Syncfusion Blazor WebAssembly App  | {Project location}/wwwroot/index.html|

    ![CDNLink](images/CDNLink.png)

- ## Component render code

    The Syncfusion® DOCX Editor SDK component render code is in the Razor files in the pages folder. The render code is updated in these Razor files.

    ![FilesAdded](images/FileChange.png)

### .NET MAUI

-  ## NuGet Packages

    The NuGet package will be added as NuGet references for all application types.

    ![NuGetPackage](images/NuGetPackageMaui.png)

- ## Style

    The selected theme is added from Syncfusion® NuGet and its reference in Spreadsheet Editor SDK application.

    ![Theme](images/Themes-Maui.png)


- ## Component render code

    The Syncfusion® Spreadsheet Editor SDK component render code is in the XAML file.

    ![FilesAdded](images/FileChangeMaui.png)