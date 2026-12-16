# Stimulsoft Reports.WPF FAQ

Quick answers for developers integrating Stimulsoft Reports into WPF applications.

---

## Table of Contents

1. [How do I install Stimulsoft Reports.WPF?](#1-how-do-i-install-stimulsoft-reportswpf)
2. [How to activate the license?](#2-how-to-activate-the-license)
3. [How to show a report in the Viewer?](#3-how-to-show-a-report-in-the-viewer)
4. [How to connect data to a report from code?](#4-how-to-connect-data-to-a-report-from-code)
5. [How to create a report at runtime?](#5-how-to-create-a-report-at-runtime)
6. [How to access variables?](#6-how-to-access-variables)
7. [How to export a report from code?](#7-how-to-export-a-report-from-code)
8. [How to print a report from code?](#8-how-to-print-a-report-from-code)
9. [How to run the report designer?](#9-how-to-run-the-report-designer)
10. [How to localize the user interface?](#10-how-to-localize-the-user-interface)
11. [How to use business objects in a report?](#11-how-to-use-business-objects-in-a-report)
12. [How to connect JSON data from code?](#12-how-to-connect-json-data-from-code)

---

## 1. How do I install Stimulsoft Reports.WPF?

Install via NuGet Package Manager in Visual Studio:

**Package Manager Console:**
```powershell
Install-Package Stimulsoft.Reports.Wpf
```

**.NET CLI:**
```bash
dotnet add package Stimulsoft.Reports.Wpf
```

Or search for `Stimulsoft.Reports.Wpf` in the NuGet UI inside Visual Studio.

**Windows targets:** .NET Framework 4.6.2 and 4.7.2, plus .NET 6, 8 and 10 for Windows. The minimum .NET Framework version is 4.6.2. For a new WPF application, target `net10.0-windows`.

After installation add the using directives you need:
```csharp
using Stimulsoft.Report;
using Stimulsoft.Report.Components;
using Stimulsoft.Base;
```

---

## 2. How to activate the license?

Set `STIMULSOFT_LICENSE_KEY` in the process environment. Run this code once in the application startup handler before creating the first window. Leave the variable unset to run the trial.

```csharp
// 1. Key string
var key = System.Environment.GetEnvironmentVariable("STIMULSOFT_LICENSE_KEY");
if (!string.IsNullOrWhiteSpace(key))
    Stimulsoft.Base.StiLicense.Key = key;

// 2. License file
// Stimulsoft.Base.StiLicense.LoadFromFile("license.key");

// 3. Stream
// using (var stream = System.IO.File.OpenRead("license.key"))
//     Stimulsoft.Base.StiLicense.LoadFromStream(stream);
```

Use only one method. Keep license files outside public directories. See your [Stimulsoft account](https://devs.stimulsoft.com/).

---

## 3. How to show a report in the Viewer?

There are two approaches — a dialog window or an embedded viewer control.

**Dialog window in a standalone WPF application**

Run this entry point on the UI thread, with `Reports/SimpleList.mrt` relative to the working directory. The argument `true` keeps the standalone process alive until the dialog closes.
```csharp
using System;
using Stimulsoft.Report;

class Program
{
    [STAThread]
    static void Main()
    {
        var report = new StiReport();
        report.Load(@"Reports\SimpleList.mrt");
        report.CalculationMode = StiCalculationMode.Interpretation;
        report.ShowWithWpf(true);
    }
}
```

`ShowWithWpf()` automatically renders the report and opens it in a separate viewer window.

**Embedded viewer control in XAML:**

Add the namespace to your window:
```xml
<Window xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:wpfViewer="schemas-stimulsoft-com:wpf-viewer">

    <wpfViewer:StiWpfViewerControl Name="StiWpfViewerControl1" />
</Window>
```

Assign the report from code-behind:
```csharp
var report = new StiReport();
report.Load(@"Reports\SimpleList.mrt");
report.Render();
StiWpfViewerControl1.Report = report;
```

When using the embedded control, call `report.Render()` explicitly before assigning.

**Show with Ribbon GUI:**
```csharp
report.ShowWithWpfRibbonGUI();
```

---

## 4. How to connect data to a report from code?

**From XML files:**
```csharp
var report = new StiReport();
report.Load(@"Reports\TwoSimpleLists.mrt");

report.Dictionary.Databases.Clear();

var data = new DataSet();
data.ReadXmlSchema(@"Data\Demo.xsd");
data.ReadXml(@"Data\Demo.xml");
report.RegData("Demo", data);

report.ShowWithWpf(true);
```

**From JSON files:**
```csharp
var report = new StiReport();
report.Load(@"Reports\TwoSimpleLists.mrt");

report.Dictionary.Databases.Clear();

var dataSet = StiJsonToDataSetConverterV2.GetDataSetFromFile(@"Data\Demo.json");
report.RegData("Demo", dataSet);

report.ShowWithWpf(true);
```

Call `report.Dictionary.Databases.Clear()` to remove connections defined in the template before registering your data.

---

## 5. How to create a report at runtime?

```csharp
using Stimulsoft.Base.Drawing;
using Stimulsoft.Report;
using Stimulsoft.Report.Components;

var data = new DataSet();
data.ReadXmlSchema(@"Data\Demo.xsd");
data.ReadXml(@"Data\Demo.xml");

var report = new StiReport();
report.RegData(data);
report.Dictionary.Synchronize();

var page = report.Pages[0];

// Create HeaderBand
var headerBand = new StiHeaderBand();
headerBand.Height = 0.5;
headerBand.Name = "HeaderBand";
page.Components.Add(headerBand);

var headerText = new StiText(new RectangleD(0, 0, 5, 0.5));
headerText.Text = "CompanyName";
headerText.HorAlignment = StiTextHorAlignment.Center;
headerText.Name = "HeaderText";
headerText.Brush = new StiSolidBrush(System.Drawing.Color.LightGreen);
headerBand.Components.Add(headerText);

// Create DataBand
var dataBand = new StiDataBand();
dataBand.DataSourceName = "Customers";
dataBand.Height = 0.5;
dataBand.Name = "DataBand";
page.Components.Add(dataBand);

var dataText = new StiText(new RectangleD(0, 0, 5, 0.5));
dataText.Text = "{Line}.{Customers.CompanyName}";
dataText.Name = "DataText";
dataBand.Components.Add(dataText);

// Create FooterBand
var footerBand = new StiFooterBand();
footerBand.Height = 0.5;
footerBand.Name = "FooterBand";
page.Components.Add(footerBand);

var footerText = new StiText(new RectangleD(0, 0, 5, 0.5));
footerText.Text = "Count - {Count()}";
footerText.HorAlignment = StiTextHorAlignment.Right;
footerText.Name = "FooterText";
footerText.Brush = new StiSolidBrush(System.Drawing.Color.LightGreen);
footerBand.Components.Add(footerText);

report.ShowWithWpf(true);
```

---

## 6. How to access variables?

Variables are defined in the report designer. Load the template in interpretation mode, then set the values before opening the viewer:

```csharp
var report = new StiReport();
report.Load(@"Reports\Variables.mrt");

report.CalculationMode = StiCalculationMode.Interpretation;

report["Name"] = TextBoxName.Text;
report["Surname"] = TextBoxSurname.Text;
report["Email"] = TextBoxEmail.Text;
report["Address"] = TextBoxAddress.Text;
report["Sex"] = RadioButtonMale.IsChecked.GetValueOrDefault();

report.ShowWithWpf(true);
```

Variable names are case-sensitive and must match the names defined in the report template.

---

## 7. How to export a report from code?

Always call `Render()` before exporting.

```csharp
var report = new StiReport();
report.Load(@"Reports\TwoSimpleLists.mrt");
report.Render();

// Export to a MemoryStream
var stream = new MemoryStream();
report.ExportDocument(StiExportFormat.Pdf, stream);

// Save to a file using SaveFileDialog
var dialog = new SaveFileDialog { Filter = "PDF (*.pdf)|*.pdf" };
if (dialog.ShowDialog() == true)
{
    File.WriteAllBytes(dialog.FileName, stream.ToArray());
}
```

**Common export formats:**

| Format | Constant |
|--------|----------|
| PDF | `StiExportFormat.Pdf` |
| Excel 2007+ | `StiExportFormat.Excel` |
| Word 2007+ | `StiExportFormat.Word` |
| PNG image | `StiExportFormat.ImagePng` |
| Text | `StiExportFormat.Text` |

---

## 8. How to print a report from code?

```csharp
var report = new StiReport();
report.Load(@"Reports\TwoSimpleLists.mrt");
report.PrintWithWpf();
```

`PrintWithWpf()` automatically renders the report and opens the WPF print dialog.

---

## 9. How to run the report designer?

There are two approaches — a dialog window or an embedded designer control.

**Dialog window — `DesignV2WithWpf()`:**
```csharp
using Stimulsoft.Report.Design;
using Stimulsoft.Report.WpfDesign;

// Register once at application startup.
StiWpfDesigner.SavingReport += (sender, args) =>
{
    if (args.EventSource == StiSaveEventSource.SaveAs) return;
    var current = ((IStiDesignerBase)sender).Report;
    current.Save("Edited.mrt");
    args.Processed = true;
};

// Run this in the command that opens the designer.
var report = new StiReport();
report.Load(@"Reports\SimpleList.mrt");
report.DesignV2WithWpf();
```

**Embedded designer control in XAML:**

Add the namespace to your window:
```xml
<Window xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:WpfDesign="clr-namespace:Stimulsoft.Client.Designer;assembly=Stimulsoft.Client.Designer">

    <WpfDesign:StiDesignerControl Name="StiDesignerControl1" />
</Window>
```

Assign the report from code-behind:
```csharp
// New report
StiDesignerControl1.Report = new StiReport();

// Or load an existing template
var report = new StiReport();
report.Load(@"Reports\SimpleList.mrt");
StiDesignerControl1.Report = report;
```

---

## 10. How to localize the user interface?

Load a localization XML file before opening the viewer or designer:

```csharp
StiOptions.Localization.Load(fileName);

// Then open the viewer or designer
report.ShowWithWpf(true);
// or
report.DesignV2WithWpf();
```

Stimulsoft provides localization files for many languages. Place localization XML files in your application directory and load the desired one at startup.

---

## 11. How to use business objects in a report?

Use the model classes in the `Objects` folder of the [Using Business Objects in the Report sample](https://github.com/stimulsoft/Samples-Reports.WPF). Import `Using_Business_Objects_in_the_Report`. Keep the model types and the templates together. A compiled template can reference those types by their original namespace.

**Register IEnumerable collections:**
```csharp
var report = new StiReport();
report.RegData("EmployeeIEnumerable", CreateBusinessObjectsIEnumerable.GetEmployees());
report.Load(@"Reports\BusinessObjects_IEnumerable.mrt");
report.ShowWithWpf(true);
```

**Register ITypedList collections:**
```csharp
var report = new StiReport();
report.RegData("EmployeeITypedList", CreateBusinessObjectsITypedList.GetEmployees());
report.Load(@"Reports\BusinessObjects_ITypedList.mrt");
report.ShowWithWpf(true);
```

**Using LINQ queries:**
```csharp
var items = GetItems();
var query = from i in items
            where i.Price > 9.99
            orderby i.Price
            select i;

var report = new StiReport();
report.RegBusinessObject("MyData", "MyData", query);
report.Load(@"Reports\LinqReport.mrt");
report.ShowWithWpf(true);
```

`RegData()` works with any `IEnumerable` or `ITypedList`. For LINQ results use `RegBusinessObject()`.

---

## 12. How to connect JSON data from code?

```csharp
using Stimulsoft.Base;

var dataSet = StiJsonToDataSetConverterV2.GetDataSetFromFile(@"Data\Demo.json");

var report = new StiReport();
report.Load(@"Reports\TwoSimpleLists.mrt");
report.Dictionary.Databases.Clear();
report.RegData("Demo", dataSet);
report.ShowWithWpf(true);
```

`StiJsonToDataSetConverterV2` automatically converts a JSON file into a `DataSet` with typed columns, ready for use in any report.

---

*For more details see the [code samples on GitHub](https://github.com/stimulsoft/Samples-Reports.WPF).*
