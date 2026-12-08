---
title: "Try it out"
linkTitle: "Try it out"
description: "Information about trying out the {{% ctx %}} Portal for the first time."
weight: 10
---

# {{% param title %}}

This guide describes how to try out a new {{% ctx %}} Portal installation to make sure it is working. Please ensure that [Install Portal][] has been completed before taking these steps.

In the URLs below, if `ApplicationName` is not `portal`, use the name configured in [Configure {{% ctx %}} Portal Installation Script][].

## Check the {{% ctx %}} Portal is running

1. In a browser, open `https://localhost/portal/api/v1/health`. No sign-in is needed.
1. Confirm that a response similar to the following is displayed, with `status` set to `ok`:

    ```json
    {
      "status": "ok",
      "components": {
        "bff": "<version>",
        ...
      },
      "releaseVersion": "<version>",
      ...
    }
    ```

    This confirms that the {{% ctx %}} Portal is running in IIS, and shows the versions of its components. It does not check the connection to the {{% ctx %}} API Gateway.

1. In a browser, open `https://localhost/portal/api/v1/host-config`. No sign-in is needed.
1. Confirm that `apiGatewayClientSetupRequired` is `true`. This is expected until the API Gateway client has been registered.

## Test sign-in to the {{% ctx %}} Portal

1. In a browser, open the {{% ctx %}} Portal website, for example `https://localhost/portal`, and wait for the sign-in page to load.
1. Sign in with the local admin user, using the `LocalAdminUsername` and the password set during installation.
1. Confirm that the `Portal Setup - API Gateway client` page is displayed. This page is completed in [Register the API Gateway client][].

{{% alert title="Note" %}}
Users can sign in to the {{% ctx %}} Portal in two ways:

* `LocalAdminUsername` user, created during installation, is checked by the {{% ctx %}} Portal. It is currently the only user given the `Platform.Admin` role, which is needed to register the API Gateway client.
* `Domain` users are checked by the {{% ctx %}} API Gateway against the LDAP server configured when the Application Server was installed (see {{< ahref path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.ConfigureInstallationScriptNew" title="single server without HA" >}} or {{< ahref path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.ConfigureInstallationScriptNew" title="multiple servers with HA" >}}). Currently, any domain user that the {{% ctx %}} API Gateway accepts can sign in; there is no separate list of allowed users in the {{% ctx %}} Portal.

Until the API Gateway client has been registered, every user who signs in is sent to the `Portal Setup - API Gateway client` page. Users without the `Platform.Admin` role see a message that an administrator must finish the setup.
{{% /alert %}}

## Next Steps?

1. [Register the API Gateway client][]

[Configure {{% ctx %}} Portal Installation Script]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.ConfigurePortalInstallationScript" >}}
[Install Portal]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.InstallPortal" >}}
[Register the API Gateway client]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClient" >}}
