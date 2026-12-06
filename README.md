# How to export appointments to Excel in Blazor Scheduler

This quick-start project demonstrates how to export appointments and calendar data from the [Blazor Scheduler](https://www.syncfusion.com/scheduler-sdk/blazor-scheduler) to Excel format. It showcases implementing export functionality with customization options, enabling users to efficiently archive, share, and manage scheduling data through Excel workbooks in Blazor applications.

## Getting Started

This sample demonstrates the Export to Excel functionality of the Blazor Scheduler component. You can export events with all their properties, custom fields, and resource information directly to Excel format for reporting and data analysis purposes.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (Wasm/Server -> `Scheduler_Excel_Export.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (Wasm/Server -> `Scheduler_Excel_Export.csproj`) file is located.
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

- **Framework documentation**: https://blazor.syncfusion.com/documentation/introduction
- **Scheduler component**: https://help.syncfusion.com/scheduler-sdk/blazor/schedule/getting-started-with-server-app
- **Export feature**: https://help.syncfusion.com/scheduler-sdk/blazor/schedule/exporting#excel-exporting
- **Online example**: https://blazor.syncfusion.com/demos/scheduler/export-to-excel?theme=fluent2