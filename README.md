# Kusto.Explorer — Rich Desktop KQL Query & Analytics Client for Azure Data Explorer


**Kusto.Explorer** is a rich, high-productivity **Windows desktop client for running Kusto Query Language (`KQL`) queries** and exploring multi-terabyte telemetry datasets in real time. Built for data engineers, SREs, security analysts (Microsoft Sentinel / Defender), and cloud architects, it connects directly to **Azure Data Explorer (`ADX`)**, **Microsoft Fabric Real-Time Intelligence (Eventhouse)**, and **Azure Monitor / Log Analytics** workspaces with full IntelliSense, interactive data visualizations, and multi-tab script management.

[Architecture](#query--visualization-architecture) • [Core Capabilities](#core-capabilities--features) • [KQL Quick Recipes](#essential-kql-query-recipes) • [Shortcuts & CLI](#keyboard-shortcuts--cli-launch) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Query & Visualization Architecture

Kusto.Explorer executes read-only analytics queries and management commands (`.show`, `.ingest`, `.create`) directly against distributed Kusto engine clusters over encrypted HTTPS REST/Streaming APIs:

```text
[ Kusto.Explorer Desktop Client ]                    [ Cloud Kusto Engine Clusters ]
  Kusto.Explorer.exe (Windows x64)                     HTTPS / TLS 1.3 (TCP 443)
       │                                                         │
       ├── 1. Authenticates via Microsoft Entra ID (MFA/SSO) ───►│ Azure AD / Entra Token
       ├── 2. Fetches Cluster Schema & Function Metadata ───────►│ Real-Time IntelliSense Cache
       ├── 3. Dispatches KQL & Control Commands (.show) ────────►│ ADX / Fabric Eventhouse / Sentinel
       ├── 4. Streams Tabular & JSON Results Locally ◄──────────┤ High-Speed Columnar Engine
       └── 5. Renders Timecharts, Anomalies, Grids & Exports ───►│ CSV / Parquet / Excel / Clipboard
```

---

### Core Capabilities & Features

* **Context-Aware KQL IntelliSense:** Full schema-driven autocompletion for databases, tables, columns, scalar/tabular functions, and management dot-commands across multiple connected clusters simultaneously.
* **Interactive Data Visualizations (`render`):** Built-in chart rendering directly from KQL (`timechart`, `barchart`, `piechart`, `scatterchart`, `anomalychart`, `treemap`) with interactive zoom, series filtering, and series pinning.
* **High-Speed Grid & JSON Inspector:** Instant client-side filtering, column grouping, pivot summaries, and formatted nested `dynamic` JSON/XML tree inspection for multi-million-row result sets.
* **Cross-Cluster & Cross-Service Queries:** Query and join data seamlessly across **Azure Data Explorer**, **Microsoft Fabric Eventhouse**, **Azure Log Analytics**, and **Application Insights** workspaces in a single query window.
* **Deep-Link Query Sharing & CLI Launch:** Generate shareable `kusto://` URI deep links that open specific clusters, databases, and pre-populated KQL scripts on teammates' machines.
* **Flexible Export Pipelines:** Export query results directly to `CSV`, `TSV`, `JSON`, `Parquet`, Excel, or paste formatted tables straight into Teams/Outlook.

---

### Essential KQL Query Recipes

```kusto
// 1. Filter telemetry logs over the last 24 hours and summarize errors by service
ServiceTelemetry
| where Timestamp > ago(24h)
| where Level == "Error"
| summarize ErrorCount = count(), AffectedUsers = dcount(UserId) by ServiceName, bin(Timestamp, 1h)
| render timechart

// 2. Inspect nested JSON payload fields and extract top failing endpoints
ApiRequests
| where Timestamp > ago(6h) and HttpStatus >= 500
| extend ErrorCode = tostring(Details.error.code), Endpoint = tostring(Details.route)
| summarize Failures = count() by Endpoint, ErrorCode
| top 15 by Failures desc

// 3. Cross-cluster join between Azure Data Explorer and Log Analytics
cluster("help.kusto.windows.net").database("Samples").StormEvents
| where StartTime > datetime(2007-06-01)
| summarize Events = count() by State
| top 10 by Events desc
```

---

### Keyboard Shortcuts & CLI Launch

| Shortcut | Action |
| :--- | :--- |
| `Shift + Enter` or `F5` | Execute the current KQL query block under the cursor |
| `Ctrl + Shift + Enter` | Execute the entire active `.kql` / `.csl` script tab |
| `Ctrl + Space` | Trigger context-sensitive KQL schema IntelliSense |
| `Ctrl + K, Ctrl + C` / `Ctrl + U` | Comment or uncomment selected KQL lines (`//`) |
| `Ctrl + Shift + F` | Auto-format and prettify KQL query indentation |
| `Ctrl + T` / `Ctrl + W` | Open a new query tab / Close current tab |

#### Command-Line & URI Launch Examples
```cmd
:: Launch Kusto.Explorer and connect directly to a cluster and database
Kusto.Explorer.exe "https://windows.net"

:: Open a specific local .kql script file on startup
Kusto.Explorer.exe "C:\Queries\Diagnostics.kql"
```

---

### Troubleshooting & FAQ

**How do I connect Kusto.Explorer to Azure Log Analytics or Microsoft Sentinel workspaces?**
In the **Connections** panel, click **Add Connection** and use the Azure Monitor Kusto proxy endpoint format:
```text
https://loganalytics.io<SubscriptionId>/resourcegroups/<ResourceGroup>/providers/microsoft.operationalinsights/workspaces/<WorkspaceName>
```

**Why does Kusto.Explorer fail to authenticate with `AADSTS` token or Conditional Access errors?**
Open **Tools -> Options -> Connections** and switch the authentication mode to **Web Account Manager (WAM) / System Browser** so Windows passes your active Entra ID Primary Refresh Token (`PRT`) and hardware MFA/FIDO2 session cleanly.

**How do I resolve ClickOnce installation blocks or offline deployment requirements?**
Use the standalone **x64 zip/installer distribution** (`Kusto.Explorer.exe`) instead of the web `.application` ClickOnce bootstrapper to run Kusto.Explorer in locked-down enterprise environments without internet ClickOnce manifest checks.

---

> **Search Keywords & Related Topics:** `Kusto.Explorer` • `Kusto Explorer Download` • `Azure Data Explorer Client` • `KQL Desktop Client` • `Kusto Query Language IDE` • `Microsoft Fabric Eventhouse Client` • `Log Analytics Kusto Explorer` • `ADX Desktop Tool` • `KQL IntelliSense Editor` • `Azure Sentinel KQL Client` • `Windows Data Analytics Tool`
