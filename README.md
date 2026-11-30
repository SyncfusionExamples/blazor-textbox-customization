# Blazor TextBox Customization

A comprehensive guide to customizing the [Blazor TextBox](https://www.syncfusion.com/blazor-components/blazor-textbox) component with validation, tooltips, and custom behaviors.

## Overview

This project showcases how to create sophisticated TextBox components in Blazor with advanced customization options. It includes a custom `CustomTextbox` component that encapsulates validation logic, data binding, and interactive features like tooltips and error messaging.

### Features

- **Custom TextBox Component** - Reusable wrapper around SfTextBox with built-in validation
- **Real-Time Validation** - Data annotations with immediate error feedback
- **Tooltip Integration** - Contextual validation messages displayed on hover
- **Two-Way Data Binding** - Seamless integration with Blazor EditForm
- **Multiline Support** - Configurable single-line and textarea modes
- **Length Constraints** - Min/max length validation with HTML5 attributes
- **Readonly Mode** - Display-only input state for non-editable scenarios
- **Placeholder Customization** - User-friendly hint text configuration
- **EditContext Cascading** - Full form-level validation awareness

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## Run with Visual Studio

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`TextBoxCustomization.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `TextBoxCustomization.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Blog reference** : https://www.syncfusion.com/blogs/post/blazor-textbox-customization-a-complete-guide

**Documentation**: https://blazor.syncfusion.com/documentation/textbox/how-to/create-custom-component-with-validation

**Online examples**: https://blazor.syncfusion.com/demos/textbox/forms-validation?theme=fluent2
