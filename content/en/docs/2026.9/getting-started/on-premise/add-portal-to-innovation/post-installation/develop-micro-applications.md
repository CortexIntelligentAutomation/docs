---
title: "Develop Micro-applications"
linkTitle: "Develop Micro-applications"
description: "Information about creating and changing micro-applications in the {{% ctx %}} Portal SDK."
weight: 40
---

# {{% param title %}}

After the [developer workspace][Set up the developer workspace] is set up, create and change micro-applications in Cursor.

## Create a micro-application

{{< section "/portal/create-micro-application.md" >}}

## Change a micro-application

1. Use the agent that created the application, or create a new agent.
1. In the Agent chat, type `/cortex-portal-develop-app` and press `Enter`.

The skill guides you through the steps required to make changes to a micro-application.

When a browser is open in the [Grok Build][] (nee Cursor) sidebar, Design Mode can be used while making the change.

## Review the code

Review the generated code before committing it.

1. Use the agent that created the application, or create a new agent.
1. In the Agent chat, type `/cortex-portal-code-review` and press `Enter`.

## Remove a micro-application

{{% alert title="Important" color="warning" %}}
Removing an application that has not been committed to Git cannot be restored.
{{% /alert %}}

1. Use the agent that created the application, or create a new agent.
1. In the Agent chat, type `/cortex-portal-remove-app` and press `Enter`.

The skill deletes `apps/microApplications/<id>/` and the staged copy of that application after you confirm.

## Remarks

### Known Limitations

* The AI skills may change platform files outside `apps/microApplications/`. Please revert those files they may be lost on upgrade of {{% ctx %}} CORTEX Portal. `pnpm-lock.yaml` is the only other file the skills are expected to change. Report the prompt and the changed files to [{{% ctx %}} Service Portal][CORTEX Service Portal].

## Next Steps?

1. [Publish a micro-application][]

[Grok Build]: {{< url path="Grok.Pricing" >}}
[CORTEX Service Portal]: {{< url path="Cortex.ServicePortal.MainDoc" >}}
[Publish a micro-application]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PublishMicroApplication" >}}
[Set up the developer workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.MainDoc" >}}
