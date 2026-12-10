Publishing adds a micro-application to the apps catalogue of the developer workspace, so it can be opened in the {{% ctx %}} Portal. It has two steps:

1. **Stage** – the micro-application is built and copied to the catalogue.
1. **Approve** – the micro-application is marked as approved, so it is listed in the catalogue.

The skills guide the agent through both steps. There is no need to run commands in a terminal.

{{% alert title="Note" %}}
Publishing adds the micro-application to the developer workspace only. It does not change the {{% ctx %}} Portal on the Web Application Server.
{{% /alert %}}

To make the micro-application available on the Web Application Server, see [Publish to the Web Application Server][].

## Publish After Creating or Changing a Micro-application

After `/cortex-portal-create-app` or `/cortex-portal-develop-app` has written the code, the agent checks the micro-application (lint, test and build), then asks to publish it:

1. When the agent asks `Add <id> to the local apps catalogue now?`, answer `yes`.
1. Wait for the agent to confirm that the micro-application is staged.
1. When the agent asks `Mark <id> as approved in the local catalogue?`, answer `yes`.
1. Wait for the agent to confirm that the micro-application is approved.

## Publish an Existing Micro-application

To publish a micro-application that was not published when it was created or changed:

Within [Grok Build][] (nee Cursor), on the previously set up workspace:

1. Create a new agent by clicking the `+` button.
1. In the Agent chat, type `/cortex-portal-verify-app` and press `Enter`.
1. When asked, enter the `App id` of the micro-application.
1. Wait while the agent checks the micro-application. If a check fails, ask the agent to fix it.
1. Answer `yes` to `Add <id> to the local apps catalogue now?`, then `yes` to `Mark <id> as approved in the local catalogue?`.

{{% alert title="Note" %}}
`/cortex-portal-publish-app` can also be used. It stages and approves the micro-application without running lint and tests first.
{{% /alert %}}

## Open the Micro-application

1. Ensure the workspace is running. See [Start the workspace][].
1. In a browser, open `http://localhost:5173`, or refresh the page if it is already open.
1. Sign in, and select the micro-application in the catalogue.

If the micro-application does not appear in the catalogue, or a flow call fails, see [Troubleshooting][].

## Where the Files Go

| What              | Where                                                                                                                                                                              |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Source code       | `apps/microApplications/<id>/`. Only change files here.                                                                                                                            |
| Staged build      | The `apps/<id>/` folder of each BFF in the workspace, including `remoteEntry.js` and `application.manifest.json`, e.g. `eng/bff-host/apps/<id>/`.                                  |
| Approval registry | `approved-micro-applications.json` in the `data` folder of the BFF in the workspace, e.g. `eng/bff-host/data/approved-micro-applications.json`. See [Approval Registry Entries][]. |
| Browser address   | `/apps/<id>/remoteEntry.js` on the {{% ctx %}} Portal address.                                                                                                                     |

In the developer workspace, the staged build and the approval registry are created by publishing. Do not change them by hand. On the Web Application Server, they are copied and changed by hand, as described in [Publish to the Web Application Server][].

## Approval Registry Entries

`approved-micro-applications.json` lists the micro-applications that the {{% ctx %}} Portal knows about. It contains one entry for each micro-application, in the `applications` array:

```json
{
  "applications": [
    {
      "folderName": "calculator",
      "id": "calculator",
      "title": "Calculator",
      "description": "Calculator micro-application",
      "approved": true,
      "remoteEntryUrl": "/apps/calculator/remoteEntry.js",
      "remoteName": "calculator",
      "exposedModule": "./App",
      "parentId": null
    }
  ]
}
```

| Name             | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `folderName`     | The name of the micro-application folder under `apps/microApplications/` in the developer workspace. It is written by publishing for reference only, and is not read by the {{% ctx %}} Portal.                                                                                                                                                                                                                                                                                                                                       |
| `id`             | The unique identifier of the micro-application. It must be the same as `id` in the `application.manifest.json` of the staged build, otherwise the micro-application is not listed in the catalogue. Each entry must have a different `id`.                                                                                                                                                                                                                                                                                            |
| `title`          | The name of the micro-application shown in the catalogue.                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `description`    | A short description of the micro-application. Can be `null`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `approved`       | Whether the micro-application is listed in the catalogue:<br /><br />`true` lists the micro-application in the catalogue, as long as its staged build passes the checks described below.<br /><br />`false` hides the micro-application from the catalogue. The entry and the staged build are kept, so it can be listed again by setting the value back to `true`.<br /><br />Staging adds a new entry with `false`. Approving sets it to `true`. Staging an existing entry again, e.g. using `pnpm build`, keeps its current value. |
| `remoteEntryUrl` | The address of the micro-application's `remoteEntry.js`, in the form `/apps/<folder>/remoteEntry.js`, where `<folder>` is the name of the staged build folder under `apps`. It must start with `/apps/`. Do not add the IIS application name, e.g. `/portal`, as the {{% ctx %}} Portal adds it.                                                                                                                                                                                                                                      |
| `remoteName`     | The Module Federation name of the micro-application. It must be the same as `name` in the `federation({ ... })` section of the micro-application's `vite.config.ts`.                                                                                                                                                                                                                                                                                                                                                                  |
| `exposedModule`  | The module of the micro-application that the {{% ctx %}} Portal opens. Use `./App`.                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `parentId`       | Reserved for grouping micro-applications in the catalogue in a later release. Use `null`.                                                                                                                                                                                                                                                                                                                                                                                                                                             |

An entry with `approved` set to `true` is only listed in the catalogue if its staged build folder:

* Contains an `application.manifest.json` that is valid, and has the same `id` as the entry.
* Is compatible with the version of the {{% ctx %}} Portal that is running.
* Contains the `remoteEntry.js` file described in its manifest, unchanged since it was staged.

If any of these checks fails, the micro-application is not listed, and the reason is written to the {{% ctx %}} Portal logs.

The file is read each time the catalogue is requested, so changes take effect when the browser is refreshed. There is no need to restart the {{% ctx %}} Portal or IIS.

### Add or Change an Entry

1. Open `approved-micro-applications.json` with a text editor.
1. Make one of the following changes:
    * To add a micro-application, copy its entry from the `approved-micro-applications.json` of the developer workspace where it was published, and paste it into the `applications` array. Separate it from the other entries with a comma.
    * To list a micro-application in the catalogue, set `approved` to `true`.
    * To hide a micro-application from the catalogue, set `approved` to `false`.
    * To change the name or description shown in the catalogue, change `title` or `description`.
    * To remove a micro-application, delete its entry, including the comma that separates it from the other entries.
1. Check that the file is still valid JSON. `true`, `false` and `null` are lowercase, and are not in quotes.
1. Save the file.
1. Refresh the {{% ctx %}} Portal in the browser.

{{% alert title="Note" %}}
In the developer workspace, prefer publishing to changing the file by hand. Publishing creates the entry with the correct `id`, `remoteEntryUrl` and `remoteName`.
{{% /alert %}}

## Publish to the Web Application Server

To make a micro-application available to the users of the {{% ctx %}} Portal installed on the Web Application Server, copy its staged build from the developer workspace to the {{% ctx %}} Portal installation folder, then add its entry to the approval registry of the installation.

Before starting, ensure that:

* The micro-application is [published][Publish After Creating or Changing a Micro-application] and works in the developer workspace.
* The developer workspace was set up from the `Cortex Innovation {{< version >}} - Portal SDK.zip` of the same release as the installed {{% ctx %}} Portal. A micro-application built with a different release may not pass the compatibility check, and is then not listed.
* The flows called by the micro-application are published in a package, and user authorisation is configured, on the {{% ctx %}} API Gateway used by the installed {{% ctx %}} Portal. This may be a different {{% ctx %}} API Gateway from the one used by the developer workspace.

{{% alert title="Important" color="warning" %}}
Staging does not scan the micro-application for vulnerabilities. Scan it with your own tooling, and follow your organisation's approval process, before copying it to a production environment.
{{% /alert %}}

### Copy the Staged Build

1. On the developer workstation, in the developer workspace folder, locate the `eng/bff-host/apps/<id>/` folder of the micro-application, e.g. `eng/bff-host/apps/calculator/`.
1. Copy the folder to the Web Application Server, e.g. to `C:\Install`.
1. On the Web Application Server, locate the {{% ctx %}} Portal installation folder. This is the physical path of the {{% ctx %}} Portal application in IIS, e.g. `C:\inetpub\wwwroot\Cortex\portal`, based on the `WebRootFolder`, `SiteName` and `ApplicationName` used in [Configure {{% ctx %}} Portal Installation Script][]. To find it in IIS Manager, select the `portal` application under the site, then click `Explore`.
1. Back up the `data\approved-micro-applications.json` file of the installation folder.
1. If the installation folder already contains an `apps\<id>\` folder for the micro-application, rename the folder, or back up the previous version of the application.
1. Copy the micro-application folder into the `apps` folder of the installation folder, e.g. to `C:\inetpub\wwwroot\Cortex\portal\apps\calculator\`. The folder must directly contain `remoteEntry.js` and `application.manifest.json`.

### Approve the Micro-application

1. On the Web Application Server, open `data\approved-micro-applications.json` in the {{% ctx %}} Portal installation folder with a text editor.
1. If the micro-application has no entry yet, copy its entry from `eng/bff-host/data/approved-micro-applications.json` in the developer workspace, and add it to the `applications` array. See [Add or Change an Entry][].
1. Ensure that `approved` is set to `true` for the micro-application.
1. Save the file.

### Check the Micro-application

1. In a browser, open the {{% ctx %}} Portal, e.g. `https://server.domain.com/portal`, or refresh the page if it is already open.
1. Sign in, and check that the micro-application is listed in the catalogue.
1. Open the micro-application, and check that its flow calls succeed.

{{% alert title="Note" %}}
If the micro-application is not listed, check the {{% ctx %}} Portal logs on the Web Application Server, by default in `%ProgramData%\Cortex\Portal\Logs`, for the reason. See also [Troubleshooting][].
{{% /alert %}}

### Update or Remove a Micro-application

* To update a micro-application, publish the new version in the developer workspace, then repeat [Copy the Staged Build][]. The existing entry in `approved-micro-applications.json` can be kept, unless its `title` or `description` should change.
* To hide a micro-application, set `approved` to `false` in `approved-micro-applications.json`.
* To remove a micro-application, delete its entry from `approved-micro-applications.json`, then delete its `apps\<id>\` folder from the installation folder.

## Remarks

### Build Warning

During the build, `vite build` warns that one chunk is larger than 500 kB. That chunk is the shared ui-kit code, bundled as a fallback. The warning is expected, and does not stop publishing.

### After a Portal Upgrade

1. Set up a new workspace from the new `Cortex Innovation {{< version >}} - Portal SDK.zip`.
1. Copy the `apps/microApplications/` folder from the old workspace into the new workspace.
1. Within [Grok Build][] (nee Cursor), on the new workspace, open a new `Terminal` using the `+` button, select `Terminal`, then run the following command so that the copied micro-applications are recognised:

    ```powershell
    pnpm install
    ```

1. For each copied micro-application, [publish it][Publish an Existing Micro-application] using `/cortex-portal-verify-app`. This checks that it still works with the new version, then stages and approves it.

{{% alert title="Note" %}}
Upgrading the {{% ctx %}} Portal on the Web Application Server replaces `data\approved-micro-applications.json` in the installation folder with the one from the new package, so the entries added by hand are removed. Before upgrading, back up that file.  
{{% /alert %}}

{{% alert title="Note" %}}
After upgrading, for each micro-application, publish it in the new workspace as above, then [publish it to the Web Application Server][Publish to the Web Application Server] again, using the backed up file to restore its entry.
{{% /alert %}}

### Known Limitations

* The manifest security block is not a scan result. Staging writes `security.scanTool` as `not-scanned` and `passed` as `true` so the manifest schema is valid. The SHA-256 of `remoteEntry.js` in that block is the real hash, and the BFF uses it to detect a stale bundle. Scan the micro-application with your own tooling before production.
* Catalogue approval is stored in `approved-micro-applications.json` only, and is changed by publishing in the developer workspace or by editing the file on the Web Application Server. There is no admin approval screen in this release.
* The ui-kit loads only the latin and latin-ext subsets of Poppins and Source Code Pro. Text in other scripts falls back to a system font.

[Add or Change an Entry]: {{< ref "#add-or-change-an-entry" >}}
[Approval Registry Entries]: {{< ref "#approval-registry-entries" >}}
[Configure {{% ctx %}} Portal Installation Script]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.ConfigurePortalInstallationScript" >}}
[Copy the Staged Build]: {{< ref "#copy-the-staged-build" >}}
[Grok Build]: {{< url path="Grok.Pricing" >}}
[Publish After Creating or Changing a Micro-application]: {{< ref "#publish-after-creating-or-changing-a-micro-application" >}}
[Publish an Existing Micro-application]: {{< ref "#publish-an-existing-micro-application" >}}
[Publish to the Web Application Server]: {{< ref "#publish-to-the-web-application-server" >}}
[Start the workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.StartWorkspace" >}}
[Troubleshooting]: {{< url path="Cortex.Reference.Troubleshooting.CortexPortal.MainDoc" >}}
