Please ensure that [Try it out][] has been completed before taking these steps.

The {{% ctx %}} Portal cannot list micro-applications or invoke flows until its client is registered with the {{% ctx %}} API Gateway. Until registration is complete, a signed-in user is sent to `Portal Setup - API Gateway client`.

{{% alert title="Note" %}}
Only a user with the `Platform.Admin` role can complete the page, such as the local admin user configured by the `LocalAdminUsername` parameter in {{< ahref path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.ConfigurePortalInstallationScript" title="Configure CORTEX Portal Installation Script" >}}.
{{% /alert %}}

## About the API Gateway Client

Registering the API Gateway client gives the {{% ctx %}} Portal its own identity on the {{% ctx %}} API Gateway. The client credential, either a client secret or a client certificate, is what the {{% ctx %}} Portal uses to prove that identity when it calls the {{% ctx %}} API Gateway on its own behalf, for example when the local admin user starts a flow.

The client credential is stored {{% ctx %}} Encrypted on the Web Application Server, by default in `C:\ProgramData\Cortex\Portal\protected-storage`. The API Gateway Basic Auth username and password are only used to register the client and are not stored.

## Register {{% ctx %}} Portal

1. In a browser, open the {{% ctx %}} Portal, for example `https://localhost/portal`. If `ApplicationName` is not `portal`, use the name configured in [Configure {{% ctx %}} Portal Installation Script][].
1. Sign in with the local admin user, using the `LocalAdminUsername` and the password set during installation.
1. The portal opens the `Portal Setup - API Gateway client` page.
1. On that page, register the portal's client with the {{% ctx %}} API Gateway as follows:
    | Name                              | Description                                                                                                                                                                                                                                                                                                                                                                                                           |
    |-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | `API Gateway basic auth username` | The {{% ctx %}} API Gateway Basic Auth user, i.e. the value used for `ServiceFabricApiGatewayBasicAuthUsername` when installing {{% ctx %}} Gateway. See the {{% ctx %}} Gateway installation script configuration for a [single server without HA][Gateway Single Server] or [multiple servers with HA][Gateway Multiple Server] for the value specified.                                                            |
    | `API Gateway basic auth password` | The password for the user specified in `API Gateway basic auth username`, in plain text (not {{% ctx %}} Encrypted).                                                                                                                                                                                                                                                                                                  |
    | `Credential kind`                 | The type of credential the {{% ctx %}} Portal uses to authenticate as the API Gateway client. <br /><br />Select  one of the following options: <br /> - `Client Secret`: A password that the application uses to authenticate itself. Easy to set up. <br /> - `Client Certificate`: A digital certificate used to authenticate the application with stronger security. Recommended for production environments. |
    | `Client secret`                   | If `Credential kind` is `Client secret`, enter a secret of your choice, in plain text (not {{% ctx %}} Encrypted). {{% alert title="Note" %}}Store it securely: the same secret is needed to register a developer workspace, or to register the {{% ctx %}} Portal again.{{% /alert %}}                                                                                                                               |
    | `Client certificate (PEM)`        | If `Credential kind` is `Client certificate`, configure this value with the client certificate.                                                                                                                                                                                                                                                                                                                       |
    | `Private key (PEM)`               | If `Credential kind` is `Client certificate`, configure this value with the private key.                                                                                                                                                                                                                                                                                                                              |
1. Click on the `Register API Gateway client` button, then click the `Go to home` button.
1. The {{% ctx %}} Portal home page should display.

[Configure {{% ctx %}} Portal Installation Script]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.ConfigurePortalInstallationScript" >}}
[Gateway Multiple Server]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.ConfigureCortexGatewayInstallationScriptNew2" >}}
[Gateway Single Server]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.ConfigureCortexGatewayInstallationScriptNew" >}}
[Try it out]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.TryItOut" >}}
