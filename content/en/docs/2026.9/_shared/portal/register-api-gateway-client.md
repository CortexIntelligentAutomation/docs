The {{% ctx %}} Portal cannot list micro-applications or invoke flows until its client is registered with the {{% ctx %}} API Gateway. Until registration is complete, a signed-in user is sent to `Portal Setup - API Gateway client`. 


{{% alert title="Note" %}}
Only a user with the `Platform.Admin` role , such as the `LocalAdminUser` configured during installation, can complete the page.
{{% /alert %}}

Register the {{% ctx %}} Portal and each Portal SDK workspace separately.

Complete this after the portal website and its health endpoint have been checked. See [Try it out][].

## Register {{% ctx %}} Portal

1. In a browser, open the {{% ctx %}} Portal, for example `https://localhost/portal`.
1. Sign in with the `Local Portal Admin` account.
1. The portal opens `Portal Setup - API Gateway client`. The address is `/api-gateway-client` on the portal, for example `https://localhost/portal/api-gateway-client`. If `ApplicationName` is not `portal`, use the name configured in [Configure {{% ctx %}} Portal Installation Script][] in both addresses.
1. On that page, register the portal's client with the {{% ctx %}} API Gateway as follows:
    | Name                              | Description                                                                                                                                                                                                                             |
    |-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | `API Gateway basic auth username` | Configure this value with a username that can be used to make HTTPS requests to the API Gateway Service using Basic Authentication. This username will be used by {{% ctx %}} Portal for all HTTPS requests to the API Gateway Service. |
    | `API Gateway basic auth password` | Configure this value with the password for the username specified for `PI Gateway basic auth username`.                                                                                                                                 |
    | `Credential kind`                 | Select between `Client secret` and `Client certificate`.                                                                                                                                                                                |
    | `Client secret`                   | If `Credential Kind` is `Client secret`, configure this value with a secret. Store it for future use.                                                                                                                                   |
    | `Client certificate (PEM)`        | If `Credential Kind` is `Client certificate`, configure this value with the client certificate.                                                                                                                                         |
    | `Private key (PEM)`               | If `Credential Kind` is `Client certificate`, configure this value with the private key.                                                                                                                                                |
1. Click on the `Register API Gateway client button`, then click the `Go to home` button.
1. The {{% ctx %}} Portal home page should display.

[Configure {{% ctx %}} Portal Installation Script]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.ConfigurePortalInstallationScript" >}}
[Try it out]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.TryItOut" >}}
