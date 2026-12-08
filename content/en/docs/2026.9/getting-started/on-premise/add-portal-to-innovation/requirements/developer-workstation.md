---
title: "Developer Workstation"
linkTitle: "Developer Workstation"
description: "Information about the requirements on a developer workstation for {{% ctx %}} Portal micro-application development."
weight: 20
---

# {{% param title %}}

Micro-applications are developed on a separate workstation, not on the Web Application Server. These requirements apply to every workstation used to develop micro-applications.

{{% alert title="Note" %}}These requirements do not apply to the Web Application Server.{{% /alert %}}

## Hardware Requirements

| Workstation&nbsp;role                                                                                  | CPU&nbsp;cores&nbsp;(>&nbsp;2GHz)         | RAM&nbsp;(GB)                                   | Disk&nbsp;(GB)                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------|-------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Portal&nbsp;SDK developer<br>*[Grok Build][] (nee Cursor) Agents + Debug {{% ctx %}} Portal + Browser* | 8+&nbsp;*Recommended*<br>4&nbsp;*Minimum* | 32+&nbsp;*Recommended*[^1]<br>16&nbsp;*Minimum* | 150+&nbsp;*Recommended*<br>100&nbsp;*Minimum*<br>30+&nbsp;free&nbsp;on&nbsp;installation&nbsp;drive |

[^1]: 32 GB is recommended if Grok Build Agents are run while debugging the {{% ctx %}} Portal at the same time.

## Software Requirements

| Workstation&nbsp;role                                                                                  | [Grok Build][]&nbsp;(nee&nbsp;Cursor)                                | Git     | Node.js                           | PNPM     |
|--------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|---------|-----------------------------------|----------|
| Portal&nbsp;SDK developer<br>*[Grok Build][] (nee Cursor) Agents + Debug {{% ctx %}} Portal + Browser* | A&nbsp;valid&nbsp;[Grok Build][]&nbsp;(nee&nbsp;Cursor)&nbsp;license | [Git][] | [Node.js 24][]&nbsp;or&nbsp;later | [PNPM][] |

{{% alert title="Note" %}}If {{< ahref path="NodeJs.v24" title="Node.js" >}} is installed with {{< ahref path="Nvm.Download" title="nvm" >}}, run `nvm use 24` in the workspace folder.{{% /alert %}}

## Network Requirements

The workstation must be able to reach the {{% ctx %}} API Gateway used by the installed {{% ctx %}} Portal.

## DNS Requirements

No additional DNS requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][] or [multiple servers with HA][].

## Web Browser Requirements

Portal supports the latest versions of the following browsers:

* Chrome
* Edge
* Firefox

## Security Requirements

### Installation User

A domain user which is able to install software on the Developer Workstation must be available to perform the set up.

### Antivirus Exclusions

It is advisable that the following antivirus exclusions are created on the workstation to reduce antivirus processing:

Process Exclusions:

* `eng\bff-host\Cortex.Portal.Bff.exe`, in the extracted `Cortex Innovation {{< version >}} - Portal SDK` folder

To limit the exclusion to the current version of the executable, use its SHA-256 hash, given by `bffExecutableSha256` in the `portal-release.json` file. 

{{% alert title="Note" %}}`portal-release.json` can be found at the root folder of the extracted SDK.{{% /alert %}}

### Port Requirements

The {{% ctx %}} Portal SDK requires the following ports to be available:

* `5001` for BFF
* `5173` for {{% ctx %}} Portal

## Next Steps?

1. [Pre-Installation][]

[Git]: {{< url path="Git.Install.Windows" >}}
[Multiple servers with HA]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.DnsRequirements" >}}
[Single server without HA]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.DnsRequirements" >}}
[Grok Build]: {{< url path="Grok.Pricing" >}}
[Node.js 24]: {{< url path="NodeJs.v24" >}}
[PNPM]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.InstallPnpmAndDependencies" >}}
[Pre-Installation]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PreInstallation" >}}
[Set up the developer workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.MainDoc" >}}
