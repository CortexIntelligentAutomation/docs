Use these steps on a developer workstation after the portal installation has been tested and the installed portal's API Gateway client has been registered. See [Try it out][] and [Register the API Gateway client][]. 

{{% alert title="Note" %}}
These steps do not change the {{% ctx %}} Portal on the Web Application Server.
{{% /alert %}}

Please ensure that the [Developer Workstation Requirements][] have been read and met before taking these steps.

## Make Artefacts Available

1. Copy the following artefacts to a folder on the workstation, e.g. `C:\Install`:
    * Cortex Innovation {{< version >}} - Portal SDK.zip
    * Cortex Innovation {{< version >}} - Portal Studio packages.zip
1. Open a Windows PowerShell (x64) window.
1. Navigate PowerShell to inside the folder containing the artefacts using the following command, modifying the path as necessary:

    ```powershell
    cd "C:\Install"
    ```

1. Ensure that the artefacts have not been blocked by the operating system by running the following command:

    ```powershell
    Unblock-File -Path ".\Cortex Innovation {{< version >}} - Portal SDK.zip", ".\Cortex Innovation {{< version >}} - Portal Studio packages.zip"
    ```

1. Extract each file to a folder with the same name in the same folder, e.g. extract `Cortex Innovation {{< version >}} - Portal SDK.zip` to `C:\Install\Cortex Innovation {{< version >}} - Portal SDK`.

## Setup local admin user

1. Open a Windows PowerShell (x64) window as administrator.
1. Run the following command, replacing the values of `<admin-username>`, `<admin-password>` and `<admin-displayname>` before pasting:
    ```powershell
        [Environment]::SetEnvironmentVariable('Cortex__LocalPassword__BootstrapUsername', '<admin-username>', 'User')
        [Environment]::SetEnvironmentVariable('Cortex__LocalPassword__BootstrapPassword', '<admin-password>', 'User')
        [Environment]::SetEnvironmentVariable('Cortex__LocalPassword__BootstrapDisplayName', '<admin-displayname>', 'User')
    ```

{{% alert title="Important" color="warning" %}}
If [Grok Build][] (nee Cursor) was started previous to this step, please close all instance of [Grok Build][] (nee Cursor), and open it again.
{{% /alert %}}

## Initialise [Grok Build][] (nee Cursor) workspace

1. Open [Grok Build][] (nee Cursor)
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

Within [Grok Build][] (nee Cursor), on the previoulsy set up workspace:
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

Within [Grok Build][] (nee Cursor), on the previoulsy set up workspace:
1. Open a `Terminal` using the `+` button, select `Terminal` then:
1. Run the following command to start up the dev environment:
    ```powershell
    pnpm build
    ```

This builds `apps/microApplications/calculator` and `apps/microApplications/onboard-user`, and approve them.

## Start the workspace

Within [Grok Build][] (nee Cursor), on the previoulsy set up workspace:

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

The local development environment needs its own API Gateway client registration, separate from the installed {{% ctx %}} Portal.

1. Sign in with the previously configured local admin user.
1. Open `http://localhost:5173/api-gateway-client` and register the workspace client with the {{% ctx %}} API Gateway as follows:
    | Name                              | Description |
    |-----------------------------------|-------------|
    | `API Gateway basic auth username` | The {{% ctx %}} API Gateway Basic Auth user, i.e. the value used for `ServiceFabricApiGatewayBasicAuthUsername` when installing {{% ctx %}} Gateway. See the {{% ctx %}} Gateway installation script configuration for a [single server without HA][Gateway Single Server] or [multiple servers with HA][Gateway Multiple Server] for the value specified. |
    | `API Gateway basic auth password` | The password for the user specified in `API Gateway basic auth username`, in plain text (not {{% ctx %}} Encrypted). |
    | `Credential kind`                 | The type of credential the workspace uses to authenticate as the API Gateway client. Select `Client secret` or `Client certificate`. |
    | `Client secret`                   | If `Credential kind` is `Client secret`, enter a secret of your choice, in plain text (not {{% ctx %}} Encrypted). Store it securely for future use. |
    | `Client certificate (PEM)`        | If `Credential kind` is `Client certificate`, configure this value with the client certificate. |
    | `Private key (PEM)`               | If `Credential kind` is `Client certificate`, configure this value with the private key. |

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

1. Sign in with a domain account, or the local admin user.
1. Confirm that the catalogue lists Calculator and Onboard User.
1. Open an application by selecting its name.

`Calculator` and `Onboard User` are examples. They can be removed later, but it is recommended to keep them in your local workspace as reference applications.

Creating, changing, and removing micro-applications is covered in [Develop micro-applications][].

[Grok Build]: {{< url path="Grok.Pricing" >}}
[Configure {{% ctx %}} Portal Installation Script]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.ConfigurePortalInstallationScript" >}}
[Create a package]: {{< url path="Cortex.Tutorials.Administration.PackageManagement.CreatePackage" >}}
[Develop micro-applications]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.DevelopMicroApplications" >}}
[Developer Workstation Requirements]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.DeveloperWorkstationRequirements" >}}
[Gateway Multiple Server]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.ConfigureCortexGatewayInstallationScriptNew2" >}}
[Gateway Single Server]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.ConfigureCortexGatewayInstallationScriptNew" >}}
[Import individual flows]: {{< url path="Cortex.Tutorials.Administration.StudioImport.ImportIndividualFlows" >}}
[Manage flow access]: {{< url path="Cortex.Tutorials.Administration.StudioAuthorisation.ManageFlowAccess" >}}
[Publish a package version]: {{< url path="Cortex.Tutorials.Administration.PackageManagement.PublishPackage" >}}
[Register the API Gateway client]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClient" >}}
[Register the API Gateway client for the SDK]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClientSdk" >}}
[Try it out]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.TryItOut" >}}
