Publishing adds a micro-application to the apps catalogue of the developer workspace, so it can be opened in the {{% ctx %}} Portal. It has two steps:

1. **Stage** – the micro-application is built and copied to the catalogue.
1. **Approve** – the micro-application is marked as approved, so it is listed in the catalogue.

The skills guide the agent through both steps. There is no need to run commands in a terminal.

{{% alert title="Note" %}}
Publishing adds the micro-application to the developer workspace only. It does not change the {{% ctx %}} Portal on the Web Application Server.
{{% /alert %}}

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

| What              | Where                                                                                                             |
|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Source code       | `apps/microApplications/<id>/`. Only change files here.                                                           |
| Staged build      | The `apps/<id>/` folder of each BFF in the workspace, including `remoteEntry.js` and `application.manifest.json`. |
| Approval registry | `approved-micro-applications.json` in the `data` folder of each BFF in the workspace.                             |
| Browser address   | `/apps/<id>/remoteEntry.js` on the {{% ctx %}} Portal address.                                                    |

The staged build and the approval registry are created by publishing. Do not change them by hand.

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

### Known Limitations

* The manifest security block is not a scan result. Staging writes `security.scanTool` as `not-scanned` and `passed` as `true` so the manifest schema is valid. The SHA-256 of `remoteEntry.js` in that block is the real hash, and the BFF uses it to detect a stale bundle. Scan the micro-application with your own tooling before production.
* Catalogue approval is stored in the local registry only. There is no admin approval screen in this release.
* The ui-kit loads only the latin and latin-ext subsets of Poppins and Source Code Pro. Text in other scripts falls back to a system font.

[Grok Build]: {{< url path="Grok.Pricing" >}}
[Publish an Existing Micro-application]: {{< ref "#publish-an-existing-micro-application" >}}
[Start the workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.StartWorkspace" >}}
[Troubleshooting]: {{< url path="Cortex.Reference.Troubleshooting.CortexPortal.MainDoc" >}}
