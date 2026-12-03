---
title: "Architecture"
linkTitle: "Architecture"
description: "Information about the {{% ctx %}} Portal architecture when it is added to an existing Web Application Server."
weight: 10
---

# {{% param title %}}

{{% alert title="Note" %}}
{{% ctx %}} Portal replaces the {{% ctx %}} Interaction Portal.
{{% /alert %}}

## Components

| Component                                      | Purpose                                                                                                                                                  | Server&nbsp;Role                  |
|------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| {{% ctx %}} Portal                             | Web portal for hosting micro applications developed using the [Portal SDK][Set up the developer workspace].                                              | Web Application Server  |
| [{{% ctx %}} Gateway][Gateway Guide]           | Web portal for creating automation solutions and managing their full life-cycle, including design, development, testing, deployment, monitoring, maintenance and ultimately end-of-life.<br><br>The portal is added to this site. When `ImportCertificate` is `$false`, the portal uses the certificate already assigned to the site. | Web Application Server <br><br>Existing CORTEX installation |
| [{{% ctx %}} API Gateway][API Gateway Service] | {{< section "/architecture/components/purpose/api-gateway-service.md" >}}                                                                                | Application Server <br><br>Existing {{% ctx %}} installation |

## Recommended Architecture

{{% ctx %}} Portal is installed on the Web Application Server where [{{% ctx %}} Gateway][Gateway Guide] is already installed.  

{{% alert title="Important" color="warning" %}}
This guide currently only describes how to add the {{% ctx %}} Portal to an existing Web Application Server with {{% ctx %}} Gateway installed. For any other installation scenario, please contact {{< ahref path="Cortex.ServicePortal.MainDoc" title="CORTEX Service Portal" >}}.
{{% /alert %}}

{{< figure src="/images/editable/Cortex Portal Architecture - Web Application Server.png" class="centre" title="CORTEX Portal on the Web Application Server" >}}

### Sign-in and flows

The portal uses the {{% ctx %}} API Gateway for sign-in and for invoking flows:

* Sign-in. The {{% ctx %}} API Gateway checks the user's domain credentials, and the browser receives an encrypted session cookie.
* Flows. The portal invokes flows on target packages. {{% ctx %}} API Gateway credentials stay on the portal server.

The [API Gateway client setup][Register the API Gateway client] must be completed before being able to use the CORTEX Portal and will be completed as part of the Post-Installation steps.

## Next Steps?

1. [Requirements][]

[API Gateway Service]: {{< url path="Cortex.Guides.CortexInnovation.CoreApplication.Services.ApiGatewayService.MainDoc" >}}
[Gateway Guide]: {{< url path="Cortex.Guides.Gateway.MainDoc" >}}
[Register the API Gateway client]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClient" >}}
[Requirements]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.Requirements" >}}
[Set up the developer workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.MainDoc" >}}
