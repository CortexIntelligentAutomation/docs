---
title: "Architecture"
linkTitle: "Architecture"
description: "Information about the {{% ctx %}} Portal architecture when it is added to an existing Web Application Server."
weight: 10
---

# {{% param title %}}

{{% ctx %}} Portal replaces the {{% ctx %}} Interaction Portal. A signed-in user browses approved micro-applications and runs {{% ctx %}} flows. Micro-applications are built in the Portal SDK workspace, then published to the portal. See [Set up the developer workspace][].

## Components

| Component                                      | Purpose                                                                                                                                                  | Server&nbsp;Role                  |
|------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| {{% ctx %}} Portal                             | Web portal for hosting micro applications developed using the [Portal SDK][Set up the developer workspace].                                              | Web&nbsp;Application&nbsp;Server  |
| [{{% ctx %}} Gateway][Gateway Guide]           | Already installed. The portal is added to this site. When `ImportCertificate` is `$false`, the portal uses the certificate already assigned to the site. | Web&nbsp;Application&nbsp;Server  |
| [{{% ctx %}} API Gateway][API Gateway Service] | {{< section "/architecture/components/purpose/api-gateway-service.md" >}}                                                                                | Existing {{% ctx %}} installation |

## Sign-in and flows

The portal uses the {{% ctx %}} API Gateway for sign-in and for invoking flows:

* Sign-in. The {{% ctx %}} API Gateway checks the user's domain credentials, and the browser receives an encrypted session cookie.
* Flows. The portal invokes flows on target packages. {{% ctx %}} API Gateway credentials stay on the portal server.

The [API Gateway client setup][Register the API Gateway client] must be completed before being able to use the CORTEX Portal.

## Web Application Server

{{% ctx %}} Portal is installed on the Web Application Server where [{{% ctx %}} Gateway][Gateway Guide] is already installed.  

{{% alert title="Important" color="warning" %}}
This guide currently only describes how to add the {{% ctx %}} Portal to an existing Web Application Server with {{% ctx %}} Gateway installed. For any other installation scenario, please contact {{< ahref path="Cortex.ServicePortal.MainDoc" title="CORTEX Service Portal" >}}.
{{% /alert %}}

{{< figure src="/images/editable/Cortex Portal Architecture - Web Application Server.png" class="centre" title="CORTEX Portal on the Web Application Server" >}}

## Next Steps?

1. [Requirements][]

[API Gateway Service]: {{< url path="Cortex.Guides.CortexInnovation.CoreApplication.Services.ApiGatewayService.MainDoc" >}}
[Gateway Guide]: {{< url path="Cortex.Guides.Gateway.MainDoc" >}}

[Configure CORTEX Gateway Installation Script]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.ConfigureCortexGatewayInstallationScriptNew2" >}}
[Register the API Gateway client]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClient" >}}
[Requirements]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.Requirements" >}}
[Set up the developer workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.MainDoc" >}}
