# Stimulsoft Reports.REACT FAQ

Quick answers for developers integrating the Stimulsoft React Viewer into ASP.NET + React applications.

---

## Table of Contents

1. [How do I install Stimulsoft Reports for React?](#1-how-do-i-install-stimulsoft-reports-for-react)
2. [How to activate the license?](#2-how-to-activate-the-license)
3. [How to show a report in the Viewer?](#3-how-to-show-a-report-in-the-viewer)
4. [How to configure the server-side controller for the Viewer?](#4-how-to-configure-the-server-side-controller-for-the-viewer)
5. [How to pass parameters from React to the server?](#5-how-to-pass-parameters-from-react-to-the-server)
6. [How to handle Viewer events?](#6-how-to-handle-viewer-events)
7. [How to use the Viewer API methods?](#7-how-to-use-the-viewer-api-methods)
8. [How to customize the Viewer options?](#8-how-to-customize-the-viewer-options)
9. [How to localize the Viewer?](#9-how-to-localize-the-viewer)
10. [How to send a report by email?](#10-how-to-send-a-report-by-email)

---

## 1. How do I install Stimulsoft Reports for React?

Installation requires two parts — server-side NuGet package and client-side npm package.

**Server side (ASP.NET) — NuGet:**
```powershell
Install-Package Stimulsoft.Reports.React
```

**.NET CLI:**
```bash
dotnet add package Stimulsoft.Reports.React
```

**Client side (React) — npm:**
```bash
npm install stimulsoft-viewer-react@latest
```

**Server targets:** .NET Framework 4.6.2 and 4.7.2 for classic ASP.NET MVC, or .NET 6, 8 and 10 for ASP.NET Core. The example uses .NET 10 and React 19. The viewer declares React and react-dom 16.8 or later as peer dependencies. Use matching, supported React and react-dom releases.

Use matching Stimulsoft NuGet and npm versions. Create an ASP.NET Core project with `dotnet new web -n Server -f net10.0` and install the NuGet package there. Install the npm packages in the client project. Place the client build output (including `index.html`) in `Server/wwwroot` and the report templates in `Server/Reports`, outside the public directory.

**Server/Program.cs**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddMemoryCache();

var app = builder.Build();
app.UseDefaultFiles();
app.UseStaticFiles();
app.MapControllers();
app.Run();
```

The default example needs only `Server/Reports/MasterDetail.mrt`. Run `dotnet run` from `Server` and open the URL printed by ASP.NET Core. The client uses relative URLs on the same origin. During development, proxy `/Viewer` to ASP.NET Core. If separate origins are necessary, register a named CORS policy with the exact trusted client origin and only the methods and headers required by the viewer. Apply it between routing and endpoint execution. Authenticate users and authorize access to each report independently of CORS.

**Optional separate-origin setup.** For a dedicated viewer API, replace the example origin with the client's exact scheme, host and port. Add this before `builder.Build()`:

```csharp
builder.Services.AddCors(options => options.AddPolicy("ViewerClient", policy =>
    policy.WithOrigins("https://localhost:5173")
          .WithMethods("POST")
          .WithHeaders("Content-Type")));
```

Replace the single `app.MapControllers();` line with:

```csharp
app.UseRouting();
app.UseCors("ViewerClient");
app.MapControllers();
```

In both React examples, change `requestUrl` to the absolute API URL, for example `https://localhost:7150/Viewer/{action}`. The viewer actions below use POST. Keep the same-origin setup if the SPA and API share a host and port.

---

## 2. How to activate the license?

Set `STIMULSOFT_LICENSE_KEY` in the process environment. Run this code once in the ASP.NET Core server’s Program.cs before building the app. Leave the variable unset to run the trial.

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

In a React TypeScript project, save this named export in `src/App.tsx`. In `src/main.tsx`, use `import { App } from "./App";` and render `<App />` with `createRoot`.

```tsx
import React from 'react';
import { StimulsoftViewer } from 'stimulsoft-viewer-react';

export const App: React.FC = () => {
    return (
        <StimulsoftViewer
            requestUrl="/Viewer/{action}"
            action="InitViewer"
            height="100vh"
        />
    );
};
```

The component communicates with the server-side controller via `requestUrl`. The `{action}` placeholder is replaced automatically with the action name being called.

---

## 4. How to configure the server-side controller for the Viewer?

Create an ASP.NET controller with three actions — `InitViewer`, `GetReport`, and `ViewerEvent`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.React;
using Stimulsoft.Report.Web;

[Route("Viewer/[action]")]
public class ViewerController : Controller
{
    [HttpPost]
    public IActionResult InitViewer()
    {
        var requestParams = StiReactViewer.GetRequestParams(this);

        var options = new StiReactViewerOptions();
        options.Actions.GetReport = "GetReport";
        options.Actions.ViewerEvent = "ViewerEvent";
        options.Appearance.ScrollbarsMode = true;

        return StiReactViewer.ViewerDataResult(requestParams, options);
    }

    [HttpPost]
    public IActionResult GetReport()
    {
        var report = StiReport.CreateNewReport();
        var path = StiReactHelper.MapPath(this, "Reports/MasterDetail.mrt");
        report.Load(path);

        return StiReactViewer.GetReportResult(this, report);
    }

    [HttpPost]
    public IActionResult ViewerEvent()
    {
        return StiReactViewer.ViewerEventResult(this);
    }
}
```

`StiReactHelper.MapPath()` resolves the file path relative to the application root. The `Actions` property maps action names used in `requestUrl`.

---

## 5. How to pass parameters from React to the server?

Use the `properties` prop to pass custom data from React to the server controller:

**React component:**
```tsx
import React, { useState, useMemo } from 'react';
import { StimulsoftViewer } from 'stimulsoft-viewer-react';

const reports = ['master', 'editable'];

export const App: React.FC = () => {
    const [reportId, setReportId] = useState(reports[0]);
    const properties = useMemo(() => ({ reportId }), [reportId]);

    return (
        <div>
            <select onChange={(e) => setReportId(e.target.value)} value={reportId}>
                {reports.map((item) => (
                    <option key={item} value={item}>{item}</option>
                ))}
            </select>

            <StimulsoftViewer
                requestUrl="/Viewer/{action}"
                action="InitViewer"
                height="100vh"
                properties={properties}
            />
        </div>
    );
};
```

**Server-side:** Replace only the `GetReport` action from question 4. Place `MasterDetail.mrt` and `EditableReport.mrt` in `Server/Reports`. Use trusted, self-contained templates or supply their data sources. The client sends an ID, never a path. Reject unknown IDs before loading a file.
```csharp
[HttpPost]
public async Task<IActionResult> GetReport()
{
    string id = "master";
    if (Request.HasFormContentType)
    {
        var form = await Request.ReadFormAsync();
        if (form.TryGetValue("properties", out var values))
        {
            if (values.Count != 1 || string.IsNullOrWhiteSpace(values[0]) || values[0]!.Length > 4096)
                return BadRequest();
            try
            {
                var bytes = Convert.FromBase64String(values[0]!);
                using var json = System.Text.Json.JsonDocument.Parse(bytes);
                var root = json.RootElement;
                if (root.ValueKind != System.Text.Json.JsonValueKind.Object)
                    return BadRequest();
                if (root.TryGetProperty("reportId", out var value))
                {
                    if (value.ValueKind != System.Text.Json.JsonValueKind.String)
                        return BadRequest();
                    id = value.GetString()!;
                }
            }
            catch (FormatException) { return BadRequest(); }
            catch (System.Text.Json.JsonException) { return BadRequest(); }
        }
    }

    var path = id switch
    {
        "master" => "Reports/MasterDetail.mrt",
        "editable" => "Reports/EditableReport.mrt",
        _ => null
    };
    if (path == null) return BadRequest();

    var report = StiReport.CreateNewReport();
    report.Load(StiReactHelper.MapPath(this, path));
    return StiReactViewer.GetReportResult(this, report);
}
```

The viewer sends Base64-encoded JSON in the properties form field. Base64 provides no validation. The server maps only known IDs to fixed paths. In a multi-user application, check permissions before loading the selected report.

---

## 6. How to handle Viewer events?

Pass event handler functions as props to the `<StimulsoftViewer>` component:

```tsx
import React from 'react';
import { StimulsoftViewer } from 'stimulsoft-viewer-react';

export const App: React.FC = () => {
    const loaded = (): void => {
        console.log('Report loaded');
    };

    const onExport = (event: any): void => {
        console.log(`Export to: ${event.format}`);
    };

    return (
        <StimulsoftViewer
            requestUrl="/Viewer/{action}"
            action="InitViewer"
            height="100vh"
            onLoaded={loaded}
            onExport={onExport}
        />
    );
};
```

Available event props include: `onLoaded`, `onExport`, and others.

---

## 7. How to use the Viewer API methods?

Access the Viewer API using `useRef`:

```tsx
import React, { useRef, useState, useEffect } from 'react';
import { StimulsoftViewer, StimulsoftViewerHandle } from 'stimulsoft-viewer-react';

export const App: React.FC = () => {
    const viewerRef = useRef<StimulsoftViewerHandle>(null);
    const [zoom, setZoom] = useState<number>(100);
    const [currentPage, setCurrentPage] = useState<number>(0);

    useEffect(() => {
        const interval = setInterval(() => {
            if (viewerRef.current) {
                setZoom(viewerRef.current.zoom);
                setCurrentPage(viewerRef.current.currentPage);
            }
        }, 200);
        return () => clearInterval(interval);
    }, []);

    return (
        <div>
            Zoom is {zoom}<br />
            Current page {currentPage + 1}<br />
            <input
                type="button"
                onClick={() => { if (viewerRef.current) viewerRef.current.zoom = 50; }}
                value="Zoom to 50%"
            />
            <input
                type="button"
                onClick={() => { if (viewerRef.current) viewerRef.current.export('Pdf', { ImageResolution: 200 }); }}
                value="Export to PDF"
            />

            <StimulsoftViewer
                ref={viewerRef}
                requestUrl="/Viewer/{action}"
                action="InitViewer"
                height="100vh"
            />
        </div>
    );
};
```

The `StimulsoftViewerHandle` ref provides properties and methods: `zoom`, `currentPage`, `export()`, and others.

---

## 8. How to customize the Viewer options?

Set options in the server-side `InitViewer` action using `StiReactViewerOptions`:

```csharp
[HttpPost]
public IActionResult InitViewer()
{
    var requestParams = StiReactViewer.GetRequestParams(this);

    var options = new StiReactViewerOptions();
    options.Actions.GetReport = "GetReport";
    options.Actions.ViewerEvent = "ViewerEvent";
    options.Toolbar.ShowPinToolbarButton = false;
    options.Appearance.ScrollbarsMode = true;
    options.Toolbar.ShowSendEmailButton = true;

    return StiReactViewer.ViewerDataResult(requestParams, options);
}
```

**Key options:**

| Property | Description |
|----------|-------------|
| `options.Appearance.ScrollbarsMode` | Enable scroll bars |
| `options.Toolbar.ShowPinToolbarButton` | Show/hide the Pin toolbar button |
| `options.Toolbar.ShowSendEmailButton` | Show the Send Email button |

---

## 9. How to localize the Viewer?

Set the localization path in the server-side `InitViewer` action:

```csharp
[HttpPost]
public IActionResult InitViewer()
{
    var requestParams = StiReactViewer.GetRequestParams(this);

    var options = new StiReactViewerOptions();
    options.Actions.GetReport = "GetReport";
    options.Actions.ViewerEvent = "ViewerEvent";
    options.Appearance.ScrollbarsMode = true;
    options.Localization = StiReactHelper.MapPath(this, "Localization/de.xml");

    return StiReactViewer.ViewerDataResult(requestParams, options);
}
```

Place localization XML files in a `Localization` folder in your ASP.NET project. Stimulsoft provides localization files for many languages.

---

## 10. How to send a report by email?

Enable the email button and configure SMTP settings in the server controller:

**Enable the button in `InitViewer`:**
```csharp
options.Actions.EmailReport = "EmailReport";
options.Toolbar.ShowSendEmailButton = true;
```

**Add the `EmailReport` action:** Set the four SMTP environment variables on the server. Require authentication, restrict recipients and limit requests before enabling email for users.
```csharp
[HttpPost]
public IActionResult EmailReport()
{
    var names = new[] { "SMTP_FROM", "SMTP_HOST", "SMTP_USER", "SMTP_PASSWORD" };
    if (names.Any(name => string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable(name))))
        return StatusCode(503, "Email is not configured.");

    StiEmailOptions options = StiReactViewer.GetEmailOptions(this);

    // Fill server-side SMTP settings
    options.AddressFrom = Environment.GetEnvironmentVariable("SMTP_FROM");
    options.Host = Environment.GetEnvironmentVariable("SMTP_HOST");
    options.Port = 465;
    options.UserName = Environment.GetEnvironmentVariable("SMTP_USER");
    options.Password = Environment.GetEnvironmentVariable("SMTP_PASSWORD");

    return StiReactViewer.EmailReportResult(this, options);
}
```

The recipient address, subject, and body are passed from the Viewer dialog. SMTP settings must be configured on the server side.

---

*For more details see the [code samples on GitHub](https://github.com/stimulsoft/Samples-Reports.WEB-for-ASP.NET-React).*
