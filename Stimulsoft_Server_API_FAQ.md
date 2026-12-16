# Stimulsoft Server API FAQ

Quick answers for developers integrating with Stimulsoft BI Server using the .NET Connect API and REST API.

---

## Table of Contents

1. [How do I install the Server API library?](#1-how-do-i-install-the-server-api-library)
2. [How to connect and log in to the Server?](#2-how-to-connect-and-log-in-to-the-server)
3. [How to connect via REST API?](#3-how-to-connect-via-rest-api)
4. [How to get a list of all workspaces?](#4-how-to-get-a-list-of-all-workspaces)
5. [How to run a report and export to PDF?](#5-how-to-run-a-report-and-export-to-pdf)
6. [How to check the status of a long task?](#6-how-to-check-the-status-of-a-long-task)
7. [How to upload a report template to the Server?](#7-how-to-upload-a-report-template-to-the-server)
8. [How to copy a report template to other workspaces?](#8-how-to-copy-a-report-template-to-other-workspaces)
9. [How to share a report snapshot via public URL?](#9-how-to-share-a-report-snapshot-via-public-url)
10. [How to use the Server API from JavaScript?](#10-how-to-use-the-server-api-from-javascript)

---

## 1. How do I install the Server API library?

Install via NuGet Package Manager in Visual Studio:

**Package Manager Console:**
```powershell
Install-Package Stimulsoft.Connect.API
```

**.NET CLI:**
```bash
dotnet add package Stimulsoft.Connect.API
```

**Client library targets:** Stimulsoft.Connect.API includes .NET Framework 4.7.2 and .NET 8 assemblies. The .NET 8 assemblies also work in .NET 10 applications. These targets describe the client library. For REST calls, use an HTTP client on your platform. The client library and the server host have separate requirements.

The C# examples use a .NET 10 console project with implicit usings enabled. The REST examples use the built-in HttpClient and System.Text.Json libraries. They do not require the Connect API or Newtonsoft.Json.

---

## 2. How to connect and log in to the Server?

Pass your server address and port (for example, `localhost:40010` for a local test instance). Supply credentials at runtime. Use a supervisor account only for operations that require it, such as listing all workspaces.

```csharp
using Stimulsoft.Server.Connect;
using Stimulsoft.Server.Objects;

static async Task<string[]> ListWorkspacesAsync(
    string serverAddress, string userName, string password)
{
    var connection = new StiServerConnection(serverAddress);
    await connection.Accounts.Users.LoginAsync(userName, password);
    try
    {
        if (!connection.Accounts.Roles.Current.IsSupervisor)
            throw new UnauthorizedAccessException("Supervisor access is required.");
        var workspaces = await connection.Accounts.Workspaces.FetchAllAsync();
        return workspaces.Select(w => w.Name).ToArray();
    }
    finally
    {
        await connection.Accounts.Users.LogoutAsync();
    }
}
```

---

## 3. How to connect via REST API?

Save the helper as `ServerApi.cs`. Pass only application-defined relative routes to it. Keep the trailing slash on the trusted HTTPS base address. Reuse the HttpClient and set authentication headers on individual requests. A successful HTTP status alone does not guarantee success. Check ResultSuccess on the response and each nested command.

```csharp
using System.Net.Http.Json;
using System.Text.Json;

sealed class ServerApi(HttpClient client)
{
    public async Task<JsonElement> SendAsync(HttpMethod method, string path,
        string? sessionKey = null, object? body = null,
        string? destination = null, string? userName = null, string? password = null,
        CancellationToken token = default)
    {
        using var request = new HttpRequestMessage(method, path);
        if (path == "login")
        {
            ArgumentException.ThrowIfNullOrWhiteSpace(userName);
            ArgumentException.ThrowIfNullOrWhiteSpace(password);
            request.Headers.Add("x-sti-UserName", userName);
            request.Headers.Add("x-sti-Password", password);
        }
        else
        {
            ArgumentException.ThrowIfNullOrWhiteSpace(sessionKey);
            request.Headers.Add("x-sti-SessionKey", sessionKey);
        }
        if (destination != null)
            request.Headers.Add("x-sti-DestinationItemKey", destination);
        if (body != null) request.Content = new StringContent(JsonSerializer.Serialize(body),
            System.Text.Encoding.UTF8, "application/json");

        using var response = await client.SendAsync(request, token);
        response.EnsureSuccessStatusCode();
        var result = await response.Content.ReadFromJsonAsync<JsonElement>(token);
        Check(result);
        foreach (var command in Commands(result)) Check(command);
        return result;
    }

    static void Check(JsonElement result)
    {
        if (!result.GetProperty("ResultSuccess").GetBoolean())
            throw new InvalidOperationException(result.GetProperty("ResultNotice").GetProperty("Ident").GetString());
    }

    static IEnumerable<JsonElement> Commands(JsonElement result) =>
        result.TryGetProperty("ResultCommands", out var commands)
            ? commands.EnumerateArray().ToArray() : new[] { result };

    public static string ItemKey(JsonElement result) =>
        Commands(result).Single(c => c.TryGetProperty("ResultItems", out _))
            .GetProperty("ResultItems")[0].GetProperty("Key").GetString()!;
}
```

In `Program.cs`, replace the example host, provide STI_USER and STI_PASSWORD through your runtime configuration and run the following code. Keep the session key private.

```csharp
using var http = new HttpClient(new HttpClientHandler { AllowAutoRedirect = false })
{
    BaseAddress = new Uri("https://reports.example.com/1/")
};
var api = new ServerApi(http);
var login = await api.SendAsync(HttpMethod.Get, "login",
    userName: Environment.GetEnvironmentVariable("STI_USER"),
    password: Environment.GetEnvironmentVariable("STI_PASSWORD"));
var sessionKey = login.GetProperty("ResultSessionKey").GetString()!;
try
{
    var current = await api.SendAsync(HttpMethod.Get, "users/current", sessionKey);
    Console.WriteLine(current.GetProperty("ResultUser").GetProperty("UserName"));
    // Insert the operations from questions 4–7 here.
}
finally
{
    await api.SendAsync(HttpMethod.Delete, "logout", sessionKey);
}
```

---

## 4. How to get a list of all workspaces?

For the .NET SDK, call `ListWorkspacesAsync` from question 2. For REST, run the following inside the try block in question 3 with a supervisor session.

```csharp
var list = await api.SendAsync(HttpMethod.Get, "workspaces", sessionKey);
foreach (var workspace in list.GetProperty("ResultWorkspaces").EnumerateArray())
    Console.WriteLine(workspace.GetProperty("Name"));
```

---

## 5. How to run a report and export to PDF?

Use a report template key from your workspace. This creates a destination file and starts a background task. Continue with question 6 before reading the file.

```csharp
var templateKey = "REPLACE_WITH_TEMPLATE_KEY";
var file = await api.SendAsync(HttpMethod.Post, "files", sessionKey,
    new { Ident = "FileItem", Name = "Report.pdf", FileType = "Pdf" });
var pdfKey = ServerApi.ItemKey(file);
var started = await api.SendAsync(HttpMethod.Put,
    $"reporttemplates/{Uri.EscapeDataString(templateKey)}/run", sessionKey,
    new { FileItemName = "Report.pdf", ExportSet = new { Ident = "Pdf", PageRange = "All" } },
    destination: pdfKey);
var taskKey = started.GetProperty("ResultTaskKey").GetString()!;
```

---

## 6. How to check the status of a long task?

Place this after the export request. The timeout stops polling on the client. It does not cancel the server task.

```csharp
using var timeout = new CancellationTokenSource(TimeSpan.FromMinutes(2));
while (true)
{
    var task = await api.SendAsync(HttpMethod.Get,
        $"task/{Uri.EscapeDataString(taskKey)}", sessionKey, token: timeout.Token);
    var status = task.GetProperty("ResultStatus");
    if (status.GetProperty("IsError").GetBoolean() || status.GetProperty("IsStopped").GetBoolean())
        throw new InvalidOperationException("Export failed or stopped.");
    if (status.GetProperty("IsFinished").GetBoolean()) break;
    await Task.Delay(1000, timeout.Token);
}
Console.WriteLine($"PDF ready: {pdfKey}");
```

---

## 7. How to upload a report template to the Server?

For a small, trusted template within your server request size limit, upload the entire file in one request. Base64 increases the request size. Place this snippet before question 5 and use `var templateKey = uploadedKey;` there. For larger templates, use the SDK file upload method shown below.

```csharp
var bytes = await File.ReadAllBytesAsync("Report.mrt");
var uploaded = await api.SendAsync(HttpMethod.Post, "files", sessionKey,
    new { Ident = "ReportTemplateItem", Name = "MyReport",
          Resource = Convert.ToBase64String(bytes) });
var uploadedKey = ServerApi.ItemKey(uploaded);
```

Inside an authenticated SDK session from question 2, use the following alternative.

```csharp
var item = connection.Items.Root.NewReportTemplate("MyReport");
await item.SaveAsync();
await item.UploadFromFileAsync("Report.mrt");
```

---

## 8. How to copy a report template to other workspaces?

Use two authenticated SDK connections with read permission in the source workspace and create and upload permissions in the destination. Call this method for each authorized destination. Log out of both sessions in finally blocks. The template file does not include separately stored server items.

```csharp
static void CopyTemplate(StiServerConnection source, StiServerConnection target,
    string templateKey)
{
    if (source.Accounts.Workspaces.Current.Key == target.Accounts.Workspaces.Current.Key)
        throw new ArgumentException("Choose a different target workspace.");
    if (source.Items.GetByKey(templateKey) is not StiReportTemplateItem template)
        throw new InvalidOperationException("Report template not found.");
    var bytes = template.DownloadToArray();
    var copy = target.Items.Root.NewReportTemplate("Copy of template");
    copy.Save();
    copy.UploadFromArray(bytes);
}
```

---

## 9. How to share a report snapshot via public URL?

This operation makes the snapshot accessible to anyone with the link. Use it only for content approved for public access. Use the helpers from question 10 and call `await withSession(userName, password, key => shareSnapshot(key, reportKey))` from an async event handler. Verify the expiration policy on your server before distributing a link.

```javascript
async function shareSnapshot(key, reportKey) {
    const created = await request("POST", "reportsnapshots", key,
        { Ident: "ReportSnapshotItem", Name: "Preview" });
    const snapshotKey = created.ResultItems[0].Key;
    const run = await request("PUT", "reporttemplates/" + encodeURIComponent(reportKey) + "/run",
        key, undefined, { "x-sti-DestinationItemKey": snapshotKey });
    if (run.ResultTaskKey) {
        for (let i = 0; i < 60; i++) {
            const task = await request("GET", "task/" + encodeURIComponent(run.ResultTaskKey), key);
            const status = task.ResultStatus;
            if (status.IsError || status.IsStopped) throw new Error("Rendering failed");
            if (status.IsFinished) break;
            if (i === 59) throw new Error("Rendering timed out");
            await new Promise(resolve => setTimeout(resolve, 1000));
        }
    }
    const path = "items/" + encodeURIComponent(snapshotKey) + "/share";
    await request("PUT", path, key, {
        ShareLevel: "Public", ShareExpires: new Date(Date.now() + 300000).toISOString()
    });
    return (await request("GET", path, key)).ResultUrl;
}
```

---

## 10. How to use the Server API from JavaScript?

Serve the page from the same HTTPS origin as the server. Pass credentials from user input, never from hardcoded browser code. For example, call `await withSession(userName, password, key => request("GET", "users/current", key))` in an async handler.

```javascript
async function request(method, path, sessionKey, body, extraHeaders = {}) {
    const headers = { ...extraHeaders };
    if (sessionKey) headers["x-sti-SessionKey"] = sessionKey;
    if (body !== undefined) headers["Content-Type"] = "application/json";
    const response = await fetch("/1/" + path, {
        method, headers, body: JSON.stringify(body), cache: "no-store", redirect: "error"
    });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const result = await response.json();
    if (result.ResultSuccess !== true ||
        result.ResultCommands?.some(command => command.ResultSuccess !== true))
        throw new Error("Server operation failed");
    return result;
}

async function withSession(userName, password, operation) {
    const login = await request("GET", "login", null, undefined, {
        "x-sti-UserName": userName, "x-sti-Password": password
    });
    const key = login.ResultSessionKey;
    if (!key) throw new Error("Missing session key");
    try {
        return await operation(key);
    } finally {
        await request("DELETE", "logout", key);
    }
}
```

**Key REST API endpoints:**

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/1/login` | Log in (headers: x-sti-UserName, x-sti-Password) |
| `DELETE` | `/1/logout` | Log out |
| `GET` | `/1/workspaces` | Get all workspaces |
| `POST` | `/1/files` | Create a file/report item |
| `PUT` | `/1/files/{key}` | Append data to file (chunked upload) |
| `GET` | `/1/files/{key}` | Download a file item |
| `PUT` | `/1/reporttemplates/{key}/run` | Run a report template |
| `PUT` | `/1/reportsnapshots/{key}/export` | Export a snapshot |
| `GET` | `/1/task/{key}` | Check long task status |
| `POST` | `/1/reportsnapshots` | Create a report snapshot |
| `PUT` | `/1/items/{key}/share` | Share an item publicly |
| `GET` | `/1/items/{key}/share` | Get share URL |
| `POST` | `/1/roles` | Create a role |
| `DELETE` | `/1/roles/{key}` | Delete a role |
| `POST` | `/1/users` | Create a user |
| `DELETE` | `/1/users/{name}` | Delete a user |

---

*For more details see the [official Server API documentation](https://www.stimulsoft.com/en/documentation/online/server-api/) and [code samples on GitHub](https://github.com/stimulsoft/Samples-Server-API-for-JS-and-NET).*
