Publish a micro-application after it has been implemented under `apps/microApplications/<id>/`. The catalogue lists only applications that have been built and staged. `pnpm dev` does not discover a new application on its own.

## Verify

Within `Cursor`, on the previoulsy set up workspace:
1. Create an agent for that repository by clicking the `+` button.
1. In the Agent chat, type `/cortex-portal-verify-app` and press Enter.

The skill verifies the application, then guides you through the steps required to add a micro-application to the apps catalogue, and approve it locally.

{{% alert title="Note" %}}
The publish and approve steps can also be done using the `/cortex-portal-publish-app` skill.
{{% / alert %}}


## Where the files go

| What              | Where                                                                                        |
|-------------------|----------------------------------------------------------------------------------------------|
| Source you edit   | `/apps/microApplications/<id>/`                                                              |
| Staged build      | Each BFF apps folder for that id, including `remoteEntry.js` and `application.manifest.json` |
| Approval registry | `approved-micro-applications.json` under each BFF data folder.                               |
| Browser address   | `/apps/<id>/remoteEntry.js` on the portal origin                                             |

Keep source changes in `apps/microApplications/<id>/`. The staged files and the approval registry are outputs of build, publish, and approve.

## Remarks

### Build warning

`vite build` reports one chunk larger than 500 kB for each micro-application. That chunk is the ui-kit PrimeReact code, bundled as the shared fallback. The warning is expected and does not stop staging.

### After a portal upgrade

Replace the workspace, or take a new SDK drop. Copy only `apps/microApplications/` into the new workspace.

Within `Cursor`, on the previoulsy set up workspace:
1. Open a new `Terminal` using the `+` button, select `Terminal` then:
    1. Run the following command:
        ```powershell
        pnpm install
        pnpm build
        ```

### Known Limitations

* The manifest security block is not a scan result. Staging writes `security.scanTool` as `not-scanned` and `passed` as `true` so the manifest schema is valid. The SHA-256 of `remoteEntry.js` in that block is the real hash, and the BFF uses it to detect a stale bundle. Scan the micro-application with your own tooling before production.
* Catalogue approval is stored in the local registry only. There is no admin approval screen in this release.
* The ui-kit loads only the latin and latin-ext subsets of Poppins and Source Code Pro. Text in other scripts falls back to a system font.

If the application does not appear in the catalogue, or a flow call fails, see [Troubleshooting][].

[Troubleshooting]: {{< url path="Cortex.Reference.Troubleshooting.CortexPortal.MainDoc" >}}
