---
title: "Portal"
linkTitle: "Portal"
description: "Information about the requirements on the Web Application Server for installation of the {{% ctx %}} Portal."
weight: 10
---

# {{% param title %}}

The requirements for installing the {{% ctx %}} Portal on the Web Application Server (as described in [Architecture][]) are laid out in this guide. These must be considered before undertaking installation.

{{% alert title="Important" color="warning" %}}
The {{% ctx %}} Portal must be installed on the Web Application Server where {{% ctx %}} Gateway is installed. For any other installation scenario, please contact {{< ahref path="Cortex.ServicePortal.MainDoc" title="CORTEX Service Portal" >}}.
{{% /alert %}}

## Hardware Requirements

In addition to the requirements for the Web Application Server, see [single server without HA][] or [multiple servers with HA][], the following following need to be added to the Web Application Server hardware requirements:

| CPU&nbsp;Cores&nbsp;(>&nbsp;2GHz)          | RAM&nbsp;(GB)                              | Disk&nbsp;(GB)                             |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|
| +2&nbsp;*Recommended*<br>+1&nbsp;*Minimum* | +2&nbsp;*Recommended*<br>+1&nbsp;*Minimum* | +5&nbsp;*Recommended*<br>+1&nbsp;*Minimum* |

## Software Requirements

In addition to the requirements for installing the Web Application Server, see [single server without HA][Single server software] or [multiple servers with HA][Multiple server software], the following is also required:

| Server Role            | .Net                                            |
|------------------------|-------------------------------------------------|
| Web Application Server | [.NET 10 Hosting Bundle][NET 10 Hosting Bundle] |

## Domain Requirements

No additional domain requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server domain] or [multiple servers with HA][Multiple server domain].

## Active Directory Requirements

No additional Active Directory requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server Active Directory] or [multiple servers with HA][Multiple server Active Directory].

## DNS Requirements

No additional DNS requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server DNS] or [multiple servers with HA][Multiple server DNS].

## Licensing Requirements

No additional licensing requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server licensing] or [multiple servers with HA][Multiple server licensing].

## Web Browser Requirements

Portal supports the latest versions of the following browsers:

* Chrome
* Edge
* Firefox

## Filesystem Requirements

No additional filesystem requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server filesystem] or [multiple servers with HA][Multiple server filesystem].

## Service Requirements

No additional service requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server service] or [multiple servers with HA][Multiple server service].

## Security Requirements

### Installation User

A domain user which is a member of the Local Administrators group on the Web Application Server must be available to run the installation scripts.

### IIS Application Pool User

For Portal, a domain user must be available to run the IIS Application Pool. This user must be given `Log on as a service` and `Log on as a batch job` permissions otherwise the Application Pool will not be able to run.

It is possible to use the same domain user as {{% ctx %}} Gateway, however this user must be known prior to installation.

### Antivirus Exclusions

No additional antivirus exclusions are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server antivirus] or [multiple servers with HA][Multiple server antivirus].

### Port Requirements

No additional port requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server ports] or [multiple servers with HA][Multiple server ports].

### Certificate Requirements

No additional certificate requirements are needed beyond those required for the Web Application Server. See the Web Application Server certificate requirements for a [single server without HA][Single server certificates] or [multiple servers with HA][Multiple server certificates].

### TLS Requirements

No additional TLS requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server TLS] or [multiple servers with HA][Multiple server TLS].

### Encryption Requirements

No additional encryption requirements are needed beyond those required for the Web Application Server. See the Web Application Server requirements for a [single server without HA][Single server encryption] or [multiple servers with HA][Multiple server encryption].

## Next Steps?

1. [Developer Workstation][]

[Architecture]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.Architecture" >}}
[Developer Workstation]: {{< url path="Cortex.GettingStarted.OnPremise.AddPortalToInnovation.DeveloperWorkstationRequirements" >}}
[NET 10 Hosting Bundle]: {{< url path="MSDotNet.DotNet10.HostingBundle" >}}
[Multiple server Active Directory]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.ActiveDirectoryRequirements" >}}
[Multiple server antivirus]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.AntivirusExclusionsNew" >}}
[Multiple server certificates]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.WebApplicationServerCertificateRequirements" >}}
[Multiple server DNS]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.DnsRequirements" >}}
[Multiple server domain]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.DomainRequirements" >}}
[Multiple server encryption]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.EncryptionRequirementsNew2" >}}
[Multiple server filesystem]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.FilesystemRequirements" >}}
[Multiple server licensing]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.LicensingRequirementsNew" >}}
[Multiple server ports]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.PortRequirements" >}}
[Multiple server service]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.ServiceRequirements" >}}
[Multiple server software]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.SoftwareRequirements" >}}
[Multiple server TLS]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.TlsRequirements" >}}
[Multiple servers with HA]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.MultipleServerWithHA.HardwareRequirements" >}}
[Single server Active Directory]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.ActiveDirectoryRequirements" >}}
[Single server antivirus]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.AntivirusExclusionsNew" >}}
[Single server certificates]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.WebApplicationServerCertificateRequirements" >}}
[Single server DNS]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.DnsRequirements" >}}
[Single server domain]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.DomainRequirements" >}}
[Single server encryption]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.EncryptionRequirementsNew2" >}}
[Single server filesystem]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.FilesystemRequirements" >}}
[Single server licensing]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.LicensingRequirementsNew" >}}
[Single server ports]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.PortRequirements" >}}
[Single server service]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.ServiceRequirements" >}}
[Single server software]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.SoftwareRequirements" >}}
[Single server TLS]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.TlsRequirements" >}}
[Single server without HA]: {{< url path="Cortex.GettingStarted.OnPremise.InstallInnovationOnly.SingleServerWithoutHA.HardwareRequirements" >}}
