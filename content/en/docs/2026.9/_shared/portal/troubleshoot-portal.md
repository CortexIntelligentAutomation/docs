Use these checks when the {{% ctx %}} Portal does not work as expected. The checks are grouped by where the problem occurs:

* [Installed {{% ctx %}} Portal][Installed Portal] – the {{% ctx %}} Portal installed in IIS on the Web Application Server.
* [Installed {{% ctx %}} Portal and Developer Workspace][Both] – problems that can occur in either.
* [Developer Workspace][Developer Workspace] – the local {{% ctx %}} Portal started from the Portal SDK on a developer workstation.

## Installed {{% ctx %}} Portal

### The {{% ctx %}} Portal returns an HTTP 500 or 503 error

The {{% ctx %}} Portal is not running in IIS. Check that:

* The .NET 10 Hosting Bundle is installed on the Web Application Server. See [Pre-Installation][].
* The {{% ctx %}} Portal application pool is started, and its user has the `Log on as a service` and `Log on as a batch job` permissions. See [Portal Requirements][].

Then check that `https://localhost/portal/api/v1/health` returns `"status": "ok"`. See [Try it out][].

### "An administrator must finish API Gateway client setup."

The API Gateway client has not been registered yet, and the signed-in user does not have the `Platform.Admin` role. Sign out, sign in with the local admin user, and [register the API Gateway client][Register the API Gateway client].

### "API Gateway client setup must complete before using the portal."

API calls return 403 until the API Gateway client has been registered. [Register the API Gateway client][Register the API Gateway client].

### "The API Gateway rejected the registration basic-auth credentials."

The `API Gateway basic auth username` or `API Gateway basic auth password` entered on the `Portal Setup - API Gateway client` page is wrong. Use the {{% ctx %}} API Gateway Basic Auth user and password specified when {{% ctx %}} Gateway was installed. See [Register the API Gateway client][].

### "The client secret does not match the existing API Gateway client."

The API Gateway client has already been registered with a different client secret, for example by an earlier installation. Enter the client secret used for that registration. If it is no longer known, delete the client on the {{% ctx %}} API Gateway and register again.

The same applies to "The client certificate does not match the existing API Gateway client." when `Credential kind` is `Client certificate`.

## Installed {{% ctx %}} Portal and Developer Workspace

### API calls return 401

The session has expired. Sign in again.

### The micro-application fails to load

The catalogue address for the application must be `/apps/<id>/remoteEntry.js`. The portal may append a `?v=` query string. In the browser network tab, confirm that `remoteEntry.js` is requested from that path and that the response is successful.

### `invokeFlow` returns Problem Details

Either the API Gateway client setup is incomplete, or the Studio package is not configured properly on the {{% ctx %}} API Gateway.

* Check the API Gateway client setup of the [installed {{% ctx %}} Portal][Register the API Gateway client] or of the [developer workspace][Register the API Gateway client in the workspace].
* When the failure is from Calculator or Onboard User, check [Prepare the reference flows][].
* For an application you have added, confirm that its package is published and that the signed-in user is allowed to invoke the flow.

## Developer Workspace

### "The client secret does not match the existing API Gateway client."

The developer workspace uses the same API Gateway client as the installed {{% ctx %}} Portal. Enter the same client secret, or client certificate, that was used to [register the installed {{% ctx %}} Portal][Register the API Gateway client].

### ESLint reports `no-direct-http` or `no-direct-primereact`

Micro-applications must call the portal through `@platform/sdk`, and build the UI with `@platform/ui-kit`.

To resolve the issue, run the `/cortex-portal-develop-app` skill and paste the error into the Agent chat.

### ESLint reports `no-native-form-controls`

Replace the HTML control with a ui-kit control. When the ui-kit has no control for that case, contact [{{% ctx %}} Service Portal][CORTEX Service Portal] and ask for a ui-kit extension. Keep the micro-application on `@platform/ui-kit`.

### The micro-application area is blank and shows a compatibility message

The application manifest does not match the portal that is running. This is expected after a portal upgrade until the application is built and published again. See [After a portal upgrade][].

### The application is missing from the catalogue

The application has not been staged, it is not approved, or the browser has not been refreshed since it was published. See [Publish a micro-application][]. `pnpm build` keeps existing approval flags.

### Git rejects `Cortex.Portal.Bff.exe` on push

The prebuilt host executable is about 107 MB. Hosts such as GitHub reject files over 100 MB unless they are tracked with Git LFS.

### An agent changed files outside the micro-application

Revert the platform files. The skills are expected to change `apps/microApplications/` and, in some cases, `pnpm-lock.yaml`. Contact [{{% ctx %}} Service Portal][CORTEX Service Portal] and include the prompt and the list of files the agent changed. See [Develop micro-applications][].

[After a portal upgrade]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PublishMicroApplicationUpgrade" >}}
[Both]: {{< ref "#installed-cortex-portal-and-developer-workspace" >}}
[CORTEX Service Portal]: {{< url path="Cortex.ServicePortal.MainDoc" >}}
[Develop micro-applications]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.DevelopMicroApplications" >}}
[Developer Workspace]: {{< ref "#developer-workspace" >}}
[Installed Portal]: {{< ref "#installed-cortex-portal" >}}
[Portal Requirements]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PortalRequirements" >}}
[Pre-Installation]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PreInstallation" >}}
[Prepare the reference flows]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PrepareReferenceFlows" >}}
[Publish a micro-application]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PublishMicroApplication" >}}
[Register the API Gateway client]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.RegisterApiGatewayClient" >}}
[Register the API Gateway client in the workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.RegisterApiGatewayClient" >}}
[Try it out]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.TryItOut" >}}
