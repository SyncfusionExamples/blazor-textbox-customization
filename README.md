# Blazor TextBox Customization

A comprehensive guide to customizing the [Blazor TextBox](https://www.syncfusion.com/blazor-components/blazor-textbox) component with validation, tooltips, and custom behaviors.

## Overview

This project showcases how to create sophisticated TextBox components in Blazor with advanced customization options. It includes a custom `CustomTextbox` component that encapsulates validation logic, data binding, and interactive features like tooltips and error messaging.

### Features

- **Custom TextBox Component** — Reusable wrapper around SfTextBox with built-in validation
- **Real-Time Validation** — Data annotations with immediate error feedback
- **Tooltip Integration** — Contextual validation messages displayed on hover
- **Two-Way Data Binding** — Seamless integration with Blazor EditForm
- **Multiline Support** — Configurable single-line and textarea modes
- **Length Constraints** — Min/max length validation with HTML5 attributes
- **Readonly Mode** — Display-only input state for non-editable scenarios
- **Placeholder Customization** — User-friendly hint text configuration
- **EditContext Cascading** — Full form-level validation awareness

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) or later
* [Visual Studio Code](https://code.visualstudio.com/)

## Getting started

### Clone the repository

```bash
git clone https://github.com/SyncfusionExamples/blazor-textbox-customization.git
cd blazor-textbox-customization
```

### Run with Visual Studio

1. Open the solution file using Visual Studio 2022 or later.
2. Restore the NuGet packages by rebuilding the solution.
3. Build the project to ensure there are no compilation errors.
4. Run the project.

### Run with .NET CLI

```bash
# Restore dependencies
dotnet restore

# Run the project
dotnet run
```

## References

**Blog reference** : https://www.syncfusion.com/blogs/post/blazor-textbox-customization-a-complete-guide.aspx

**Documentation**: https://blazor.syncfusion.com/documentation/textbox/how-to/create-custom-component-with-validation

**Online examples**: https://blazor.syncfusion.com/demos/textbox/forms-validation?theme=fluent2
