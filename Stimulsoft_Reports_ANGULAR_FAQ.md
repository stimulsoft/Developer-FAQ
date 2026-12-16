# Stimulsoft Reports.ANGULAR FAQ

Quick answers for developers integrating the Stimulsoft Angular Viewer and Designer into ASP.NET + Angular applications.

---

## Table of Contents

1. [How do I install Stimulsoft Reports for Angular?](#1-how-do-i-install-stimulsoft-reports-for-angular)
2. [How to activate the license?](#2-how-to-activate-the-license)
3. [How to show a report in the Viewer?](#3-how-to-show-a-report-in-the-viewer)
4. [How to configure the server-side controller for the Viewer?](#4-how-to-configure-the-server-side-controller-for-the-viewer)
5. [How to pass parameters from Angular to the server?](#5-how-to-pass-parameters-from-angular-to-the-server)
6. [How to handle Viewer events?](#6-how-to-handle-viewer-events)
7. [How to use the Viewer API methods?](#7-how-to-use-the-viewer-api-methods)
8. [How to customize the Viewer options?](#8-how-to-customize-the-viewer-options)
9. [How to use the Designer?](#9-how-to-use-the-designer)
10. [How to localize the Viewer?](#10-how-to-localize-the-viewer)
11. [How to send a report by email?](#11-how-to-send-a-report-by-email)
12. [How to use a Standalone Angular Component?](#12-how-to-use-a-standalone-angular-component)

---

## 1. How do I install Stimulsoft Reports for Angular?

Installation requires two parts — server-side NuGet package and client-side npm package.

**Server side (ASP.NET) — NuGet:**
```powershell
Install-Package Stimulsoft.Reports.Angular
```

**.NET CLI:**
```bash
dotnet add package Stimulsoft.Reports.Angular
```

**Client side (Angular) — npm:**
```bash
npm install stimulsoft-viewer-angular@latest
npm install stimulsoft-designer-angular@latest
```

**Server targets:** .NET Framework 4.6.2 and 4.7.2 for classic ASP.NET MVC, or .NET 6, 8 and 10 for ASP.NET Core. The example uses .NET 10 and Angular 20. Install a Node.js release supported by the Angular CLI.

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

The default example needs only `Server/Reports/MasterDetail.mrt`. Run `dotnet run` from `Server` and open the URL printed by ASP.NET Core. The client uses relative URLs on the same origin. During development, proxy `/Viewer` and `/api/designer` to ASP.NET Core. If separate origins are necessary, register a named CORS policy with the exact trusted client origin and only the methods and headers required by the viewer. Apply it between routing and endpoint execution. Authenticate users and authorize access to each report independently of CORS.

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

Add the `<stimulsoft-viewer-angular>` component in your Angular template:

```html
<stimulsoft-viewer-angular
  [requestUrl]="'/Viewer/{action}'"
  [action]="'InitViewer'"
  [height]="'100vh'"
></stimulsoft-viewer-angular>
```

The component communicates with the server-side controller via `requestUrl`. The `{action}` placeholder is replaced automatically with the action name being called.

**Angular component:**
```typescript
import { Component } from '@angular/core';
import { StimulsoftViewerModule } from 'stimulsoft-viewer-angular';

@Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    standalone: true,
    imports: [StimulsoftViewerModule]
})
export class AppComponent {
    title = 'ClientApp';
}
```

---

## 4. How to configure the server-side controller for the Viewer?

Create an ASP.NET controller with three actions — `InitViewer`, `GetReport`, and `ViewerEvent`:

```csharp
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.Angular;
using Stimulsoft.Report.Web;

[Route("Viewer/[action]")]
public class ViewerController : Controller
{
    [HttpPost]
    public IActionResult InitViewer()
    {
        var requestParams = StiAngularViewer.GetRequestParams(this);

        var options = new StiAngularViewerOptions();
        options.Actions.GetReport = "GetReport";
        options.Actions.ViewerEvent = "ViewerEvent";
        options.Appearance.ScrollbarsMode = true;

        return StiAngularViewer.ViewerDataResult(requestParams, options);
    }

    [HttpPost]
    public IActionResult GetReport()
    {
        var report = StiReport.CreateNewReport();
        var path = StiAngularHelper.MapPath(this, "Reports/MasterDetail.mrt");
        report.Load(path);

        return StiAngularViewer.GetReportResult(this, report);
    }

    [HttpPost]
    public IActionResult ViewerEvent()
    {
        return StiAngularViewer.ViewerEventResult(this);
    }
}
```

`StiAngularHelper.MapPath()` resolves the file path relative to the application root. The `Actions` property maps action names used in `requestUrl`.

---

## 5. How to pass parameters from Angular to the server?

Use the `[properties]` input to pass custom data from Angular to the server controller:

**Angular template:**
```html
<select #choice (change)="updateProps(choice.value)">
  <option *ngFor="let item of reports" [value]="item">{{ item }}</option>
</select>

<stimulsoft-viewer-angular
  [requestUrl]="'/Viewer/{action}'"
  [action]="'InitViewer'"
  [height]="'100vh'"
  [properties]="properties"
></stimulsoft-viewer-angular>
```

**Angular component:** Use the template above as `app.component.html` and the bootstrap code in question 12.
```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { StimulsoftViewerModule } from 'stimulsoft-viewer-angular';

@Component({
    selector: 'app-root',
    standalone: true,
    imports: [CommonModule, StimulsoftViewerModule],
    templateUrl: './app.component.html'
})
export class AppComponent {
    reports = ['master', 'editable'];
    properties = { reportId: this.reports[0] };

    updateProps(reportId: string): void {
        this.properties = { reportId };
    }
}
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
    report.Load(StiAngularHelper.MapPath(this, path));
    return StiAngularViewer.GetReportResult(this, report);
}
```

The viewer sends Base64-encoded JSON in the properties form field. Base64 provides no validation. The server maps only known IDs to fixed paths. In a multi-user application, check permissions before loading the selected report.

---

## 6. How to handle Viewer events?

Bind Angular event handlers to the Viewer component outputs:

**Angular template:**
```html
<stimulsoft-viewer-angular
  [requestUrl]="'/Viewer/{action}'"
  [action]="'InitViewer'"
  [height]="'100vh'"
  (loaded)="loaded()"
  (export)="export($event)"
></stimulsoft-viewer-angular>
```

**Angular component:**
```typescript
import { Component } from '@angular/core';
import { StimulsoftViewerModule } from 'stimulsoft-viewer-angular';

@Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    standalone: true,
    imports: [StimulsoftViewerModule]
})
export class AppComponent {
    loaded(): void {
        console.log('Report loaded');
    }

    export(event: any): void {
        console.log(`Export to: ${event.exportFormat}`);
    }
}
```

Available events include: `(loaded)`, `(export)`, `(design)`, and others.

---

## 7. How to use the Viewer API methods?

Access the Viewer API using `@ViewChild`:

**Angular template:**
```html
Zoom is {{ viewer.api.zoom }}<br />
Current page {{ viewer.api.currentPage + 1 }}<br />
<input type="button" (click)="viewer.api.zoom = 50" value="Zoom to 50%" />
<input type="button"
  (click)="viewer.api.export('Pdf', { ImageResolution: 200 })"
  value="Export to PDF" />

<stimulsoft-viewer-angular
  #viewer
  [requestUrl]="'/Viewer/{action}'"
  [action]="'InitViewer'"
  [height]="'100vh'"
></stimulsoft-viewer-angular>
```

**Angular component:**
```typescript
import { Component, ViewChild } from '@angular/core';
import { StimulsoftViewerModule, StimulsoftViewerComponent } from 'stimulsoft-viewer-angular';

@Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    standalone: true,
    imports: [StimulsoftViewerModule]
})
export class AppComponent {
    @ViewChild('viewer') viewer!: StimulsoftViewerComponent;
}
```

The `viewer.api` object provides properties and methods: `zoom`, `currentPage`, `export()`, and others.

---

## 8. How to customize the Viewer options?

Set options in the server-side `InitViewer` action using `StiAngularViewerOptions`:

```csharp
[HttpPost]
public IActionResult InitViewer()
{
    var requestParams = StiAngularViewer.GetRequestParams(this);

    var options = new StiAngularViewerOptions();
    options.Actions.GetReport = "GetReport";
    options.Actions.ViewerEvent = "ViewerEvent";
    options.Appearance.ScrollbarsMode = true;
    options.Toolbar.ShowDesignButton = true;
    options.Toolbar.ShowSendEmailButton = true;

    return StiAngularViewer.ViewerDataResult(requestParams, options);
}
```

**Key options:**

| Property | Description |
|----------|-------------|
| `options.Appearance.ScrollbarsMode` | Enable scroll bars |
| `options.Toolbar.ShowDesignButton` | Show the Design button to switch to designer |
| `options.Toolbar.ShowSendEmailButton` | Show the Send Email button |

---

## 9. How to use the Designer?

The Designer requires both an Angular component and a server-side controller.

**Angular template — switch between Viewer and Designer:**
```html
<button type="button" (click)="showViewer = !showViewer">
  {{ showViewer ? 'Open designer' : 'Back to viewer' }}
</button>
<stimulsoft-viewer-angular
  *ngIf="showViewer"
  [requestUrl]="'/Viewer/{action}'"
  [action]="'InitViewer'"
  [height]="'100%'"
></stimulsoft-viewer-angular>

<stimulsoft-designer-angular
  *ngIf="!showViewer"
  [requestUrl]="'/api/designer'"
  [height]="'100%'"
  [width]="'100%'"
>
  Loading designer...
</stimulsoft-designer-angular>
```

**Angular component:**
```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { StimulsoftViewerModule } from 'stimulsoft-viewer-angular';
import { StimulsoftDesignerModule } from 'stimulsoft-designer-angular';

@Component({
    selector: 'app-root',
    standalone: true,
    imports: [CommonModule, StimulsoftViewerModule, StimulsoftDesignerModule],
    templateUrl: './app.component.html'
})
export class AppComponent {
    showViewer = true;
}
```

**Server-side designer controller:**
```csharp
using Microsoft.AspNetCore.Mvc;
using Stimulsoft.Report;
using Stimulsoft.Report.Angular;
using Stimulsoft.Report.Web;

[Produces("application/json")]
[Route("api/designer")]
public class DesignerController : Controller
{
    [HttpGet]
    public IActionResult Get()
    {
        var requestParams = StiAngularDesigner.GetRequestParams(this);
        if (requestParams.Action == StiAction.Undefined)
        {
            var options = new StiAngularDesignerOptions();
            return StiAngularDesigner.DesignerDataResult(requestParams, options);
        }

        return StiAngularDesigner.ProcessRequestResult(this);
    }

    [HttpPost]
    public IActionResult Post()
    {
        var requestParams = StiAngularDesigner.GetRequestParams(this);
        if (requestParams.ComponentType == StiComponentType.Designer)
        {
            switch (requestParams.Action)
            {
                case StiAction.GetReport:
                    return GetReport();
                case StiAction.SaveReport:
                    return SaveReport();
            }
        }

        return StiAngularDesigner.ProcessRequestResult(this);
    }

    private IActionResult GetReport()
    {
        var report = StiReport.CreateNewReport();
        var path = StiAngularHelper.MapPath(this, "Reports/MasterDetail.mrt");
        report.Load(path);
        return StiAngularDesigner.GetReportResult(this, report);
    }

    private IActionResult SaveReport()
    {
        var report = StiAngularDesigner.GetReportObject(this);
        var path = StiAngularHelper.MapPath(this, "Reports/Edited.mrt");
        report.Save(path);
        return StiAngularDesigner.SaveReportResult(this);
    }
}
```

The button switches components. The Save action writes to `Reports/Edited.mrt` in this single-user example. Give the app write access to that directory. In production, authorize edits and keep each user’s files separate. The controller loads a fixed template. Switching back does not save edits.

---

## 10. How to localize the Viewer?

Set the localization path in the server-side `InitViewer` action:

```csharp
[HttpPost]
public IActionResult InitViewer()
{
    var requestParams = StiAngularViewer.GetRequestParams(this);

    var options = new StiAngularViewerOptions();
    options.Actions.GetReport = "GetReport";
    options.Actions.ViewerEvent = "ViewerEvent";
    options.Appearance.ScrollbarsMode = true;
    options.Localization = StiAngularHelper.MapPath(this, "Localization/de.xml");

    return StiAngularViewer.ViewerDataResult(requestParams, options);
}
```

Place localization XML files in a `Localization` folder in your ASP.NET project. Stimulsoft provides localization files for many languages.

---

## 11. How to send a report by email?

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

    StiEmailOptions options = StiAngularViewer.GetEmailOptions(this);

    // Fill server-side SMTP settings
    options.AddressFrom = Environment.GetEnvironmentVariable("SMTP_FROM");
    options.Host = Environment.GetEnvironmentVariable("SMTP_HOST");
    options.Port = 465;
    options.UserName = Environment.GetEnvironmentVariable("SMTP_USER");
    options.Password = Environment.GetEnvironmentVariable("SMTP_PASSWORD");

    return StiAngularViewer.EmailReportResult(this, options);
}
```

The recipient address, subject, and body are passed from the Viewer dialog. SMTP settings must be configured on the server side.

---

## 12. How to use a Standalone Angular Component?

For Angular 19+ with standalone components, import `StimulsoftViewerModule` directly in the component instead of `NgModule`:

**Component:**
```typescript
import { Component } from '@angular/core';
import { StimulsoftViewerModule } from 'stimulsoft-viewer-angular';

@Component({
    selector: 'app-root',
    imports: [StimulsoftViewerModule],
    templateUrl: './app.component.html',
    standalone: true
})
export class AppComponent {
    title = 'viewer';
}
```

Use the template from question 3 with `src/app/app.component.ts`. This setup uses `zone.js` and `@angular/animations` compatible with your Angular installation. Ensure the project loads Zone.js only once.

**`src/app/app.config.ts`:**
```typescript
import { ApplicationConfig, provideZoneChangeDetection } from '@angular/core';
import { provideHttpClient } from '@angular/common/http';
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';

export const appConfig: ApplicationConfig = {
    providers: [
        provideZoneChangeDetection({ eventCoalescing: true }),
        provideHttpClient(),
        provideAnimationsAsync()
    ]
};
```

**`main.ts`:**
```typescript
import 'zone.js';
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { AppComponent } from './app/app.component';

bootstrapApplication(AppComponent, appConfig)
    .catch((err) => console.error(err));
```

This approach does not require `AppModule` and uses the modern standalone component pattern.

---

*For more details see the [code samples on GitHub](https://github.com/stimulsoft/Samples-Reports.WEB-for-ASP.NET-Angular).*
