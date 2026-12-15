---
layout: post
title: Code Snippets - Spreadsheet Editor SDK Extension VS Code | Syncfusion
description: Learn here all about how to use code snippet utility of Syncfusion Spreadsheet Editor SDK Extension for Visual Studio Code and much more.
platform: extension
control: Syncfusion Extensions
documentation: ug
---

# Add Syncfusion® Spreadsheet Editor SDK component in VS Code

The Syncfusion® Spreadsheet Editor SDK code snippet utility for Visual Studio Code includes snippets for inserting a Syncfusion® Spreadsheet Editor SDK component with various features into the Blazor Application's Razor code editor and the .NET MAUI Application's XAML code editor.

N> The Syncfusion® Spreadsheet Editor SDK code snippet is available from Essential Studio® 2026 Volume 1 (`v33.1.44`).

## Add a Syncfusion® Spreadsheet Editor SDK component in the Blazor application

The instructions below guide you the process of using the Syncfusion® Spreadsheet Editor SDK code snippet in your Blazor application.

1. In Visual Studio Code, open an existing Spreadsheet Editor SDK Application or create a new Spreadsheet Editor SDK Application.

2. Open the razor file that you need and place the cursor in required place where you want to add Syncfusion® component.

3. You can find the Syncfusion® Spreadsheet Editor SDK component by typing the **sf** in the format shown below.

    ```
    sf<Syncfusion component name>-<Syncfusion component feature>
    For Example, sfword
    ```
4. Choose the Syncfusion® component and click the **Enter** or **Tab** key, the Syncfusion® Spreadsheet Editor SDK component will be added in the razor file.

    ![Code Snippet](images/codesnippet.gif)

5. After adding the Syncfusion® Spreadsheet Editor SDK component to the razor file, use the tab key to fill in the required values to render the component with data. You can find the comment section in the code snippet to see what values are required.

    ![Comment](images/Comment.png)

6. You can also find the Syncfusion® help link at the top of the added snippet to learn more about the new Syncfusion® Spreadsheet Editor SDK component feature.

    ![Help](images/Help.png)

## Configure Blazor application with Syncfusion Spreadsheet Editor SDK Component

The Syncfusion® Spreadsheet Editor SDK snippet simply inserts the code into the razor file. You must configure the Blazor application with Syncfusion® by installing the Syncfusion® Spreadsheet Editor SDK NuGet package, namespace, themes, and registering the Syncfusion® Spreadsheet Editor SDK Service. To configure, follow the steps below:

1. Open the Blazor application file and manually add the required Syncfusion® Spreadsheet Editor SDK individual NuGet package(s) for the Syncfusion® Spreadsheet Editor SDK component as a package reference. Refer to [this section](https://blazor.syncfusion.com/documentation/nuget-packages#benefits-of-using-individual-nuget-packages) to learn about the advantages of the individual NuGet packages. This NuGet package will be automatically restored when building the application.

    ![NuGet Package](images/NuGetPackage.png)

    N> Starting with Volume 1, 2026 (v33.1.44) release, Syncfusion® provides [individual NuGet packages](https://blazor.syncfusion.com/documentation/nuget-packages#syncfusionblazorspreadsheet) for our Syncfusion® Spreadsheet Editor SDK component. We highly recommend this new standard for your Spreadsheet Editor SDK production applications.

2. To render the Syncfusion® component in your application, open the **~/_Imports.razor** file and add the required Syncfusion® Spreadsheet Editor SDK namespace entries.

    ![Namespace](images/Namespace-Snippet.png)

3. Add the Syncfusion® Blazor [theme](https://blazor.syncfusion.com/documentation/appearance/themes) in the `<head>` element of the **~/Components/App.razor** page for Web App, in the `<head>` element of the **~/Pages/_Host.html** page for a server application, and in the `<head>` element of the **~/wwwroot/index.html** page for a client application.

    ![Themes](images/CDNLink.png)

4. Open the **~/Program.cs** file for Web App, server application, and client application, and then register the Syncfusion® Blazor Service.

    If you select an **Interactive render mode** as `WebAssembly` or `Auto`, you need to register the Syncfusion® Spreadsheet Editor SDK service in both **~/Program.cs** files of your Spreadsheet Editor SDK Web App.

    ![Syncfusion Configuration](images/Configuration-Snippet.png)

5. If you installed the trial setup or NuGet packages from nuget.org you must register the Syncfusion® license key to your application since Syncfusion® introduced the licensing system from 2018 Volume 2 (v16.2.0.41) Essential Studio® release. Navigate to the [help topic](https://help.syncfusion.com/common/essential-studio/licensing/overview#how-to-generate-syncfusion-license-key) to generate and register the Syncfusion® license key to your application. Refer to this [UG](https://help.syncfusion.com/document-processing/licensing/overview) topic for understanding the licensing details in Essential Studio® for Spreadsheet Editor SDK.

## Add Syncfusion® Spreadsheet Editor SDK component in the .NET MAUI applications

The Syncfusion® .NET MAUI Code Sample Utility for Visual Studio Code provides ready-to-use samples for easily inserting Syncfusion® Spreadsheet Editor SDK component into the XAML editor of your .NET MAUI application.

1. In Visual Studio Code, either open an existing .NET MAUI application or create a new .NET MAUI Application.

2. Open the XAML file you require and position the cursor where you want to add the Syncfusion® Spreadsheet Editor SDK component.

3. To access Syncfusion® Spreadsheet Editor SDK component, type the **sf** word in the specified format.

    ```
    sf<Syncfusion component name>-<Syncfusion component feature>
    For Example, sf-spreadsheet
    ```

4. Select the Syncfusion® Spreadsheet Editor SDK component and press the **Enter** or **Tab** key to add the Syncfusion® Spreadsheet Editor SDK component to the XAML file.

    ![Code Snippet](images/MAUI_CodeSnippets.gif)

5. After adding the Syncfusion® Spreadsheet Editor SDK component to the XAML file, instructions are included in the **TODO** section for your reference. This will guide you in determining whether to add the View Model file or to add only the namespace and NuGet entries to run the Syncfusion® component.

    ![Comment](images/MAUIComment.png)

6. You can also find a Syncfusion® help link at the top of the added sample to learn more about the new Syncfusion® .NET MAUI component feature.

    ![Help](images/MAUIHelp.png)

## Configure .NET MAUI application with Syncfusion® Spreadsheet Editor SDK Component

The Syncfusion® .NET MAUI snippet inserts code into the XAML file. However, you need to configure the .NET MAUI project with Syncfusion® by installing the Syncfusion® .NET MAUI NuGet package and adding the appropriate namespace. To configure, follow these steps:

1. Open your .NET MAUI project file and manually add the required Syncfusion® .NET MAUI NuGet package(s) as package references for the components you want to use. The package will be automatically restored during the build or save process.

    ![NuGet Package](images/MAUINuGetEntry.gif)

2. To integrate Syncfusion® Spreadsheet Editor SDK components into your application, open the XAML file and add the required Syncfusion® .NET MAUI namespace entries. Copy the relevant entry and paste it into your XAML file.

    ![Namespace](images/MAUINamespaceEntry.gif)

3. Open the **~/Program.cs** file and then register the Syncfusion® Service.

    ![NuGet Package](images/CSEntry.png)

4. Build the project to verify that the Syncfusion® .NET MAUI NuGet packages and namespace entries are correctly applied.
