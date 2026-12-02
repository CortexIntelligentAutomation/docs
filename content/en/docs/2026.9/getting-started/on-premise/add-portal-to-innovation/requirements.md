---
title: "Requirements"
linkTitle: "Requirements"
description: "Information about the requirements required on the Web Application Server for installation of the {{% ctx %}} Portal."
weight: 20
---

# {{% param title %}}

The requirements for an installation of the {{% ctx %}} Portal (as described in [Architecture][]) are laid out in this guide. These must be considered before undertaking installation.

{{% alert title="Important" color="warning" %}}
The {{% ctx %}} Portal must be installed on the Web Application Server where {{% ctx %}} Gateway is installed. For any other installation scenario, please contact {{< ahref path="Cortex.ServicePortal.MainDoc" title="CORTEX Service Portal" >}}.
{{% /alert %}}

## Hardware Requirements

## Software Requirements

## Domain Requirements

## Active Directory Requirements

## DNS Requirements

## Licensing Requirements

## Web Browser Requirements

Portal supports the latest versions of the following browsers:

* Chrome
* Edge
* Firefox

## Filesystem Requirements

## Service Requirements

## Security Requirements

### Installation User

A domain user which is a member of the Local Administrators group on the server must be available to run the installation scripts.

### IIS Application Pool User

### Antivirus Exclusions

### Port Requirements

### Certificate Requirements

### TLS Requirements

### Encryption Requirements

## Micro-application development

The server requirements above apply to the Web Application Server. Developing micro-applications uses a separate workstation.

Follow [Set up the developer workspace][] after the installation has been tested and the installed portal's API Gateway client has been registered.

## Next Steps?

1. [Pre-Installation][]

[Architecture]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.Architecture" >}}
[Pre-Installation]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.PreInstallation" >}}
[Set up the developer workspace]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.SetUpDeveloperWorkspace.MainDoc" >}}
