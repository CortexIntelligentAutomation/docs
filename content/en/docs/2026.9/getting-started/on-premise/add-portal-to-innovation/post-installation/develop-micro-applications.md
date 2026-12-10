---
title: "Develop Micro-applications"
linkTitle: "Develop Micro-applications"
description: "Information about creating and changing micro-applications in the {{% ctx %}} Portal SDK."
weight: 40
---

# {{% param title %}}

A micro-application is a web application that users open from the apps catalogue in the {{% ctx %}} Portal.

Micro-applications are created and changed using skills used by an agent in [Grok Build][] (nee Cursor).  
  
The {{% ctx %}} Portal SDK includes skills that guide the agent: they ask the questions needed, write the code, check it, and publish it. There is no need to run commands in a terminal.

Please ensure that the [developer workspace][Set up the developer workspace] has been set up before taking these steps. To see the micro-application in the {{% ctx %}} Portal while working on it, [start the workspace][Start the workspace].

## Use a Skill

A skill is started by typing its name, beginning with `/`, in the Agent chat:

1. In [Grok Build][] (nee Cursor), open the previously set up workspace.
1. Create a new agent by clicking the `+` button.
1. In the Agent chat, type the name of the skill, for example `/cortex-portal-create-app`, and press `Enter`.
1. Answer each question that the agent asks:
    * For a `yes` or `no` question, type the answer and press `Enter`.
    * For a question that needs details, click the copy button on the block shown, paste it into the chat, fill it in, and press `Enter`.

The following skills are available:

| Skill                             | Use it to                                                             |
|-----------------------------------|-----------------------------------------------------------------------|
| `/cortex-portal-create-app`       | Create a new micro-application.                                       |
| `/cortex-portal-develop-app`      | Change an existing micro-application.                                 |
| `/cortex-portal-verify-app`       | Check a micro-application (lint, test and build), then publish it.    |
| `/cortex-portal-publish-app`      | Publish a micro-application to the apps catalogue.                    |
| `/cortex-portal-remove-app`       | Remove a micro-application.                                           |
| `/cortex-portal-code-review`      | Review the changes made before committing them.                       |
| `/cortex-portal-check-compliance` | Check that the changes keep to the {{% ctx %}} Portal platform rules. |
| `/cortex-portal-security-review`  | Review changes that affect sign-in, sessions or secrets.              |

The {{% ctx %}} Portal SDK also includes the following skills. They are mainly used by the agent itself and are not needed to follow the steps on this page:

| Skill                      | Use it to                                                                                                                                                                       |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `/cortex-portal-tdd-cycle` | Ask the agent to write the tests before the code. Optional: tests are always written, whichever order is used.                                                                  |
| `/cortex-portal-verify`    | Check the whole workspace (lint, test and build) and report the results, without publishing. To check and publish a micro-application, use `/cortex-portal-verify-app` instead. |

## Create a Micro-application

{{< section "/portal/create-micro-application.md" >}}

## Change a Micro-application

If the micro-application was created or changed in the current Agent chat, describe the change in the chat and press `Enter`. There is no need to type a skill name.

Otherwise:

1. Create a new agent by clicking the `+` button.
1. In the Agent chat, type `/cortex-portal-develop-app` and press `Enter`.
1. When asked, enter the `App id` of the micro-application.
1. Describe the change in plain language and press `Enter`.

The agent changes only the files of that micro-application, then checks it. To see the change in the {{% ctx %}} Portal, answer `yes` when the agent asks `Add <id> to the local apps catalogue now?`. See [Publish a micro-application][].

{{% alert title="Note" %}}
When a browser is open in the {{< ahref path="Grok.Pricing" title="Grok Build" >}} (nee Cursor) sidebar, Design Mode can be used to point at the part of the page to change.
{{% /alert %}}

## Review the Code

Review the code before committing it to [Git][]:

1. Create a new agent by clicking the `+` button.
1. In the Agent chat, type `/cortex-portal-code-review` and press `Enter`.
1. When asked `Fetch origin/main from the remote before reviewing?`, answer `Yes` if the workspace is connected to a remote Git repository, otherwise `No`.

The agent lists any issues found. Ask the agent to fix them, or fix them using `/cortex-portal-develop-app`.

## Remove a Micro-application

{{% alert title="Important" color="warning" %}}
A micro-application that has not been committed to {{< ahref path="Git.Install.Windows" title="Git" >}} cannot be restored after it is removed.
{{% /alert %}}

1. Create a new agent by clicking the `+` button.
1. In the Agent chat, type `/cortex-portal-remove-app` and press `Enter`.
1. When asked, enter the `App id` of the micro-application.
1. Check the list of what will be deleted, then answer `yes` to confirm.

The micro-application is deleted, and removed from the apps catalogue.

## Remarks

### Known Limitations

* The skills may change platform files outside `apps/microApplications/`. Revert those changes, as they may be lost when the {{% ctx %}} Portal is upgraded. `pnpm-lock.yaml` is the only other file that the skills are expected to change. Report the prompt and the changed files to [{{% ctx %}} Service Portal][CORTEX Service Portal].

## Next Steps?

1. [Publish a micro-application][]

[CORTEX Service Portal]: {{< url path="Cortex.ServicePortal.MainDoc" >}}
[Git]: {{< url path="Git.Install.Windows" >}}
[Grok Build]: {{< url path="Grok.Pricing" >}}
[Publish a micro-application]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PublishMicroApplication" >}}
[Set up the developer workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.MainDoc" >}}
[Start the workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.StartWorkspace" >}}
