# Stimulsoft Reports.WEB FAQ

Quick answers for developers integrating Stimulsoft Reports.WEB into ASP.NET Core MVC, Razor Pages, classic ASP.NET MVC and Web Forms applications.

---

## Table of Contents

1. [How do I install Stimulsoft Reports.WEB?](#1-how-do-i-install-stimulsoft-reportsweb)
2. [How to activate the license?](#2-how-to-activate-the-license)
3. [How to show a report in the Web Viewer?](#3-how-to-show-a-report-in-the-web-viewer)
4. [How to connect data to a report from code?](#4-how-to-connect-data-to-a-report-from-code)
5. [How to create a report at runtime?](#5-how-to-create-a-report-at-runtime)
6. [How to access variables?](#6-how-to-access-variables)
7. [How to export a report from code?](#7-how-to-export-a-report-from-code)
8. [How to print a report from code?](#8-how-to-print-a-report-from-code)
9. [How to customize the Web Viewer?](#9-how-to-customize-the-web-viewer)
10. [How to change the Viewer and Designer theme?](#10-how-to-change-the-viewer-and-designer-theme)
11. [How to use the Web Designer?](#11-how-to-use-the-web-designer)
12. [How to localize the Viewer and Designer?](#12-how-to-localize-the-viewer-and-designer)
13. [How to configure report caching?](#13-how-to-configure-report-caching)

---

## 1. How do I install Stimulsoft Reports.WEB?

Install via NuGet Package Manager in Visual Studio:

**Package Manager Console:**
```powershell
Install-Package Stimulsoft.Reports.Web
```

**ASP.NET Core CLI**

```bash
dotnet add package Stimulsoft.Reports.Web
```

**Supported targets:** .NET Framework 4.6.2 and 4.7.2 for Web Forms or classic MVC. Use .NET 6, 8 or 10 for ASP.NET Core MVC and Razor Pages. For new projects use .NET 10. The package includes the web designer assembly.

| Application | Viewer | Designer |
| --- | --- | --- |
| ASP.NET Core MVC or Razor Pages | StiNetCoreViewer | StiNetCoreDesigner |
| ASP.NET MVC on .NET Framework | StiMvcViewer | StiMvcDesigner |
| ASP.NET Web Forms | StiWebViewer | StiWebDesigner |

For Angular, React and Blazor integration see the [Angular FAQ](Stimulsoft_Reports_ANGULAR_FAQ.md), [React FAQ](Stimulsoft_Reports_REACT_FAQ.md) and [Blazor FAQ](Stimulsoft_Reports_BLAZOR_FAQ.md).

**Web Forms only:** register the assemblies in your ASPX pages:

```aspx
<%@ Register Assembly="Stimulsoft.Report.Web" Namespace="Stimulsoft.Report.Web" TagPrefix="cc1" %>
```

For the designer:

```aspx
<%@ Register Assembly="Stimulsoft.Report.WebDesign" Namespace="Stimulsoft.Report.Web" TagPrefix="cc1" %>
```

The ASPX markup, code-behind event handlers and control assignments below apply to Web Forms only. For MVC and Razor Pages, see the Viewer in question 3 and the Designer in question 11.

---

## 2. How to activate the license?

Set `STIMULSOFT_LICENSE_KEY` in the process environment. Run this code once in Program.cs before building the ASP.NET Core app, or in Application_Start for classic MVC and Web Forms. Leave the variable unset to run the trial.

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

## 3. How to show a report in the Web Viewer?

| Project | View a report | Edit and save a template |
| --- | --- | --- |
| ASP.NET Core MVC | [Viewer](#aspnet-core-mvc--viewer) | [Designer](#aspnet-core-mvc--designer) |
| Razor Pages | [Viewer](#razor-pages--viewer) | [Designer](#razor-pages--designer) |
| Classic ASP.NET MVC | [Viewer](#classic-aspnet-mvc--viewer) | [Designer](#classic-aspnet-mvc--designer) |
| Web Forms | [Viewer](#web-forms--viewer) | [Designer](#web-forms--designer) |

Choose one of the MVC or Razor Pages projects below. In its root, create `App_Data` and copy a trusted, self-contained template to `App_Data/Shapes.mrt`. Keep this folder outside the public web root. The viewer opens `Edited.mrt` after the [Designer](#11-how-to-use-the-web-designer) saves a copy.

### ASP.NET Core MVC — Viewer

Start with an empty ASP.NET Core project (`dotnet new web`). Install `Stimulsoft.Reports.Web` as shown in question 1. Replace the contents of `Program.cs` and add the other files shown below.

`Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddMemoryCache();
var app = builder.Build();
app.MapControllerRoute("default", "{controller=Viewer}/{action=Index}");
app.Run();
```

`Controllers/ViewerController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.Mvc;

public class ViewerController : Controller
{
    public IActionResult Index() => View();

    [HttpPost]
    public IActionResult GetReport()
    {
        var report = new StiReport();
        var saved = StiNetCoreHelper.MapPath(this, "App_Data/Edited.mrt");
        report.Load(System.IO.File.Exists(saved) ? saved : StiNetCoreHelper.MapPath(this, "App_Data/Shapes.mrt"));
        return StiNetCoreViewer.GetReportResult(this, report);
    }

    public IActionResult ViewerEvent() =>
        StiNetCoreViewer.ViewerEventResult(this);
}
```

`Views/Viewer/Index.cshtml`

```cshtml
@using Stimulsoft.Report.Mvc
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head><meta charset="utf-8" /><title>Viewer</title></head>
<body>
@Html.StiNetCoreViewer(new StiNetCoreViewerOptions
{
    Actions =
    {
        GetReport = "GetReport",
        ViewerEvent = "ViewerEvent"
    }
})
</body>
</html>
```

Run `dotnet run` and open `/Viewer`. The viewer displays the first page of the report.

### Razor Pages — Viewer

Use the page handlers below for both GET and POST component events. Keep the default Razor Pages antiforgery protection enabled.

Start with an empty ASP.NET Core project (`dotnet new web`). Install `Stimulsoft.Reports.Web` as shown in question 1. Replace the contents of `Program.cs` and add the other files shown below.

`Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRazorPages();
builder.Services.AddMemoryCache();
var app = builder.Build();
app.MapRazorPages();
app.Run();
```

`Pages/Viewer.cshtml.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Stimulsoft.Report;
using Stimulsoft.Report.Mvc;

public class ViewerModel : PageModel
{
    public void OnGet() { }

    public IActionResult OnPostGetReport()
    {
        var report = new StiReport();
        var saved = StiNetCoreHelper.MapPath(this, "App_Data/Edited.mrt");
        report.Load(System.IO.File.Exists(saved) ? saved : StiNetCoreHelper.MapPath(this, "App_Data/Shapes.mrt"));
        return StiNetCoreViewer.GetReportResult(this, report);
    }

    public IActionResult OnGetViewerEvent() =>
        StiNetCoreViewer.ViewerEventResult(this);

    public IActionResult OnPostViewerEvent() =>
        StiNetCoreViewer.ViewerEventResult(this);
}
```

`Pages/Viewer.cshtml`

```cshtml
@page
@model ViewerModel
@using Stimulsoft.Report.Mvc
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head><meta charset="utf-8" /><title>Viewer</title></head>
<body>
@Html.StiNetCoreViewer(new StiNetCoreViewerOptions
{
    Actions =
    {
        GetReport = "GetReport",
        ViewerEvent = "ViewerEvent"
    }
})
</body>
</html>
```

Run `dotnet run` and open `/Viewer`. The viewer displays the first page of the report.

### Classic ASP.NET MVC — Viewer

Create an ASP.NET Web Application (.NET Framework) with the MVC template. Keep its default `{controller}/{action}/{id}` route and `Views/Web.config`. Install `Stimulsoft.Reports.Web` from the Package Manager Console.

Keep the assembly binding redirects for `System.Web.Mvc` and `System.Web.WebPages` in the **root** `Web.config`. If IIS Express returns HTTP 500 with a manifest mismatch (`0x80131040`), select the MVC project in Package Manager Console and run the following command for a `packages.config` project:

```powershell
Add-BindingRedirect
```

Check that each redirect targets the assembly version of the corresponding DLL in `bin`. Rebuild and restart IIS Express.

`Controllers/ViewerController.cs`

```csharp
using System.Web.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.Mvc;

public class ViewerController : Controller
{
    public ActionResult Index() => View();

    [HttpPost]
    public ActionResult GetReport()
    {
        var report = new StiReport();
        var saved = Server.MapPath("~/App_Data/Edited.mrt");
        report.Load(System.IO.File.Exists(saved) ? saved : Server.MapPath("~/App_Data/Shapes.mrt"));
        return StiMvcViewer.GetReportResult(report);
    }

    public ActionResult ViewerEvent() =>
        StiMvcViewer.ViewerEventResult();
}
```

`Views/Viewer/Index.cshtml`

```cshtml
@using Stimulsoft.Report.Mvc
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head><meta charset="utf-8" /><title>Viewer</title></head>
<body>
@Html.Stimulsoft().StiMvcViewer(new StiMvcViewerOptions
{
    Actions =
    {
        GetReport = "GetReport",
        ViewerEvent = "ViewerEvent"
    }
})
</body>
</html>
```

Start IIS Express and open `/Viewer`. The viewer displays the first page of the report.

### Web Forms — Viewer


**ASPX markup:**
```aspx
<form id="form1" runat="server">
    <cc1:StiWebViewer ID="StiWebViewer1" runat="server"
        OnGetReport="StiWebViewer1_GetReport" />
</form>
```

**Code-behind — using the GetReport event:**
```csharp
using Stimulsoft.Report;
using Stimulsoft.Report.Web;

protected void StiWebViewer1_GetReport(object sender, StiReportDataEventArgs e)
{
    var report = new StiReport();
    report.Load(Server.MapPath("Reports/SimpleList.mrt"));
    e.Report = report;
}
```

**Or assign the report directly (without event):**
```csharp
protected void Page_Load(object sender, EventArgs e)
{
    var report = new StiReport();
    report.Load(Server.MapPath("Reports/SimpleList.mrt"));
    StiWebViewer1.Report = report;
}
```

---

## 4. How to connect data to a report from code?

**Register data from XML:**
```csharp
protected void StiWebViewer1_GetReport(object sender, StiReportDataEventArgs e)
{
    var report = new StiReport();
    report.Load(Server.MapPath("Reports/SimpleList.mrt"));

    // Remove existing connections from the template
    report.Dictionary.Databases.Clear();

    // Load and register data
    var data = new DataSet();
    data.ReadXml(Server.MapPath("Data/Demo.xml"));
    report.RegData(data);

    e.Report = report;
}
```

**Provide data in the designer's preview:**
```csharp
protected void StiWebDesigner1_PreviewReport(object sender, StiReportDataEventArgs e)
{
    var report = e.Report;
    report.Dictionary.Databases.Clear();

    var data = new DataSet();
    data.ReadXml(Server.MapPath("Data/Demo.xml"));
    report.RegData(data);
}
```

---

## 5. How to create a report at runtime?

```csharp
using Stimulsoft.Base.Drawing;
using Stimulsoft.Report;
using Stimulsoft.Report.Components;

protected void Page_Load(object sender, EventArgs e)
{
    var data = new DataSet();
    data.ReadXmlSchema(Server.MapPath(@"Data\Demo.xsd"));
    data.ReadXml(Server.MapPath(@"Data\Demo.xml"));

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

    StiWebViewer1.Report = report;
}
```

---

## 6. How to access variables?

Variables are defined in the report designer. For a compiled Web Forms template, compile the report before setting values. An interpreted template can accept values directly:

```csharp
var report = new StiReport();
report.Load(Server.MapPath(@"Reports\Variables.mrt"));

report.Compile();

report["Name"] = Request.Form["name"] ?? string.Empty;
report["Surname"] = Request.Form["surname"] ?? string.Empty;
report["Email"] = Request.Form["email"] ?? string.Empty;
report["Address"] = Request.Form["address"] ?? string.Empty;
report["Sex"] = Request.Form["sex"] != null && Convert.ToBoolean(Request.Form["sex"]);

StiWebViewer1.Report = report;
```

Variable names are case-sensitive and must match the names defined in the report template.

---

## 7. How to export a report from code?

Use `StiReportResponse` to send the exported report directly to the browser as a file download:

```csharp
using Stimulsoft.Report;
using Stimulsoft.Report.Web;

var report = new StiReport();
report.Load(Server.MapPath("Reports/SimpleList.mrt"));

// Export as PDF
StiReportResponse.ResponseAsPdf(report);

// Other formats:
// StiReportResponse.ResponseAsHtml(report);
// StiReportResponse.ResponseAsXls(report);
// StiReportResponse.ResponseAsText(report);
// StiReportResponse.ResponseAsRtf(report);
```

`StiReportResponse` automatically renders the report, exports it, and sends it to the client browser. No manual `report.Render()` call is needed.

---

## 8. How to print a report from code?

```csharp
using Stimulsoft.Report;
using Stimulsoft.Report.Web;

var report = new StiReport();
report.Load(Server.MapPath("Reports/SimpleList.mrt"));

// Print as PDF (opens a PDF in the browser for printing)
StiReportResponse.PrintAsPdf(report);

// Alternatively, use HTML instead of PDF in a separate request:
// StiReportResponse.PrintAsHtml(report);
```

---

## 9. How to customize the Web Viewer?

Set properties on the `StiWebViewer` control in ASPX markup:

```aspx
<cc1:StiWebViewer ID="StiWebViewer1" runat="server"
    Width="1000px"
    Height="800px"
    Theme="Office2013LightGrayPurple"
    ScrollBarsMode="true"
    ZoomPercent="150"
    ToolbarDisplayMode="Separated"
    ShowPrintButton="false"
    ShowExportToCsv="false"
    ShowExportToXml="false"
    OnGetReport="StiWebViewer1_GetReport" />
```

**Key properties:**

| Property | Description | Example |
|----------|-------------|---------|
| `Width` / `Height` | Viewer dimensions | `"1000px"`, `"100%"` |
| `Theme` | Visual theme | `"Office2013LightGrayPurple"` |
| `ScrollBarsMode` | Enable scroll bars | `"true"` |
| `ZoomPercent` | Default zoom level | `"150"` |
| `ToolbarDisplayMode` | Toolbar layout | `"Separated"` |
| `FullScreenMode` | Full-screen mode | `"true"` |
| `ShowPrintButton` | Show/hide print button | `"false"` |
| `ShowExportTo*` | Show/hide specific export formats | `"false"` |

You can also set these from code-behind:

```csharp
StiWebViewer1.Theme = StiViewerTheme.Office2022BlackOrange;
StiWebViewer1.FullScreenMode = true;
```

---

## 10. How to change the Viewer and Designer theme?

Themes can be changed dynamically at runtime:

**Viewer:**
```csharp
string selectedThemeName = "Office2022BlackOrange";
StiWebViewer1.Theme = (StiViewerTheme)Enum.Parse(
    typeof(StiViewerTheme), selectedThemeName);
```

**Designer:**
```csharp
string selectedThemeName = "Office2022BlackCarmine";
StiWebDesigner1.Theme = (StiDesignerTheme)Enum.Parse(
    typeof(StiDesignerTheme), selectedThemeName);
```

Available theme enums include: `Office2013LightGrayPurple`, `Office2022BlackOrange`, `Office2022WhiteTeal`, etc.

---

## 11. How to use the Web Designer?

These local, single-user examples require write access to `App_Data`. **Save** replaces `Edited.mrt` and preserves `Shapes.mrt`. For production, authenticate users, authorize each read and write, protect requests against CSRF and isolate each user's files. Never derive paths from the client file name.

### ASP.NET Core MVC — Designer

Use the [ASP.NET Core MVC Viewer](#aspnet-core-mvc--viewer) project from question 3. Add both files below.

`Controllers/DesignerController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.Mvc;

public class DesignerController : Controller
{
    public IActionResult Index() => View();

    [HttpPost]
    public IActionResult GetReport()
    {
        var report = new StiReport();
        var saved = StiNetCoreHelper.MapPath(this, "App_Data/Edited.mrt");
        report.Load(System.IO.File.Exists(saved) ? saved : StiNetCoreHelper.MapPath(this, "App_Data/Shapes.mrt"));
        return StiNetCoreDesigner.GetReportResult(this, report);
    }

    [HttpPost]
    public IActionResult SaveReport()
    {
        var report = StiNetCoreDesigner.GetReportObject(this);
        report.Save(StiNetCoreHelper.MapPath(this, "App_Data/Edited.mrt"));
        return StiNetCoreDesigner.SaveReportResult(this);
    }

    public IActionResult DesignerEvent() =>
        StiNetCoreDesigner.DesignerEventResult(this);
}
```

`Views/Designer/Index.cshtml`

```cshtml
@using Stimulsoft.Report.Mvc
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head><meta charset="utf-8" /><title>Designer</title></head>
<body>
@Html.StiNetCoreDesigner(new StiNetCoreDesignerOptions
{
    Actions =
    {
        GetReport = "GetReport",
        SaveReport = "SaveReport",
        DesignerEvent = "DesignerEvent"
    }
})
</body>
</html>
```

Run `dotnet run` and open `/Designer`. Press **Ctrl+S** in the designer, then reopen `/Viewer` to check the saved report.

### Razor Pages — Designer

Use the [Razor Pages Viewer](#razor-pages--viewer) project from question 3. Add both files below.

`Pages/Designer.cshtml.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Stimulsoft.Report;
using Stimulsoft.Report.Mvc;

public class DesignerModel : PageModel
{
    public void OnGet() { }

    public IActionResult OnPostGetReport()
    {
        var report = new StiReport();
        var saved = StiNetCoreHelper.MapPath(this, "App_Data/Edited.mrt");
        report.Load(System.IO.File.Exists(saved) ? saved : StiNetCoreHelper.MapPath(this, "App_Data/Shapes.mrt"));
        return StiNetCoreDesigner.GetReportResult(this, report);
    }

    public IActionResult OnPostSaveReport()
    {
        var report = StiNetCoreDesigner.GetReportObject(this);
        report.Save(StiNetCoreHelper.MapPath(this, "App_Data/Edited.mrt"));
        return StiNetCoreDesigner.SaveReportResult(this);
    }

    public IActionResult OnGetDesignerEvent() =>
        StiNetCoreDesigner.DesignerEventResult(this);

    public IActionResult OnPostDesignerEvent() =>
        StiNetCoreDesigner.DesignerEventResult(this);
}
```

`Pages/Designer.cshtml`

```cshtml
@page
@model DesignerModel
@using Stimulsoft.Report.Mvc
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head><meta charset="utf-8" /><title>Designer</title></head>
<body>
@Html.StiNetCoreDesigner(new StiNetCoreDesignerOptions
{
    Actions =
    {
        GetReport = "GetReport",
        SaveReport = "SaveReport",
        DesignerEvent = "DesignerEvent"
    }
})
</body>
</html>
```

Run `dotnet run` and open `/Designer`. Press **Ctrl+S** in the designer, then reopen `/Viewer` to check the saved report.

### Classic ASP.NET MVC — Designer

Use the [Classic ASP.NET MVC Viewer](#classic-aspnet-mvc--viewer) project from question 3. Add both files below.

`Controllers/DesignerController.cs`

```csharp
using System.Web.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.Mvc;

public class DesignerController : Controller
{
    public ActionResult Index() => View();

    [HttpPost]
    public ActionResult GetReport()
    {
        var report = new StiReport();
        var saved = Server.MapPath("~/App_Data/Edited.mrt");
        report.Load(System.IO.File.Exists(saved) ? saved : Server.MapPath("~/App_Data/Shapes.mrt"));
        return StiMvcDesigner.GetReportResult(report);
    }

    [HttpPost]
    public ActionResult SaveReport()
    {
        var report = StiMvcDesigner.GetReportObject();
        report.Save(Server.MapPath("~/App_Data/Edited.mrt"));
        return StiMvcDesigner.SaveReportResult();
    }

    public ActionResult DesignerEvent() =>
        StiMvcDesigner.DesignerEventResult();
}
```

`Views/Designer/Index.cshtml`

```cshtml
@using Stimulsoft.Report.Mvc
@{ Layout = null; }
<!DOCTYPE html>
<html>
<head><meta charset="utf-8" /><title>Designer</title></head>
<body>
@Html.Stimulsoft().StiMvcDesigner(new StiMvcDesignerOptions
{
    Actions =
    {
        GetReport = "GetReport",
        SaveReport = "SaveReport",
        DesignerEvent = "DesignerEvent"
    }
})
</body>
</html>
```

Start IIS Express and open `/Designer`. Press **Ctrl+S** in the designer, then reopen `/Viewer` to check the saved report.

### Web Forms — Designer

**ASPX markup:**
```aspx
<%@ Register Assembly="Stimulsoft.Report.WebDesign"
    Namespace="Stimulsoft.Report.Web" TagPrefix="cc1" %>

<cc1:StiWebDesigner ID="StiWebDesigner1" runat="server"
    OnCreateReport="StiWebDesigner1_CreateReport"
    OnPreviewReport="StiWebDesigner1_PreviewReport"
    OnSaveReport="StiWebDesigner1_SaveReport" />
```

**Code-behind:**
```csharp
protected void Page_Load(object sender, EventArgs e)
{
    var report = new StiReport();
    report.Load(Server.MapPath(@"Reports\Invoice.mrt"));
    StiWebDesigner1.Report = report;
}

// Fired when creating a new report — set up data sources
protected void StiWebDesigner1_CreateReport(object sender, StiReportDataEventArgs e)
{
    var data = new DataSet();
    data.ReadXmlSchema(Server.MapPath(@"Data\Demo.xsd"));
    data.ReadXml(Server.MapPath(@"Data\Demo.xml"));

    e.Report.RegData(data);
    e.Report.Dictionary.Synchronize();
}

// Fired when previewing — optionally provide data
protected void StiWebDesigner1_PreviewReport(object sender, StiReportDataEventArgs e)
{
    // Provide data for preview if not embedded in the template
}

// Fired when saving — implement your save logic
protected void StiWebDesigner1_SaveReport(object sender, StiSaveReportEventArgs e)
{
    var report = e.Report;
    report.Save(Server.MapPath("~/App_Data/Edited.mrt"));
}
```

**Designer events summary:**

| Event | When it fires | Typical use |
|-------|--------------|-------------|
| `GetReport` | Designer loads initially | Load the report template |
| `CreateReport` | User creates a new report | Register data and synchronize dictionary |
| `PreviewReport` | User clicks Preview | Provide runtime data for preview |
| `SaveReport` | User clicks Save | Save the report to file/database |
| `Exit` | User exits the designer | Redirect back to the viewer |

---

## 12. How to localize the Viewer and Designer?

Set the `Localization` property to point to a localization XML file:

**Viewer:**
```csharp
StiWebViewer1.Localization = "Localization/de.xml";
StiWebViewer1.Report = report;
```

**Designer:**
```csharp
StiWebDesigner1.Localization = "Localization/de.xml";
StiWebDesigner1.Report = report;
```

Place localization XML files in a `Localization` folder in your web application. Stimulsoft provides localization files for many languages.

---

## 13. How to configure report caching?

Report caching stores rendered reports between requests to improve performance. Implement a custom `StiCacheHelper` and assign it to `StiWebViewer.CacheHelper`.

**File-based cache example:**
```csharp
using System.IO;
using Stimulsoft.Report;
using Stimulsoft.Report.Web;

public class StiFileCacheHelper : StiCacheHelper
{
    private static string CachePath(string id)
    {
        var folder = System.Web.Hosting.HostingEnvironment.MapPath("~/App_Data/CacheFiles");
        Directory.CreateDirectory(folder);
        using (var sha = System.Security.Cryptography.SHA256.Create())
        {
            var hash = sha.ComputeHash(System.Text.Encoding.UTF8.GetBytes(id));
            return Path.Combine(folder, System.BitConverter.ToString(hash) + ".cache");
        }
    }

    public override StiReport GetReport(string guid)
    {
        var path = CachePath(guid);
        if (File.Exists(path))
        {
            var report = new StiReport();
            var packedReport = File.ReadAllText(path);
            if (guid.EndsWith(GUID_ReportTemplate))
                report.LoadPackedReportFromString(packedReport);
            else
                report.LoadPackedDocumentFromString(packedReport);
            return report;
        }
        return null;
    }

    public override void SaveReport(StiReport report, string guid)
    {
        var packedReport = guid.EndsWith(GUID_ReportTemplate)
            ? report.SavePackedReportToString()
            : report.SavePackedDocumentToString();
        var path = CachePath(guid);
        File.WriteAllText(path, packedReport);
    }

    public override void RemoveReport(string guid)
    {
        var path = CachePath(guid);
        if (File.Exists(path)) File.Delete(path);
    }
}
```

In the Web Forms page constructor, assign `StiWebViewer.CacheHelper = new StiFileCacheHelper();`. Give the app write access to `App_Data`. Hashing the ID keeps file names independent of paths. Enforce report permissions separately.

Other cache backends (default in-memory, SQL Server) follow the same pattern — override `GetReport`, `SaveReport`, and `RemoveReport`.

---

*For more details see the [code samples on GitHub](https://github.com/stimulsoft/Samples-Reports.WEB-for-ASP.NET).*
