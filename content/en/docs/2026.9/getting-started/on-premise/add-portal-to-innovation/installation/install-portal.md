---
title: "Install Portal"
linkTitle: "Install Portal"
description: "Information about installing the {{% ctx %}} Portal."
weight: 10
---

# {{% param title %}}

This guide describes how to install the {{% ctx %}} Portal on the Web Application Server. Please ensure that the [Pre-Installation][] steps have been completed before starting this installation.

## Perform {{% ctx %}} Portal Installation

### Configure {{% ctx %}} Portal Installation Script

1. In the `Cortex Innovation {{< version >}} - Portal Application Server Scripts` folder, locate the `Cortex.Innovation.Install.Portal.ps1` script and open it with a text editor.
1. Configure the script parameters according to the details given below:

    ```powershell
    $invokePortalParameters = @{
        PackagePath                         = "C:\Install\Cortex Innovation {{< version >}} - Portal package"
        ServiceFabricApiGatewayEndpoint     = "https://server.domain.com:8722/"
        PortalApplicationPoolUsername       = "Domain\Username"
        WebRootFolder                       = "C:\inetpub\wwwroot"
        SiteName                            = "Cortex"
        ApplicationName                     = "portal"
        CertificateFriendlyName             = "CortexServerCertificate"
        UsingWindowsDefender                = $false
        GatewayApplicationName              = "gateway"
        PortalEnvironment                   = "CP"
        AcceptEULA                          = $AcceptEULA
        ConfigureLocalAdmin                 = $true
        LocalAdminUsername                  = "portaladmin"
        LocalAdminDisplayName               = "Local Portal Admin"
    }
    ```

    | Name                              | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
    |-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | `PackagePath`                     | Configure this value with the location of the extracted `Cortex Innovation {{< version >}} - Portal package` folder on the installation server. That folder must directly contain `Cortex.Portal.Bff.dll`, `web.config`, and `wwwroot`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
    | `ServiceFabricApiGatewayEndpoint` | Replace `server.domain.com` with the fully qualified domain name of the Load Balancer Server (Multi Server Installation) or the Application Server (Single Server Installation). The port should be specified if it is not the default HTTPS port (`443`), or if it is a Single Server installation it must be specified as `8722`, and there must be a trailing slash, e.g. https://server.domain.com/ or https://server.domain.com:8722/<br /><br />This will set the `Cortex:ApiGateway:BaseUrl` value in the portal `appsettings.json`.                                                                                                                                                                 |
    | `PortalApplicationPoolUsername`   | Replace `Domain\Username` with the user that should be used to run the {{% ctx %}} Portal application pool. It is possible to use the same domain user as the {{% ctx %}} Gateway Application Pool.<br><br>{{% alert title="Note" %}}The password for this user is requested during installation.{{% /alert %}}                                                                                                                                                                                                                                                                                                                                                                                             |
    | `WebRootFolder`                   | Replace this with the correct path for the Web Root Folder on the server. Typically this will be `C:\inetpub\wwwroot`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
    | `SiteName`                        | The IIS site name. The default is `Cortex`, however, it should be set to the same site name as {{% ctx %}} Gateway if this is different.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
    | `ApplicationName`                 | The IIS application name. The default is `portal`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | `CertificateFriendlyName`         | Replace this with the friendly name of the certificate used for {{% ctx %}} Gateway, e.g. `CortexServerCertificate`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
    | `UsingWindowsDefender`            | Change this from `$false` to `$true` if you are using the Windows Defender firewall.<br /><br />If Windows Defender is not being used but an alternative firewall is, it must be configured to allow communication inbound via TCP on the port configured for HTTPS (usually 443).                                                                                                                                                                                                                                                                                                                                                                                                                          |
    | `GatewayApplicationName`          | The name of the application under the specified `SiteName` in IIS where {{% ctx %}} Gateway is installed. The default is `gateway`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
    | `PortalEnvironment`               | A short name that identifies this {{% ctx %}} Portal installation and keeps its data separate, so that multiple {{% ctx %}} Portal installations can use the same {{% ctx %}} API Gateway. Each installation using the same {{% ctx %}} API Gateway must have a different value. The default is `CP`, and it must not be blank.<br /><br />This will set the `Cortex:Environment` value in the {{% ctx %}} Portal `appsettings.json`.                                                                                                                                                                                                                                                                       |
    | `AcceptEULA`                      | This does not need to be changed, the EULA will be accepted at a later stage.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
    | `ConfigureLocalAdmin`             | Leave this as `$true` to create the local admin user. The local admin user is the only user given the `Platform.Admin` role, which is required to [register the API Gateway client][Register the API Gateway client].<br /><br />If this is set to `$false`, `LocalAdminUsername` and `LocalAdminDisplayName` are ignored, and no password is requested. However, if the {{% ctx %}} Portal is already installed and has no local admin user, a local admin user is always created, even if this is set to `$false`.<br /><br />If local admin users already exist from a previous installation, they are kept, `LocalAdminUsername` and `LocalAdminDisplayName` are ignored, and no password is requested. |
    | `LocalAdminUsername`              | The username of the local admin user. The default is `portaladmin`. {{% alert title="Note" %}}The password will be requested during the installation, and stored {{% ctx %}} Encrypted in the {{% ctx %}} Portal `appsettings.json`.{{% /alert %}}Ignored if `ConfigureLocalAdmin` is `$false`.                                                                                                                                                                                                                                                                                                                                                                                                                                         |
    | `LocalAdminDisplayName`           | The display name of the local admin user.<br /><br />Ignored if `ConfigureLocalAdmin` is `$false`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

1. Save and close `Cortex.Innovation.Install.Portal.ps1`.

### Install {{% ctx %}} Portal

1. Open a Windows PowerShell (x64) window as administrator.
1. Navigate PowerShell to inside the `Cortex Innovation {{< version >}} - Portal Application Server Scripts` folder using the following command, modifying the path as necessary:

    ```powershell
    cd "C:\Install\Cortex Innovation {{< version >}} - Portal Application Server Scripts"
    ```

1. Type the following command into PowerShell:

    ```powershell
    .\Cortex.Innovation.Install.Portal.ps1
    ```

1. Please read the End User Licence Agreement which can be found [here][Eula]. Once you agree to the terms, add the flag `-AcceptEULA` to the command entered above, e.g:

    ```powershell
    .\<CortexInstallScriptName>.ps1 -AcceptEULA
    ```

1. Run the PowerShell command to install the {{% ctx %}} Portal.
1. A prompt will appear to set a password for the `LocalAdminUsername` if `ConfigureLocalAdmin` is set to `$true`. Enter the password, and then press `Enter`.
1. A prompt will appear to enter the password for the user specified to run the {{% ctx %}} Portal application pool. This should be entered in plain text, and then press `Enter`.
1. Check that there have been no errors in the script; these would appear in red in the console.

    If there are any errors, then please follow any instructions given within them to rectify the situation, and retry the installation.

    If the errors do not give any instructions on how to rectify, please contact [{{% ctx %}} Service Portal][CORTEX Service Portal] for further assistance.

## Preserve installation files

{{< section "/preserve-installation-files.md" >}}

## Next Steps?

1. [Post-Installation][]

[CORTEX Service Portal]: {{< url path="Cortex.ServicePortal.MainDoc" >}}
[Eula]: {{< url path="Cortex.Website.Eula.MainDoc" >}}
[Post-Installation]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PostInstallation" >}}
[Pre-Installation]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PreInstallation" >}}
[Register the API Gateway client]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClient" >}}
