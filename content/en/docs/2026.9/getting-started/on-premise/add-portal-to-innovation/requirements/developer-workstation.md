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
| Portal&nbsp;SDK developer<br>*Grok Build (nee Cursor) Agents + Debug {{% ctx %}} Portal + Browser* | 8+&nbsp;*Recommended*<br>4&nbsp;*Minimum* | 32+&nbsp;*Recommended*[^1]<br>16&nbsp;*Minimum* | 150+&nbsp;*Recommended*<br>100&nbsp;*Minimum*<br>30+&nbsp;free&nbsp;on&nbsp;installation&nbsp;drive |

[^1]: 32 GB is recommended if you run Grok Build Agents, and debugging the CORTEX Portal at the same time.

## Software Requirements

{{< section "/portal/developer-workstation-requirements.md" >}}

## Domain Requirements

## Active Directory Requirements

## DNS Requirements

## Licensing Requirements

## Web Browser Requirements

## Filesystem Requirements

## Service Requirements

## Security Requirements

### Installation User

### IIS Application Pool User

### Antivirus Exclusions

### Port Requirements

### Certificate Requirements

### TLS Requirements

### Encryption Requirements

Follow [Set up the developer workspace][] after the installation has been tested and the installed portal's API Gateway client has been registered.

## Next Steps?

1. [Pre-Installation][]

[Pre-Installation]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PreInstallation" >}}
[Set up the developer workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.MainDoc" >}}
