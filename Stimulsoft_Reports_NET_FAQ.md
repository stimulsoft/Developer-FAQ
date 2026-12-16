# Stimulsoft Reports.NET FAQ

Quick answers for developers integrating Stimulsoft Reports.NET into WinForms applications.

---

## Table of Contents

1. [How do I install Stimulsoft Reports.NET?](#1-how-do-i-install-stimulsoft-reportsnet)
2. [How to activate the license?](#2-how-to-activate-the-license)
3. [How to save/load a report?](#3-how-to-saveload-a-report)
4. [How to load a DataSet XSD schema?](#4-how-to-load-a-dataset-xsd-schema)
5. [How to render a report?](#5-how-to-render-a-report)
6. [How to access variables?](#6-how-to-access-variables)
7. [How to attach data to a report?](#7-how-to-attach-data-to-a-report)
8. [How to run the report designer?](#8-how-to-run-the-report-designer)
9. [How to save/load a rendered report?](#9-how-to-saveload-a-rendered-report)
10. [How to print a report without preview?](#10-how-to-print-a-report-without-preview)
11. [How to export a report to PDF, Excel, Word?](#11-how-to-export-a-report-to-pdf-excel-word)
12. [How to connect JSON data from code?](#12-how-to-connect-json-data-from-code)

---

## 1. How do I install Stimulsoft Reports.NET?

Install via NuGet Package Manager in Visual Studio:

**Package Manager Console:**
```powershell
Install-Package Stimulsoft.Reports.Net
```

**.NET CLI:**
```bash
dotnet add package Stimulsoft.Reports.Net
```

Or search for `Stimulsoft.Reports.Net` in the NuGet UI inside Visual Studio.

**Windows targets:** .NET Framework 4.6.2 and 4.7.2, plus .NET 6, 8 and 10 for Windows. For a new WinForms application, target `net10.0-windows`. The minimum .NET Framework version is 4.6.2. Retarget older projects before upgrading.

After installation add the using directives you need:
```csharp
using Stimulsoft.Report;
using Stimulsoft.Report.Components;
using Stimulsoft.Report.Viewer;
using Stimulsoft.Base;
```

---

## 2. How to activate the license?

Set `STIMULSOFT_LICENSE_KEY` in the process environment. Run this code once in the desktop entry point before creating the first form. Leave the variable unset to run the trial.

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

## 3. How to save/load a report?

**Save a report template:**
```csharp
StiReport report = new StiReport();
report.Save("report.mrt");
```

**Load a report template:**
```csharp
StiReport report = new StiReport();
report.Load("report.mrt");
```

Report templates are stored as `.mrt` files (XML or JSON). These are design-time files — they contain the layout but no rendered data.

---

## 4. How to load a DataSet XSD schema?

Use the `ImportXMLSchema` method to import an XSD schema into the report dictionary:

```csharp
StiReport report = new StiReport();

DataSet dataSet = new DataSet("Test");
dataSet.ReadXmlSchema("dataset.xsd");

report.Dictionary.ImportXMLSchema(dataSet);
```

This registers the schema structure in the report so it is available in the designer's data source list.

---

## 5. How to render a report?

**Open a modal preview from a standalone WinForms application**

Place `report.mrt` in the working directory. Use this entry point in a WinForms project without another `Main` method.
```csharp
using System;
using Stimulsoft.Report;

class Program
{
    [STAThread]
    static void Main()
    {
        StiReport report = new StiReport();
        report.Load("report.mrt");
        report.CalculationMode = StiCalculationMode.Interpretation;
        report.Show(true);
    }
}
```

`Show()` automatically calls `Render()` if the report has not been rendered yet.

**Render explicitly (when you need to do something with pages before display):**
```csharp
StiReport report = new StiReport();
report.Load("report.mrt");
report.Render();

// e.g. show in an embedded viewer control
stiViewerControl1.Report = report;
```

**Render asynchronously (non-blocking UI):**
```csharp
await report.RenderAsync();
```

---

## 6. How to access variables?

Variables are defined in the report designer. Use the exact names and data types defined in your template. For an interpreted report, set the values before rendering:

```csharp
StiReport report = new StiReport();
report.Load("Variables.mrt");
report.CalculationMode = StiCalculationMode.Interpretation;

// Set a variable
report["VariableName"] = "Value";

// Set typed values
report["StartDate"] = new DateTime(2024, 1, 1);
report["IsActive"]  = true;
report["Amount"]    = 1500.00m;

// Get a variable value
object value = report["VariableName"];
```

Variable names are case-sensitive and must match the names defined in the designer.

---

## 7. How to attach data to a report?

**From XML files:**
```csharp
DataSet dataSet = new DataSet();
dataSet.ReadXmlSchema("Demo.xsd");
dataSet.ReadXml("Demo.xml");

StiReport report = new StiReport();
report.RegData(dataSet);
```

**From JSON:**
```csharp
var dataSet = StiJsonToDataSetConverterV2.GetDataSetFromFile("Demo.json");

StiReport report = new StiReport();
report.RegData(dataSet);
```

**With a custom alias (when the template expects a specific name):**
```csharp
report.Dictionary.Databases.Clear(); // remove connections from the template
report.RegData("Demo", dataSet);     // register under the alias the template uses
```

**From business objects (C# collections):**
```csharp
IEnumerable<Customer> customers = GetCustomers();
report.RegData("Customers", customers);
```

---

## 8. How to run the report designer?

**Open an empty designer:**
```csharp
StiReport report = new StiReport();
report.Design();
```

**Open an existing template in the designer:**
```csharp
StiReport report = new StiReport();
report.Load("report.mrt");
report.Design();
```

**Handle the save event:**
```csharp
using Stimulsoft.Report.Design;

// Register once at application startup.
StiDesigner.SavingReport += (sender, args) =>
{
    if (args.EventSource == StiSaveEventSource.SaveAs) return;
    var current = ((IStiDesignerBase)sender).Report;
    current.Save("Edited.mrt");
    args.Processed = true;
};

// Run this in the command that opens the designer.
var report = new StiReport();
report.Load("report.mrt");
report.Design();
```

---

## 9. How to save/load a rendered report?

A rendered report (`.mdc`) stores the output pages — no data source is needed to display it again.

**Save a rendered report:**
```csharp
StiReport report = new StiReport();
report.Load("report.mrt");
report.Render();
report.SaveDocument("document.mdc");
```

**Load and display a previously rendered report:**
```csharp
StiReport report = new StiReport();
report.LoadDocument("document.mdc");
report.Show(true);
```

---

## 10. How to print a report without preview?

**Print from a template:** `Print()` may open a printer dialog. For unattended printing, explicitly select a printer and pass `false` for the dialog flag. The following Windows example writes to a PDF file using the Microsoft Print to PDF driver.
```csharp
StiReport report = new StiReport();
report.Load("report.mrt");
var settings = new System.Drawing.Printing.PrinterSettings {
    PrinterName = "Microsoft Print to PDF",
    PrintToFile = true,
    PrintFileName = System.IO.Path.GetFullPath("printed-template.pdf")
};
if (!settings.IsValid) throw new InvalidOperationException("PDF printer not installed.");
report.Print(false, settings);
```

**Print from a previously rendered document:** Reuse the `settings` object above, or pass it into the method that prints the document.
```csharp
StiReport report = new StiReport();
report.LoadDocument("document.mdc");
settings.PrintFileName = System.IO.Path.GetFullPath("printed-document.pdf");
report.Print(false, settings);
```

---

## 11. How to export a report to PDF, Excel, Word?

Always call `Render()` before exporting.

**Export to a file:**
```csharp
StiReport report = new StiReport();
report.Load("report.mrt");
report.Render();

report.ExportDocument(StiExportFormat.Pdf,        "report.pdf");
report.ExportDocument(StiExportFormat.Excel,  "report.xlsx");
report.ExportDocument(StiExportFormat.Word,   "report.docx");
report.ExportDocument(StiExportFormat.ImagePng,   "report.png");
```

**Export to a stream:**
```csharp
var stream = new MemoryStream();
report.ExportDocument(StiExportFormat.Pdf, stream);
stream.Seek(0, SeekOrigin.Begin);
// use the stream (send via HTTP, save to DB, etc.)
```

**Export asynchronously:**
```csharp
await report.ExportDocumentAsync(StiExportFormat.Pdf, "report.pdf");
```

**Common export formats:**

| Format | Constant |
|--------|----------|
| PDF | `StiExportFormat.Pdf` |
| Excel 2007+ | `StiExportFormat.Excel` |
| Word 2007+ | `StiExportFormat.Word` |
| PNG image | `StiExportFormat.ImagePng` |
| HTML | `StiExportFormat.Html` |
| CSV | `StiExportFormat.Csv` |
| Text | `StiExportFormat.Text` |
| RTF | `StiExportFormat.Rtf` |

---

## 12. How to connect JSON data from code?

```csharp
using Stimulsoft.Base;

var dataSet = StiJsonToDataSetConverterV2.GetDataSetFromFile("data.json");

StiReport report = new StiReport();
report.Load("report.mrt");
report.Dictionary.Databases.Clear();
report.RegData("Demo", dataSet);
report.Show(true);
```

`StiJsonToDataSetConverterV2` automatically converts a JSON file into a `DataSet` with typed columns, ready for use in any report.

---

*For more details see the [official documentation](https://www.stimulsoft.com/en/documentation/online/programming-manual/reports_net.htm) and [code samples on GitHub](https://github.com/stimulsoft/Samples-Reports.NET-for-WinForms).*
