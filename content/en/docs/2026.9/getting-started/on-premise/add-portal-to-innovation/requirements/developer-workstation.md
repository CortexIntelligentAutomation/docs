---
title: "Developer Workstation"
linkTitle: "Developer Workstation"
description: "Information about the requirements on a developer workstation for {{% ctx %}} Portal micro-application development."
weight: 20
---

# {{% param title %}}

Developing micro-applications uses a separate workstation and will be required for all Developer Workstations.

{{% alert title="Note" %}}These requirements do not apply to the Web Application Server.{{% /alert %}}

## Hardware Requirements

| Workstation&nbsp;role | CPU&nbsp;cores&nbsp;(>&nbsp;2GHz) | RAM&nbsp;(GB) | Disk&nbsp;(GB) |
| ---------------- | ------------------- | -------- | ---- |
| Portal&nbsp;SDK developer<br>*[Grok Build][] (nee Cursor) Agents + Debug {{% ctx %}} Portal + Browser* | 8+&nbsp;*Recommended*<br>4&nbsp;*Minimum* | 32+&nbsp;*Recommended*[^1]<br>16&nbsp;*Minimum* | 150+&nbsp;*Recommended*<br>100&nbsp;*Minimum*<br>30+&nbsp;free&nbsp;on&nbsp;installation&nbsp;drive |

[^1]: 32 GB is recommended if you run Grok Build Agents, and debugging the CORTEX Portal at the same time.

## Software Requirements

| Workstation&nbsp;role | [Grok Build][]&nbsp;(nee&nbsp;Cursor) | Git | Node.js | PNPM |
| ---------------- | ---------------- | ---------------- | --- | ------- | ---- |
| Portal&nbsp;SDK developer<br>*[Grok Build][] (nee Cursor) Agents + Debug {{% ctx %}} Portal + Browser* | A&nbsp;valid&nbsp;[Grok Build][]&nbsp;(nee&nbsp;Cursor)&nbsp;license | [Git][] | [Node.js 24][]&nbsp;or&nbsp;later | [PNPM][] |

## Domain Requirements

The workstation must have access to the {{% ctx %}} API Gateway on the installation where the Portal is installed.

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

* eng\bff-host\Cortex.Portal.Bff.exe

In the `portal-release.json` file (at the root folder of the SDK when extracted), the executable SHA256 (see `bffEexecutableSha256`) is available to narrow down exclusion to the current version of the exe.

### Port Requirements

The {{% ctx %}} Portal SDK requires the following ports to be available:

* 5001 for BFF
* 5173 for {{% ctx %}} Portal

## Next Steps?

1. [Pre-Installation][]

[Git]: {{< url path="Git.Install.Windows" >}}
[Multiple servers with HA]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.DnsRequirements" >}}
[Single server without HA]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.DnsRequirements" >}}
[Grok Build]: {{< url path="Grok.Pricing" >}}
[Node.js 24]: {{< url path="NodeJs.v24" >}}
[nvm]: {{< url path="Nvm.Download" >}}
[PNPM]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.InstallPnpmAndDependencies" >}}
[Pre-Installation]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PreInstallation" >}}
[Set up the developer workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.MainDoc" >}}
