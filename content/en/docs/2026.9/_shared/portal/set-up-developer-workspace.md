Use these steps on a developer workstation after the portal installation has been tested and the installed portal's API Gateway client has been registered. See [Try it out][] and [Register the API Gateway client][]. These steps do not change the portal on the Web Application Server.

{{< section "/portal/developer-workstation-requirements.md" >}}

## Setup local admin user

1. Open a Windows PowerShell (x64) window as administrator.
1. Run the following command, replacing the values of `<admin-username>`, `<admin-password>` and `<admin-displayname>` before pasting:
    ```powershell
        [Environment]::SetEnvironmentVariable('Cortex__LocalPassword__BootstrapUsername', '<admin-username>', 'User')
        [Environment]::SetEnvironmentVariable('Cortex__LocalPassword__BootstrapPassword', '<admin-password>', 'User')
        [Environment]::SetEnvironmentVariable('Cortex__LocalPassword__BootstrapDisplayName', '<admin-displayname>', 'User')
    ```

{{% alert title="Important" color="warning" %}}
If Grok Build (nee Cursor) was started previous to this step, please close all instance of Grok Build (nee Cursor), and open it again.
{{% /alert %}}

## Initialise Grok Build (nee Cursor) workspace

1. Extract `Cortex Innovation {{< version >}} - Portal SDK.zip` to a folder on the workstation, for example `C:\Install\Cortex Innovation {{< version >}} - Portal SDK`.
1. Open Grok Build (nee Cursor)
1. Within the repositories side menu:
    1. Click on the add repository icon
    1. Select `Use Existing...` > `Open Folder`
    1. Browse to the previously extracted `{{% ctx %}} Portal SDK` folder
    1. Click the `Select Folder` button
1. Once the repository is opened, click on the side menu icon (next to the `IDE` grey button)
1. Open a `Terminal` using the `+` button, select `Terminal` then:
    1. To install and activate PNPM 11.21.0, then install the workspace dependencies, run the following commands into the `Terminal`:

        ```powershell
        npm install -g corepack
        corepack enable
        corepack prepare pnpm@11.21.0 --activate
        pnpm install
        ```

## Configure the BFF host

Within Grok Build (nee Cursor), on the previoulsy set up workspace:
1. Open a new `Terminal` using the `+` button, select `Terminal` then:
    1. Run the following command to start up the dev environment:
        ```powershell
        pnpm dev
        ```
    1. Once the following message are displayed, press `Ctrl`+`C` to stop the dev environment:
        ```powershell
        Created eng/bff-host/appsettings.json from appsettings.template.json. SetCortex:ApiGateway:BaseUrl in it to reach your CORTEX API Gateway (see Getting-Started.md).
        Created data/approved-micro-applications.json from approved-micro-applications.example.json. Publish and approve add apps; refresh the browser while the BFF is running (see Getting-Started.md).
        ```
1. Open the `Files` browser using the `+` button, select `Files` then:
    1. Open `eng/bff-host/appsettings.json`.
    1. Set `Cortex > ApiGateway > BaseUrl` to the {{% ctx %}} API Gateway, for example `https://server.domain.com:8722`, then save the file.

## Build and stage the reference applications

The catalogue lists only applications that have been built and staged.  
This is usually done for newly created application, but the demo catalogue can be initialised by performing the following steps:

Within Grok Build (nee Cursor), on the previoulsy set up workspace:
1. Open a `Terminal` using the `+` button, select `Terminal` then:
1. Run the following command to start up the dev environment:
    ```powershell
    pnpm build
    ```

This builds `apps/microApplications/calculator` and `apps/microApplications/onboard-user`, and approve them.

## Start the workspace

Within Grok Build (nee Cursor), on the previoulsy set up workspace:

1. Open a `Terminal` using the `+` button, select `Terminal` then:
    1. Run the following command to start up the dev environment:
        ```powershell
        pnpm dev
        ```
    1. Wait for the following message to be displayed:
        ```powershell
        VITE v6.4.4  ready in 1055 ms

        ➜  Local:   http://localhost:5173/
        ➜  Network: use --host to expose
        ➜  press h + enter to show help
        ```
1. Within a browser, open `http://localhost:5173`. The sign-in page is displayed.

## Sign in and register the API Gateway client

The local development environment needs the 

1. Sign in with the previously configured local admin user.
1. Open `http://localhost:5173/api-gateway-client` and register the workspace client with the {{% ctx %}} API Gateway as follows:
    | Name                              | Description                                                                                                                                                                                                                             |
    |-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | `API Gateway basic auth username` | Configure this value with a username that can be used to make HTTPS requests to the API Gateway Service using Basic Authentication. This username will be used by {{% ctx %}} Portal for all HTTPS requests to the API Gateway Service. |
    | `API Gateway basic auth password` | Configure this value with the password for the username specified for `PI Gateway basic auth username`.                                                                                                                                 |
    | `Credential kind`                 | Select between `Client secret` and `Client certificate`.                                                                                                                                                                                |
    | `Client secret`                   | If `Credential Kind` is `Client secret`, configure this value with a secret. Store it for future use.                                                                                                                                   |
    | `Client certificate (PEM)`        | If `Credential Kind` is `Client certificate`, configure this value with the client certificate.                                                                                                                                         |
    | `Private key (PEM)`               | If `Credential Kind` is `Client certificate`, configure this value with the private key.                                                                                                                                                |

## Prepare the reference flows

The provided example applications, `Calculator` and `Onboard User`, call flows on the {{% ctx %}} API Gateway.  

To be able to try them, two packages must be configured: 
 * `CalculatorPkg`
 * `UserOnboardingPkg`

### CalculatorPkg

1. Import the Studio export from `eng/flow-packages/CalculatorStudioPkg/` into {{% ctx %}} Studio. See [Import individual flows][].
1. Create a gateway package named `CalculatorPkg` that includes the `Calculator` flow, and publish it. See [Create a package][] and [Publish a package version][].
1. Configure user authorisation for the accounts that will run Calculator. See [Manage flow access][].

### UserOnboardingPkg

1. Import `eng/flow-packages/HumanInTheLoopStudioPkg/` first. See [Import individual flows][].
1. Import `eng/flow-packages/UserOnboardingStudioPkg/`.
1. Create a gateway package named `UserOnboardingPkg` and publish it. See [Create a package][] and [Publish a package version][].

## Open the reference applications

1. Sign out and sign in with a domain account, or stay signed in as `dev`.
1. Confirm that the catalogue lists Calculator and Onboard User.
1. Open an application by selecting its name.

Calculator is an example. It can be removed later. In the Agent chat, type `/cortex-portal-remove-app` and press Enter.

## What to read in the workspace

1. Open `portal-release.json` and confirm `releaseVersion`, `gitCommit`, and the component versions.
1. Read `AGENTS.md` and the blueprint pair in `docs/ai/`.
1. See `docs/testing.md` for the verify commands.
1. Open a Windows PowerShell (x64) window as administrator.
1. Navigate PowerShell to inside the extracted folder using the following command, modifying the path as necessary:

    ```powershell
    cd "C:\Install\Cortex Innovation {{< version >}} - Portal SDK"
    ```

1. Type the following command into PowerShell to list the BFF content root and the staging paths.

    ```powershell
    node scripts/portal-workspace-profile.mjs
    ```

Creating, changing, and removing micro-applications is covered in [Develop micro-applications][].

[Configure {{% ctx %}} Portal Installation Script]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.ConfigurePortalInstallationScript" >}}
[Create a package]: {{< url path="Cortex.Tutorials.Administration.PackageManagement.CreatePackage" >}}
[Develop micro-applications]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.DevelopMicroApplications" >}}
[Import individual flows]: {{< url path="Cortex.Tutorials.Administration.StudioImport.ImportIndividualFlows" >}}
[Manage flow access]: {{< url path="Cortex.Tutorials.Administration.StudioAuthorisation.ManageFlowAccess" >}}
[Publish a package version]: {{< url path="Cortex.Tutorials.Administration.PackageManagement.PublishPackage" >}}
[Register the API Gateway client]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClient" >}}
[Register the API Gateway client for the SDK]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClientSdk" >}}
[Try it out]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.TryItOut" >}}
