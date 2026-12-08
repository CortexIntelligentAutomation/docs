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

## Change the Local Admin User

The developer workspace has its own local admin user, which is created when the workspace starts. By default, its username is `dev` and its password is `dev-password`. To use a different username and password:

1. Open a Windows PowerShell (x64) window.
1. Run the following commands, replacing `<admin-username>`, `<admin-password>` and `<admin-displayname>` with the values to use:

    ```powershell
    [Environment]::SetEnvironmentVariable('Cortex__LocalPassword__BootstrapUsername', '<admin-username>', 'User')
    [Environment]::SetEnvironmentVariable('Cortex__LocalPassword__BootstrapPassword', '<admin-password>', 'User')
    [Environment]::SetEnvironmentVariable('Cortex__LocalPassword__BootstrapDisplayName', '<admin-displayname>', 'User')
    ```

{{% alert title="Important" color="warning" %}}
These values are stored in plain text in user environment variables on the workstation. Do not use the password of a real account.

If Grok Build (nee Cursor) is already open, close all of its windows and open it again so that it uses the new values.
{{% /alert %}}

## Initialise the Workspace

1. Open [Grok Build][] (nee Cursor).
1. Within the repositories side menu:
    1. Click on the add repository icon.
    1. Select `Use Existing...` > `Open Folder`.
    1. Browse to the previously extracted `Cortex Innovation {{< version >}} - Portal SDK` folder.
    1. Click the `Select Folder` button.
1. Once the repository is opened, click on the side menu icon (next to the `IDE` grey button).
1. Open a `Terminal` using the `+` button, select `Terminal` then:
    1. To install and activate PNPM 11.21.0, then install the workspace dependencies, run the following commands into the `Terminal`:

        ```powershell
        npm install -g corepack
        corepack enable
        corepack prepare pnpm@11.21.0 --activate
        pnpm install
        ```

## Configure the BFF host

Within [Grok Build][] (nee Cursor), on the previously set up workspace:

1. Open a new `Terminal` using the `+` button, select `Terminal` then:
    1. Run the following command to start up the dev environment:

        ```powershell
        pnpm dev
        ```

    1. Once the following messages are displayed, press `Ctrl`+`C` to stop the dev environment:

        ```powershell
        Created eng/bff-host/appsettings.json from appsettings.template.json. Set Cortex:ApiGateway:BaseUrl in it to reach your CORTEX API Gateway (see Getting-Started.md).
        Created data/approved-micro-applications.json from approved-micro-applications.example.json. Publish and approve add apps; refresh the browser while the BFF is running (see Getting-Started.md).
        ```

1. Open the `Files` browser using the `+` button, select `Files` then:
    1. Open `eng/bff-host/appsettings.json`.
    1. Update `Cortex > Environment`, appending a unique value to the end of `CP`, for example `CP-workstation-1`, unless the workspace should share the same data as another {{% ctx %}} Portal installation or developer workspace. See the note below.
    {{% alert title="Note" %}}
`Cortex > Environment` keeps the workspace's data separate from the installed {{% ctx %}} Portal and from other developer workspaces using the same {{% ctx %}} API Gateway. Use a unique value unless the workspace should share the same data as another {{% ctx %}} Portal installation or developer workspace.
    {{% /alert %}}
    1. Set `Cortex > ApiGateway > BaseUrl` to the {{% ctx %}} API Gateway that the workspace should use, for example `https://server.domain.com:8722/`. This is typically the same value as `ServiceFabricApiGatewayEndpoint` in [Configure {{% ctx %}} Portal Installation Script][]. If that {{% ctx %}} API Gateway is part of a production environment, use the {{% ctx %}} API Gateway of a non-production environment instead, such as a development or test environment.
    1. Update `Cortex > ApiGateway > ClientId`, appending a unique value to the end of `portal-api-gateway-client`, for example `portal-api-gateway-client-workstation-1`.
    {{% alert title="Note" %}}
`Cortex > ApiGateway > ClientId` must be unique to each workspace, so that the workspace has its own identity on the {{% ctx %}} API Gateway.
    {{% /alert %}}
    1. Save the file.




## Build the Reference Applications

The workspace includes two example micro-applications, `Calculator` and `Onboard User`. They are already approved in the catalogue, but must be built before they can be opened.

Within [Grok Build][] (nee Cursor), on the previously set up workspace:

1. Open a `Terminal` using the `+` button, select `Terminal` then:
    1. Run the following command to build and stage every micro-application in the workspace:

        ```powershell
        pnpm build
        ```

## Start the workspace

Within [Grok Build][] (nee Cursor), on the previously set up workspace:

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

The developer workspace must also register its client with the {{% ctx %}} API Gateway. As `Cortex > ApiGateway > ClientId` was made unique in [Configure the BFF host][], the workspace registers its own client, separate from the installed {{% ctx %}} Portal, and uses its own client secret.

1. Sign in with the workspace local admin user, by default `dev` with the password `dev-password`, or the values set in [Change the Local Admin User][].
1. Open `http://localhost:5173/api-gateway-client` and register the workspace client with the {{% ctx %}} API Gateway as follows:
    | Name                              | Description                                                                                                                                                                                                                                                                                                                                                |
    |-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | `API Gateway basic auth username` | The {{% ctx %}} API Gateway Basic Auth user, i.e. the value used for `ServiceFabricApiGatewayBasicAuthUsername` when installing {{% ctx %}} Gateway. See the {{% ctx %}} Gateway installation script configuration for a [single server without HA][Gateway Single Server] or [multiple servers with HA][Gateway Multiple Server] for the value specified. |
    | `API Gateway basic auth password` | The password for the user specified in `API Gateway basic auth username`, in plain text (not {{% ctx %}} Encrypted).                                                                                                                                                                                                                                       |
    | `Credential kind`                 | Select `Client secret`.                                                                                                                                                                                                                                                                                                                                    |
    | `Client secret`                   | Enter a secret of your choice, in plain text (not {{% ctx %}} Encrypted). {{% alert title="Note" %}}Store it securely: the same secret is needed to register the developer workspace again.{{% /alert %}}                                                                                                                                                  |
1. Click on the `Register API Gateway client` button, then click the `Go to home` button.
1. The {{% ctx %}} Portal home page should display.

{{% alert title="Note" %}}
`Client secret` is intended for development use only. For production environments, use a client certificate, as described in {{< ahref path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClient" title="Register the API Gateway client" >}}.
{{% /alert %}}

## Prepare the reference flows

The provided example applications, `Calculator` and `Onboard User`, call flows on the {{% ctx %}} API Gateway.

To be able to try them, two packages must be configured:

* `CalculatorPkg`
* `UserOnboardingPkg`

The flows are provided as Studio packages in the previously extracted `Cortex Innovation {{< version >}} - Portal Studio packages` folder.

### CalculatorPkg

1. [Import][Import individual flows] `CalculatorStudioPkg.studiopkg` into {{% ctx %}} Studio.
1. [Create][Create a package] a gateway package named `CalculatorPkg` that includes the `Calculator` flow, and [publish][Publish a package version] it.
1. [Configure user authorisation][Manage flow access] for the accounts that will run Calculator.

### UserOnboardingPkg

1. [Import][Import individual flows] `HumanInTheLoopStudioPkg.studiopkg` into {{% ctx %}} Studio first.
1. [Import][Import individual flows] `UserOnboardingStudioPkg.studiopkg` into {{% ctx %}} Studio.
1. [Create][Create a package] a gateway package named `UserOnboardingPkg` and [publish][Publish a package version] it.
1. [Configure user authorisation][Manage flow access] for the accounts that will run Onboard User.

## Open the reference applications

1. Sign in with a domain account, or the local admin user.
1. Confirm that the catalogue lists Calculator and Onboard User.
1. Open an application by selecting its name.

`Calculator` and `Onboard User` are examples. They can be removed later, but it is recommended to keep them in your local workspace as reference applications.

Creating, changing, and removing micro-applications is covered in [Develop micro-applications][].

[Change the Local Admin User]: {{< ref "#change-the-local-admin-user" >}}
[Configure the BFF host]: {{< ref "#configure-the-bff-host" >}}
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
[Try it out]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.TryItOut" >}}
