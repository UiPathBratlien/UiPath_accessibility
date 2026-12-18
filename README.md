# Cisa 508c — cisa.gov Accessibility (Section 508) Test

A UiPath low-code test project that checks every page of <https://www.cisa.gov/> for
accessibility problems. For each page it runs the UiPath **Accessibility Check** activity
(axe-core rules, WCAG / Section 508), writes the result to a CSV report, and fails the test if any
page has violations.

## How it works

The test case `508c cisa.gov.xaml` follows Given / When / Then:

| Step | What happens |
|---|---|
| **Given** | Reads `https://www.cisa.gov/sitemap.xml` (and the child sitemaps it lists), keeps only HTML pages (PDFs, Office files, images etc. are skipped), limits the list to `in_MaxPages`, and creates the CSV report. |
| **When** | One **Use Browser** card attached to Chrome loops over the pages: **Go To URL** → **Accessibility Check** → append a row to the CSV. A page that fails to load or check is recorded as `ERROR` and the loop continues. |
| **Then** | Two verifications: *no page has accessibility violations* and *every page could be checked*. Both continue on failure so you always get both results. |

The page list comes from the sitemap rather than following links, so it is complete and fast.
At the time of writing the sitemap lists ~15,400 HTML pages (~5 seconds each ≈ 21 hours for all).

## Prerequisites

| Requirement | Notes |
|---|---|
| UiPath Studio / Robot **26.10** or later | Project targets Windows, VB expressions, .NET 10. |
| **Google Chrome** with the **UiPath Browser Extension** enabled | The browser target is Chrome only. Install the extension from Studio → *Tools → Extensions* or via the Robot installer. |
| Internet access to `www.cisa.gov` | From the machine running the robot. |
| Packages (restored automatically) | `UiPath.System.Activities` 26.10.1, `UiPath.Testing.Activities` 26.10.0, `UiPath.UIAutomation.Activities` 26.10.8 |

## Arguments

All arguments are **text** (String) so they can be set as Test Manager / Orchestrator parameters.

| Argument | Default | Meaning |
|---|---|---|
| `in_MaxPages` | `10` | Number of pages to check. `0` = all pages. Empty = 10. Must be a whole number, otherwise the run fails. |
| `in_SaveRawJson` | `False` | `True` (any case) also saves each page's full axe result as `00001.json`, `00002.json`, … — this has the rule names and the failing elements. |
| `in_ReportFolder` | *(empty)* | Folder for the report. Empty = `AccessibilityReports\<yyyyMMdd_HHmmss>` under the robot's working directory. Set this to a shared path for unattended runs. |
| `in_SitemapUrl` | `https://www.cisa.gov/sitemap.xml` | Sitemap (or sitemap index) to read the page list from. |

## Output

`cisa_508_results.csv` in the report folder:

```
Index,Url,Status,Violations,Passes,Incomplete,Inapplicable,Error
1,"https://www.cisa.gov/",FAIL,2,47,2,40,
```

`Status` is `PASS`, `FAIL` (has violations) or `ERROR` (page could not be opened or checked;
message in `Error`). The CSV holds counts only — run with `in_SaveRawJson=True` to see which rules failed.

## Set up and run locally (Studio)

1. Open the project folder in UiPath Studio (open `project.json`).
2. Make sure Chrome has the UiPath extension enabled.
3. Open `508c cisa.gov.xaml` and click **Run File** (or **Debug File**). Change `in_MaxPages` in the
   *Arguments* panel for a bigger or smaller run.
4. Open the CSV from the folder shown in the log (`Found N HTML pages to check. Report: …`).

From the command line with the UiPath CLI:

```
uip rpa run --file-path "508c cisa.gov.xaml" --input-arguments "in_MaxPages=5" --project-dir "<path to this folder>"
```

The run drives Chrome on your desktop — don't use the browser while it runs.

## Publish to Orchestrator

From Studio: **Publish** → Orchestrator tenant feed.

From the CLI:

```
uip login --authority <your-cloud-host>          # e.g. cloud.uipath.com; opens a browser
uip login tenant set <TenantName>
uip rpa pack . <output-folder>
uip rpa publish <output-folder>/Cisa.508c.<version>.nupkg   # goes to the tenant processes feed
```

## Set up in Test Manager

1. **Orchestrator** → your tenant → folder (e.g. *Shared*) → **Automations → Processes → Add process**
   → select **Cisa.508c** (latest version). After each new publish, update the process to the new version.
2. **Test Manager** → your project → **Test Cases**: link the *508c cisa.gov* test case to the
   Cisa.508c automation (or import it from Orchestrator **Testing → Test Cases**). Refresh the link
   after a new version so the parameters stay in sync.
3. **Test Sets** → create a test set containing the test case. In the test set's parameters, set
   `in_MaxPages` (e.g. `10` for a smoke run, `0` for the full site) and optionally `in_SaveRawJson`
   and `in_ReportFolder`. Use separate test sets for different sizes, e.g. *CISA smoke* (10) and
   *CISA full* (0).
4. Run the test set on a robot whose machine has Chrome with the UiPath extension.
   The test result is **Failed** when any page has violations; the verification messages give the
   counts and the report path.

## Project layout

| Path | Purpose |
|---|---|
| `508c cisa.gov.xaml` | The accessibility test case. |
| `TestCase.xaml` | Empty template test case created with the project. |
| `project.json` | Manifest: dependencies, test case registration. |
| `.objects/` | Object Repository — app **CISA**, screen **CISA Page** (Chrome, `https://www.cisa.gov/*`). |
| `AccessibilityReports/` | Local run output (not needed in source control). |
| `.local/` | Generated by Studio — don't edit or commit. |

## Known limitations / ideas

- Pages are always checked in sitemap order, so `in_MaxPages=N` checks the same first N pages each run.
  A start-offset argument would allow batching the full site across several runs.
- Accessibility Check covers what axe-core can test automatically; manual 508 review is still
  needed for items reported as *Incomplete*.
- The workflow has 40 activities, above the analyzer's 30 recommendation (warning only).

Sample Report AccessibilityReport-BCISA_1-2026-12-17_18-53-22 of results in test manager
