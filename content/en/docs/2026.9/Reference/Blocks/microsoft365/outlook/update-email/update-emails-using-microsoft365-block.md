---
title: "Update Emails Using Microsoft 365"
linkTitle: "Update Emails Using Microsoft 365"
description: "Updates the properties of the Outlook emails with the specified message ids."
---

{{< figure src="/blocks/Cortex_Blocks_Microsoft365_Outlook_UpdateEmail_UpdateEmailsUsingMicrosoft365Block.png" alt="Icon" class="block-icon" >}}

# {{% param title %}}

<p class="namespace">(Cortex.Blocks.Microsoft365.Outlook.UpdateEmail.UpdateEmailsUsingMicrosoft365Block)</p>

## Description

Updates the properties of the emails with the specified [Message Ids][MessageIds Property], authenticating with the provided [Credentials][Credentials Property].

The same values are applied to every email. Only the properties that are set are changed. The dates on a [flag][Flag Property] are checked once and the exact same value is used for every email.

One email failing does not stop the others. When any email fails, the block throws [OperationFailedException][] after it has attempted every id. To update one email, use [Update Email Using Microsoft 365][].

## Examples

### Update several properties on several emails

This example applies the same update to the three emails `AAMkAGEmail1`, `AAMkAGEmail2` and `AAMkAGEmail3` in the mailbox of the user in the credentials. It marks each email as read, sets it to high importance, flags it for follow-up, shows it in the Focused tab of the Focused Inbox, and adds the `Invoices` category to the categories it already has.

The OAuth mechanism in this example uses certificate credentials. Therefore, for this example to work correctly:

- [Credentials][Credentials Property] provided must be a [Microsoft365OAuthCertificateCredentials][]
- [Certificate Path][] must be a path pointing to a certificate accessible from the server executing the flow

For more information on:

- What each of the properties in the [Microsoft365OAuthCertificateCredentials][] needs to be, see [Microsoft365OAuthCertificateCredentials][]
- How to set up an [Outlook][] account so that this authentication mechanism can be used, see [Setting up an Outlook account for OAuth authentication using certificate credentials][]

#### Properties

| Property | Value | Notes |
|--------------------|---------------------------|------------------------------------------|
| [Message Ids][MessageIds Property] | `($)MessageIds`, with value `["AAMkAGEmail1", "AAMkAGEmail2", "AAMkAGEmail3"]` | `($)MessageIds` is a variable of type [IEnumerable][]&lt;[String][]&gt;<br><br>The [Ids][Id] of [OutlookEmail][] values returned by [Get Emails Using Microsoft 365][], such as the keys of its `($)Emails` output (i.e. `($)Emails.Keys`). |
| [Is Read][IsRead Property] | `($)IsRead`, with value `true` | `($)IsRead` is a variable of type [Nullable][]&lt;[Boolean][]&gt; |
| [Importance][Importance Property] | `($)Importance`, with value `EmailMessagePriority.Urgent` | `($)Importance` is a variable of type [Nullable][]&lt;[EmailMessagePriority][]&gt;<br><br>`Urgent` is set as high importance. |
| [Flag][Flag Property] | `($)Flag`, with value `{"StartDateTime": "2026-11-17T12:00:00+00:00", "DueDateTime": "2026-11-19T12:00:00+00:00"}`<br><br>In this example `($)Flag` has been set up using the following [Expression][]:<br><br>`new AddOrUpdateEmailFlag(startDateTime: new DateTimeOffset(2026, 11, 17, 12, 0, 0, TimeSpan.Zero), dueDateTime: new DateTimeOffset(2026, 11, 19, 12, 0, 0, TimeSpan.Zero))` | `($)Flag` is a variable of type [AddOrUpdateEmailFlag][]<br><br>Other flag types are available, such as one to complete or remove the flag. For all the flag types that can be used, see [Flag][Flag Property]. |
| [Focus][Focus Property] | `($)Focus`, with value `EmailFocus.Focused` | `($)Focus` is a variable of type [Nullable][]&lt;[EmailFocus][]&gt; |
| [Categories][Categories Property] | `($)Categories`, with value `["Invoices"]` | `($)Categories` is a variable of type [IEnumerable][]&lt;[String][]&gt; |
| [Append Categories][AppendCategories Property] | `($)AppendCategories`, with value `true` | `($)AppendCategories` is a variable of type [Boolean][]<br><br>As `($)AppendCategories` is `true`, `Invoices` is added to the categories each email already has. |
| [Mailbox][Mailbox Property] | `($)Mailbox`, with value `null` | `($)Mailbox` is a variable of type [String][]<br><br>As `($)Mailbox` is `null`, the mailbox of the user in [Object Id][ObjectId Certificate Credentials] on the credentials is used. A mailbox is also commonly given as the email address of a user or shared mailbox, such as `orders@contoso.com`. For all the ways a mailbox can be given, see [Mailbox][Mailbox Property]. For an example that accesses a different mailbox, see [Get emails from a shared mailbox][Shared Mailbox Example]. |
| [Credentials][Credentials Property] | `($)Credentials`, with value `{"CertificatePath": "C:\\certificate.pfx", "CertificatePassword": "encryptedPassword", "ClientId": "clientId", "TenantId": "tenantId", "ObjectId": "objectId"}`<br><br>In this example `($)Credentials` has been set up using the following [Expression][]:<br><br> `new Microsoft365OAuthCertificateCredentials(certificatePath: @"C:\certificate.pfx", certificatePassword: "encryptedPassword", clientId: "clientId", tenantId: "tenantId", objectId: "objectId")` | `($)Credentials` is a variable of type [Microsoft365OAuthCertificateCredentials][]<br><br>The [Certificate Password][] property in the [Microsoft365OAuthCertificateCredentials][] must be encrypted, for more information on how to encrypt the password, see [EncryptedText][]. |
| [Proxy][Proxy Property] | `($)Proxy`, with value `null` | `($)Proxy` is a variable of type [ProxySessionDetails][]<br><br>As `($)Proxy` is `null`, the requests are sent to Microsoft 365 directly. |

#### Result

Each email is marked read, set to high importance, flagged for follow-up starting on 17 November 2026 and due on 19 November 2026, and shown in the Focused tab of the Focused Inbox. `Invoices` is added to its categories, unless it already has that category. If any id fails, [OperationFailedException][] lists that failure in [Id Exceptions][] once every id has been attempted, and the emails that succeeded stay updated.

For an example that uses client credentials, see the [Update Email Using Microsoft 365 examples][Update Email Using Microsoft 365 Examples].

***

## Properties

### Message Ids

The list of immutable [Ids][Id] of emails to update, returned by [Get Emails Using Microsoft 365][]. See [Immutable identifier][]. A duplicate is only processed at its first occurrence, and any later occurrences are skipped. If the first occurrence fails, the block throws an [OperationFailedException][] once every id has been attempted. See [Exceptions][Exceptions Section]. A `null` or `""` entry is recorded as a failure and is not sent to Microsoft 365.

| | |
|----------|----------|
| Data Type | [IEnumerable][]&lt;[String][]&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Variable][] |
| Default Value | `($)MessageIds` with no value |

### Is Read

Whether each email is marked as read or unread. `null` leaves the read state unchanged.

| | |
|----------|----------|
| Data Type | [Nullable][]&lt;[Boolean][]&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Expression][] |
| Default Value | No value (defaults to `null`) |

### Importance

The importance to set on each email. `null` leaves it unchanged. See [EmailMessagePriority][].

| | |
|----------|----------|
| Data Type | [Nullable][]&lt;[EmailMessagePriority][]&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Expression][] |
| Default Value | No value (defaults to `null`) |

### Flag

The follow-up flag to set on each email. `null` leaves each flag unchanged. See [AddOrUpdateEmailFlag][], [CompleteEmailFlag][] and [RemoveEmailFlag][].

A flag can be set up using the [Literal Editor][Literal] by choosing [AddOrUpdateEmailFlag][], [CompleteEmailFlag][] or [RemoveEmailFlag][] and filling in its properties. See [Switching Type][].

| | |
|----------|----------|
| Data Type | [EmailFlag][] |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Expression][] |
| Default Value | No value (defaults to `null`) |

### Focus

The tab of the Focused Inbox to show each email in. `null` leaves it unchanged. See [EmailFocus][].

| | |
|----------|----------|
| Data Type | [Nullable][]&lt;[EmailFocus][]&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Expression][] |
| Default Value | No value (defaults to `null`) |

### Categories

The categories to set on each email. `null` leaves them unchanged.

| | |
|----------|----------|
| Data Type | [IEnumerable][]&lt;[String][]&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Expression][] |
| Default Value | No value (defaults to `null`) |

### Append Categories

`true` adds [Categories][Categories Property] to the ones each email already has. `false` replaces them. An empty list with `true` changes nothing. An empty list with `false` removes every category.

| | |
|----------|----------|
| Data Type | [Boolean][] |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Literal][] |
| Default Value | `false` |

### Mailbox

The mailbox holding the emails. An empty or `null` value uses the mailbox of the user in [Object Id][ObjectId Client Credentials] on the credentials. The mailbox is read once before any email is updated.

The mailbox can be:

- The email address (primary SMTP address) of a user or shared mailbox, such as `orders@contoso.com`.
- The user principal name of a user or shared mailbox, such as `orders@contoso.onmicrosoft.com`.
- The object id of a user or shared mailbox, such as `9a5c0f6e-1b2d-4c3e-8f7a-6d5b4c3a2e1f`.

| | |
|----------|----------|
| Data Type | [String][] |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Literal][] |
| Default Value | No value (defaults to `null`) |

### Credentials

The [Credentials][Credentials Property] object that includes all of the information required to connect to an [SMTP][] server hosted by [Outlook][]. There are two data types that can be used, which depends on the desired OAuth mechanism:

- [Microsoft365OAuthCredentials][]: Using client credentials. For information on:
  - What each of the properties in the [Microsoft365OAuthCredentials][] needs to be, see [Microsoft365OAuthCredentials][]
  - How to set up an [Outlook][] account so that this authentication mechanism can be used, see [Setting up an Outlook account for OAuth authentication using client credentials][]
- [Microsoft365OAuthCertificateCredentials][]: Using certificate credentials. For information on:
  - What each of the properties in the [Microsoft365OAuthCertificateCredentials][], see [Microsoft365OAuthCertificateCredentials][]
  - How to set up an [Outlook][] account so that this authentication mechanism can be used, see [Setting up an Outlook account for OAuth authentication using certificate credentials][]

Note that the Send Email Using Microsoft 365 block automatically handles retrieval of access tokens using the following rules:

- If an access token does not exist, a new access token will be retrieved and used when the block runs.
- If an access token already exists but is expired, a new access token will be retrieved and used when the block runs.
- If an access token already exists and is valid, it will be used when the block runs.

It is recommended to use a [Variable][] for [Credentials][Credentials Property] when it will be used across multiple Send Email Using Microsoft 365 blocks, as using a variable will allow for reuse of the same access token. Using a [Literal][] to set the [Credentials][Credentials Property] will cause the access token to only be used once and a new acccess token will be requested for every Send Email Using Microsoft 365 block.

|||
|----------|----------|
| Data Type | [Microsoft365Credentials][] |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Literal][] |
| Default Value | [Microsoft365OAuthCredentials][] with value shown below: |

```json
{
  "ClientId": "",
  "ClientSecret": "",
  "TenantId": "",
  "ObjectId": "",
}
```

### Proxy

Optional HTTP forward proxy for Microsoft 365 authentication and Graph API traffic. `null` sends the traffic directly.

| | |
|----------|----------|
| Data Type | [ProxySessionDetails][] |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Expression][] |
| Default Value | No value (defaults to `null`) |

## Exceptions

| Name | Description |
|--------------------------------------|-------------|
| [ArgumentException][] | Thrown when [Importance][Importance Property] is not one of the [EmailMessagePriority][] values (e.g. `(EmailMessagePriority)99`). This is checked before any email is updated. |
| | Thrown when [Focus][Focus Property] is not one of the [EmailFocus][] values (e.g. `(EmailFocus)99`). This is checked before any email is updated. |
| | Thrown when [Proxy][Proxy Property] is set and its type is not a named [ProxyType][] value (e.g. `(ProxyType)99`). |
| | Thrown when [Flag][Flag Property] has a start date later than its due date. This is checked before any email is updated. |
| [CryptographicException][] | Thrown when an incorrect [Certificate Path][] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| | Thrown when an incorrect [Certificate Password][] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| [HttpRequestException][] | Thrown when [Proxy][Proxy Property] is set and the proxy host or port is unreachable, or nothing is listening on the port. |
| | Thrown when [Proxy][Proxy Property] is set and the proxy host cannot be resolved. |
| | Thrown when [Proxy][Proxy Property] is set against a secured proxy and the proxy credentials are omitted, or the username or password is incorrect. |
| | Thrown when [Proxy][Proxy Property] type is HTTPS and the proxy only accepts HTTP, or the type is HTTP and the proxy only accepts HTTPS. |
| | Thrown when [Proxy][Proxy Property] type is HTTPS and the proxy certificate fails validation. |
| [MsalServiceException][] | Thrown when an invalid [Client Id][ClientId Client Credentials] is provided within [Microsoft365OAuthCredentials][]. |
| | Thrown when an invalid [Client Secret][ClientSecret Client Credentials] is provided within [Microsoft365OAuthCredentials][]. |
| | Thrown when an invalid [Tenant Id][TenantId Client Credentials] is provided within [Microsoft365OAuthCredentials][]. |
| | Thrown when an invalid [Client Id][ClientId Certificate Credentials] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| | Thrown when an invalid [Tenant Id][TenantId Certificate Credentials] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| [ODataError][] | Thrown when [Mailbox][Mailbox Property] does not exist. |
| | Thrown when an invalid [Object Id][ObjectId Client Credentials] is provided within [Microsoft365OAuthCredentials][]. |
| | Thrown when an invalid [Object Id][ObjectId Certificate Credentials] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| | Thrown when the client application does not have rights to read mail on behalf of the user in the credentials, or in [Mailbox][Mailbox Property]. |
| | Thrown when the client application can read mail in the mailbox but does not have rights to modify it. |
| [OperationFailedException][] | Thrown when one or more emails could not be updated. See [Id Exceptions][]. |
| | Thrown when no email with a message id in [Message Ids][MessageIds Property] exists in the mailbox. |
| | Thrown when a message id in [Message Ids][MessageIds Property] is not a valid identifier. |
| | Thrown when a message id in [Message Ids][MessageIds Property] is `null`. |
| | Thrown when a message id in [Message Ids][MessageIds Property] is empty (i.e. `""`). |
| | Thrown when a message id in [Message Ids][MessageIds Property] is duplicated and updating it failed. |
| [PropertyContainsNullOrEmptyItemException][] | Thrown when [Categories][Categories Property] contains a `null` item. This is checked before any email is updated. |
| | Thrown when [Categories][Categories Property] contains an empty item (i.e. `""`). This is checked before any email is updated. |
| [PropertyEmptyException][] | Thrown when [Message Ids][MessageIds Property] is empty (i.e. `[]`). |
| | Thrown when the [Client Id][ClientId Client Credentials] within [Microsoft365OAuthCredentials][] is empty (i.e. `""`). |
| | Thrown when the [Client Secret][ClientSecret Client Credentials] within [Microsoft365OAuthCredentials][] is empty (i.e. `""`). |
| | Thrown when the [Tenant Id][TenantId Client Credentials] within [Microsoft365OAuthCredentials][] is empty (i.e. `""`). |
| | Thrown when the [Object Id][ObjectId Client Credentials] within [Microsoft365OAuthCredentials][] is empty (i.e. `""`). |
| | Thrown when the [Certificate Path][] within [Microsoft365OAuthCertificateCredentials][] is empty (i.e. `""`). |
| | Thrown when the [Certificate Password][] within [Microsoft365OAuthCertificateCredentials][] is empty (i.e. `""`). |
| | Thrown when the [Client Id][ClientId Certificate Credentials] within [Microsoft365OAuthCertificateCredentials][] is empty (i.e. `""`). |
| | Thrown when the [Tenant Id][TenantId Certificate Credentials] within [Microsoft365OAuthCertificateCredentials][] is empty (i.e. `""`). |
| | Thrown when the [Object Id][ObjectId Certificate Credentials] within [Microsoft365OAuthCertificateCredentials][] is empty (i.e. `""`). |
| | Thrown when [Proxy][Proxy Property] is set and its [host][Host] is empty (i.e. `""`). |
| | Thrown when [Proxy][Proxy Property] is set and its credentials are [ProxyUserCredentials][] and the [username][Username] is empty (i.e. `""`). |
| | Thrown when [Proxy][Proxy Property] is set and its credentials are [ProxyUserCredentials][] and the [password][Password] is empty (i.e. `""`). |
| [PropertyNullException][] | Thrown when [Message Ids][MessageIds Property] is `null`. |
| | Thrown when [Credentials][Credentials Property] is `null`. |
| | Thrown when the [Client Id][ClientId Client Credentials] within [Microsoft365OAuthCredentials][] is `null`. |
| | Thrown when the [Client Secret][ClientSecret Client Credentials] within [Microsoft365OAuthCredentials][] is `null`. |
| | Thrown when the [Tenant Id][TenantId Client Credentials] within [Microsoft365OAuthCredentials][] is `null`. |
| | Thrown when the [Object Id][ObjectId Client Credentials] within [Microsoft365OAuthCredentials][] is `null`. |
| | Thrown when the [Certificate Path][] within [Microsoft365OAuthCertificateCredentials][] is `null`. |
| | Thrown when the [Certificate Password][] within [Microsoft365OAuthCertificateCredentials][] is `null`. |
| | Thrown when the [Client Id][ClientId Certificate Credentials] within [Microsoft365OAuthCertificateCredentials][] is `null`. |
| | Thrown when the [Tenant Id][TenantId Certificate Credentials] within [Microsoft365OAuthCertificateCredentials][] is `null`. |
| | Thrown when the [Object Id][ObjectId Certificate Credentials] within [Microsoft365OAuthCertificateCredentials][] is `null`. |
| | Thrown when [Proxy][Proxy Property] is set and its [server details][ProxyServerDetails] are `null`. |
| | Thrown when [Proxy][Proxy Property] is set and its [host][Host] is `null`. |
| | Thrown when [Proxy][Proxy Property] is set and its credentials are [ProxyUserCredentials][] and the [username][Username] is `null`. |
| | Thrown when [Proxy][Proxy Property] is set and its credentials are [ProxyUserCredentials][] and the [password][Password] is `null`. |
| [PropertyValueOutOfRangeException][] | Thrown when [Proxy][Proxy Property] is set and its [port][Port] is below `1` or above `65535`. For more information, see [Property Is Invalid][]. |

## Remarks

### Known Limitations

None

[MessageIds Property]: {{< ref "#message-ids" >}}
[IsRead Property]: {{< ref "#is-read" >}}
[Importance Property]: {{< ref "#importance" >}}
[Flag Property]: {{< ref "#flag" >}}
[Focus Property]: {{< ref "#focus" >}}
[Categories Property]: {{< ref "#categories" >}}
[AppendCategories Property]: {{< ref "#append-categories" >}}
[Mailbox Property]: {{< ref "#mailbox" >}}
[Credentials Property]: {{< ref "#credentials" >}}
[Proxy Property]: {{< ref "#proxy" >}}
[Exceptions Section]: {{< ref "#exceptions" >}}

[Input]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.WhatIsABlockProperty.Input" >}}
[Advanced]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.AdvancedProperties.MainDoc" >}}
[Variable]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.VariableEditor.MainDoc" >}}
[Literal]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.LiteralEditor.MainDoc" >}}
[Switching Type]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.LiteralEditor.SwitchingType" >}}
[Setting up an Outlook account for OAuth authentication using client credentials]: {{< url path="Cortex.Reference.Concepts.WorkingWith.Email.Authentication.SettingUpClientCredentialsOutlook" >}}
[Setting up an Outlook account for OAuth authentication using certificate credentials]: {{< url path="Cortex.Reference.Concepts.WorkingWith.Email.Authentication.SettingUpCertificateCredentialsOutlook" >}}
[SMTP]: {{< url path="Cortex.Reference.Glossary.P-T.SMTP" >}}
[Outlook]: {{< url path="Cortex.Reference.Glossary.K-O.Outlook" >}}
[Expression]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.ExpressionEditor.MainDoc" >}}
[Update Email Using Microsoft 365 Examples]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.UpdateEmail.UpdateEmailUsingMicrosoft365.Examples" >}}
[EncryptedText]: {{< url path="Cortex.Reference.DataTypes.Text.EncryptedText.MainDoc" >}}

[String]: {{< url path="Cortex.Reference.DataTypes.Text.String.MainDoc" >}}
[Boolean]: {{< url path="Cortex.Reference.DataTypes.ConditionalLogic.Boolean.MainDoc" >}}
[Nullable]: {{< url path="Cortex.Reference.DataTypes.Other.Nullable.MainDoc" >}}
[IEnumerable]: {{< url path="Cortex.Reference.DataTypes.Collections.IEnumerable_TItem.MainDoc" >}}
[EmailMessagePriority]: {{< url path="Cortex.Reference.DataTypes.Email.EmailMessagePriority.MainDoc" >}}
[EmailFlag]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.EmailFlag.MainDoc" >}}
[AddOrUpdateEmailFlag]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.AddOrUpdateEmailFlag.MainDoc" >}}
[CompleteEmailFlag]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.CompleteEmailFlag.MainDoc" >}}
[RemoveEmailFlag]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.RemoveEmailFlag.MainDoc" >}}
[EmailFocus]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.EmailFocus.MainDoc" >}}
[Microsoft365Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365Credentials.MainDoc" >}}
[ProxySessionDetails]: {{< url path="Cortex.Reference.DataTypes.Proxy.ProxySessionDetails.MainDoc" >}}
[ProxyServerDetails]: {{< url path="Cortex.Reference.DataTypes.Proxy.ProxySessionDetails.ServerDetails" >}}
[ProxyType]: {{< url path="Cortex.Reference.DataTypes.Proxy.ProxyServerDetails.Type" >}}
[Host]: {{< url path="Cortex.Reference.DataTypes.Proxy.ProxyServerDetails.Host" >}}
[Port]: {{< url path="Cortex.Reference.DataTypes.Proxy.ProxyServerDetails.Port" >}}
[ProxyUserCredentials]: {{< url path="Cortex.Reference.DataTypes.Proxy.ProxySessionDetails.Credentials" >}}
[Username]: {{< url path="Cortex.Reference.DataTypes.Proxy.Authentication.ProxyUserCredentials.Username" >}}
[Password]: {{< url path="Cortex.Reference.DataTypes.Proxy.Authentication.ProxyUserCredentials.Password" >}}
[Microsoft365OAuthCredentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCredentials.MainDoc" >}}
[Microsoft365OAuthCertificateCredentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.MainDoc" >}}
[ObjectId Client Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCredentials.ObjectId" >}}
[Certificate Path]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.CertificatePath" >}}
[Certificate Password]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.CertificatePassword" >}}
[ClientId Client Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCredentials.ClientId" >}}
[ClientSecret Client Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCredentials.ClientSecret" >}}
[TenantId Client Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCredentials.TenantId" >}}
[ClientId Certificate Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.ClientId" >}}
[TenantId Certificate Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.TenantId" >}}
[ObjectId Certificate Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.ObjectId" >}}

[ArgumentException]: {{< url path="MSDocs.DotNet.Api.System.ArgumentException" >}}
[CryptographicException]: {{< url path="MSDocs.DotNet.Api.System.Security.Cryptography.CryptographicException.MainDoc" >}}
[HttpRequestException]: {{< url path="MSDocs.DotNet.Api.System.Net.Http.HttpRequestException" >}}
[MsalServiceException]: {{< url path="MSDocs.DotNet.Api.Microsoft.Identity.Client.MsalServiceException.MainDoc" >}}
[ODataError]: {{< url path="MSDocs.DotNet.Api.Microsoft.Graph.Models.ODataErrors.ODataError.MainDoc" >}}
[OperationFailedException]: {{< url path="Cortex.Reference.Exceptions.Email.OperationFailedException.MainDoc" >}}
[Id Exceptions]: {{< url path="Cortex.Reference.Exceptions.Email.OperationFailedException.IdExceptions" >}}
[PropertyContainsNullOrEmptyItemException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyContainsNullOrEmptyItemException.MainDoc" >}}
[PropertyNullException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyNullException.MainDoc" >}}
[PropertyEmptyException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyEmptyException.MainDoc" >}}
[PropertyValueOutOfRangeException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyValueOutOfRangeException.MainDoc" >}}
[Property Is Invalid]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyValueOutOfRangeException.PropertyIsInvalid" >}}

[Id]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.Id" >}}
[OutlookEmail]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.MainDoc" >}}
[Immutable identifier]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.ImmutableIdentifier" >}}
[Get Emails Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.GetEmails.GetEmailsUsingMicrosoft365.MainDoc" >}}
[Update Email Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.UpdateEmail.UpdateEmailUsingMicrosoft365.MainDoc" >}}
[Shared Mailbox Example]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.GetEmails.GetEmailsUsingMicrosoft365.SharedMailboxExample" >}}
