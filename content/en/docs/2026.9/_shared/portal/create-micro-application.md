The `/cortex-portal-create-app` skill asks a few questions about the micro-application, then writes the code, checks it, and offers to add it to the apps catalogue.

Within [Grok Build][] (nee Cursor), on the previously set up workspace:

1. Create a new agent by clicking the `+` button.
1. In the Agent chat, type `/cortex-portal-create-app` and press `Enter`.
1. Answer the questions that the agent asks, one at a time:

    | Question                                                                   | What to answer                                                                                                                                                                                                                                                                                          |
    |----------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | `Will this UI need flows?`                                                 | `yes` if the micro-application starts {{% ctx %}} flows, for example to look up or save data. Otherwise `no`.                                                                                                                                                                                           |
    | `Will the application require Human In The Loop (HITL)?`                   | Only asked if the micro-application needs flows. `yes` if a flow pauses until a person completes a task from the process dashboard. Otherwise `no`.                                                                                                                                                     |
    | `Provide the micro-application details`                                    | The `App id`, which must be lower case words separated by hyphens, for example `expense-claim`, the `Catalogue title` shown to users, and the `Behaviour`, describing in plain language what users see and do. Screenshots, {{% ctx %}} flows (studio package) or other documents can also be attached. |
    | `This workspace is not a git repository`                                   | Only asked the first time. Answer `initialise` to keep track of changes with [Git][], which is recommended.                                                                                                                                                                                             |
    | `Provide the studio package, or, for each flow, provide the details below` | Only asked if the micro-application needs flows. Give the path to the Studio package that contains the flows, or the `Flow name`, `Package name`, `Input variables` and `Output variables` of each flow.                                                                                                |

    {{% alert title="Note" %}}
    The agent reads the full contents of any {{% ctx %}} Studio package, screenshot or document provided, and sends them to the AI model used by Grok Build (nee Cursor). Before providing a Studio package, check its flows for sensitive data, such as passwords, API keys, connection strings, server names or personal data, and remove it.
    {{% /alert %}}

    If an application with a similar id already exists, the agent asks whether to `edit` it or `create` a new one.

1. Wait while the agent writes the micro-application and checks it.
1. When the agent asks `Add <id> to the local apps catalogue now?`, answer `yes` to publish it. See [Publish a micro-application][].

{{% alert title="Note" %}}
Each question is shown with a block to copy. Click the copy button on the block, paste it into the chat, fill it in, and send it.
{{% /alert %}}

{{% alert title="Important" color="warning" %}}
The flows used by the micro-application must be published in a package on the {{% ctx %}} API Gateway, and the user signing in to the {{% ctx %}} Portal must be authorised to run them. See {{< ahref path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PrepareReferenceFlows" title="Prepare the reference flows" >}} for an example.
{{% /alert %}}

[Git]: {{< url path="Git.Install.Windows" >}}
[Grok Build]: {{< url path="Grok.Pricing" >}}
[Publish a micro-application]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PublishMicroApplication" >}}
