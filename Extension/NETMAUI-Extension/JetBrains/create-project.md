---
layout: post
title: Create a Syncfusion® .NET MAUI Project in JetBrains Rider | Syncfusion®
description: Learn how to create a .NET MAUI application with Syncfusion® .NET MAUI components by using the Template Studio wizard in JetBrains Rider.
platform: extension
control: Syncfusion Extensions
documentation: ug
---

# Create a Syncfusion® .NET MAUI Project in JetBrains Rider

The Syncfusion® .NET MAUI Template Studio helps you build .NET MAUI applications with Syncfusion® components. It adds the required components, NuGet references, namespaces, and rendering code. In JetBrains Rider, you start it from the **New Solution** dialog, and a wizard guides you through choosing controls, features, and project settings.

N> Before you start, make sure the plugin is installed. Navigate to **File > Settings > Plugins > Installed** and confirm that **.NET MAUI Extensions - Syncfusion** is listed. If it is not installed, follow the steps in the [download and installation](download-and-installation.md) help topic.

## Create a project with the Syncfusion MAUI Template Studio wizard

1. Open JetBrains Rider and navigate to **File > New Solution**.

2. In the left pane, select **Syncfusion MAUI Template Studio** under the **Syncfusion** group.

    ![Syncfusion MAUI Templates in the New Solution dialog](images/Template.png)

3. Enter the **Solution name**, **Project name**, and **Solution directory**. Select **Create Git repository** if you want Rider to initialize a Git repository for the solution.

4. Click **Create**. The **Syncfusion® .NET MAUI Template Studio** wizard opens. Rider does not write any files until you click **Create** inside the wizard.

5. The **Controls** tab lists the available Syncfusion® .NET MAUI controls by category. Select **All Controls** to see every control, or select a category: **UI Component Suite**, **Grid SDK**, **Chart SDK**, **Scheduler SDK**, **Gantt SDK**, **Rich Text Editor SDK**, or **Diagram SDK**.

    ![Controls tab](images/Controls.png)

    N> Choose at least one control to enable the **Features** and **Configuration** tabs.

6. Click **Next** or the **Features** tab to load the features for the selected controls. Select a control in the left list to show its features.

    ![Features tab](images/Features.png)

7. Click **Next** or the **Configuration** tab to select the Version and Themes.

    ![Configuration tab](images/Configuration.png)

8. Click **Create**. The plugin validates your selections, closes the wizard, and shows the **Creating Syncfusion Maui Project...** progress in Rider. When generation completes, Rider opens the new solution with the selected controls and Syncfusion® NuGet package references.

    ![Project](images/Project.png)
    
    ![Project](images/Project1.png)


## Register the license key

If you installed the trial setup or NuGet packages from nuget.org, you must register the Syncfusion® license key in your application. Syncfusion® introduced the licensing system in the 2018 Volume 2 (v16.2.0.41) Essential Studio® release. The generated `App.xaml.cs` contains a commented registration line: uncomment it and add your key. Navigate to the [help topic](https://help.syncfusion.com/common/essential-studio/licensing/overview#how-to-generate-syncfusion-license-key) to generate and register the license key. Refer to this [blog](https://www.syncfusion.com/blogs/post/whats-new-in-2018-volume-2.aspx) post to understand the licensing changes.

