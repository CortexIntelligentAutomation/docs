---
title: "Download Attachments Using Microsoft 365"
linkTitle: "Download Attachments Using Microsoft 365"
description: "Downloads the attachments of one or more Outlook emails into a folder."
---

{{< figure src="/blocks/Cortex_Blocks_Microsoft365_Outlook_DownloadAttachment_DownloadAttachmentsUsingMicrosoft365Block.png" alt="Icon" class="block-icon" >}}

# {{% param title %}}

<p class="namespace">(Cortex.Blocks.Microsoft365.Outlook.DownloadAttachment.DownloadAttachmentsUsingMicrosoft365Block)</p>

## Description

Downloads the attachments of each email in [Attachment Ids][AttachmentIds Property] into [Destination Folder Path][DestinationFolderPath Property], authenticating with the provided [Credentials][Credentials Property].

[Attachment Ids][AttachmentIds Property] is an [IDictionary][]&lt;[String][], [IEnumerable][]&lt;[String][]&gt;&gt;. Each key is the immutable [Id][] of an [OutlookEmail][]. The value is the [Ids][Attachment Id] of the [OutlookAttachment][] values to download from that email, or `null` to download every downloadable attachment on that email. Both ids are returned by [Get Emails Using Microsoft 365][].

A [File][Attachment Type File] attachment is saved under its file name. An [Item][] attachment is saved as an `.eml`, `.ics` or `.vcf` file, chosen from the content. A [Reference][] attachment is a link to a file held elsewhere and cannot be downloaded. See [Attachment types][].

The block sets [File Paths][FilePaths Property] to the paths of the files that were saved, keyed by message id and then by attachment id. Files saved before a failure are still output. One email failing does not stop the others. When any email fails, the block throws [OperationFailedException][] after it has attempted every email. To download one attachment, use [Download Attachment Using Microsoft 365][].

## Examples

### Download every attachment from the emails returned by Get Emails

This example saves every attachment that can be downloaded, other than inline attachments, from each email returned by a [Get Emails Using Microsoft 365][] block into `C:\Attachments`. A file that already has an attachment's name is kept, and the attachment is saved under the next free name. The paths of the saved files are output, keyed by message id and then by attachment id.

The OAuth mechanism in this example uses certificate credentials. Therefore, for this example to work correctly:

- [Credentials][Credentials Property] provided must be a [Microsoft365OAuthCertificateCredentials][]
- [Certificate Path][] must be a path pointing to a certificate accessible from the server executing the flow

For more information on:

- What each of the properties in the [Microsoft365OAuthCertificateCredentials][] needs to be, see [Microsoft365OAuthCertificateCredentials][]
- How to set up an [Outlook][] account so that this authentication mechanism can be used, see [Setting up an Outlook account for OAuth authentication using certificate credentials][]

#### Properties

| Property | Value | Notes |
|--------------------|---------------------------|------------------------------------------|
| [Attachment Ids][AttachmentIds Property] | `($)AttachmentIds`, with value `{"AAMkAGEmail1": null, "AAMkAGEmail2": null}`<br><br>In this example `($)AttachmentIds` has been set up using the following [Expression][]:<br><br>`($)Emails.ToDictionary(email => email.Key, email => (IEnumerable<string>)null)` | `($)AttachmentIds` is a variable of type [IDictionary][]&lt;[String][], [IEnumerable][]&lt;[String][]&gt;&gt;<br><br>`($)Emails` is the output of a [Get Emails Using Microsoft 365][] block, a dictionary keyed by each email's id. In this example it holds the emails `AAMkAGEmail1` and `AAMkAGEmail2`.<br><br>As the value for each email is `null`, every attachment on that email that can be downloaded is downloaded. For other ways to build this value, see [Setting up Attachment Ids][]. |
| [Destination Folder Path][DestinationFolderPath Property] | `($)DestinationFolderPath`, with value `@"C:\Attachments"` | `($)DestinationFolderPath` is a variable of type [String][]<br><br>The folder is created when it does not exist. See [File & Folder Paths][]. |
| [Include Inline Attachments][IncludeInlineAttachments Property] | `($)IncludeInlineAttachments`, with value `false` | `($)IncludeInlineAttachments` is a variable of type [Boolean][]<br><br>As `($)IncludeInlineAttachments` is `false`, inline attachments, such as images embedded in the body of `AAMkAGEmail1`, are skipped. An attachment asked for by id is downloaded whether or not it is inline. |
| [Overwrite][Overwrite Property] | `($)Overwrite`, with value `null` | `($)Overwrite` is a variable of type [Nullable][]&lt;[Boolean][]&gt;<br><br>As `($)Overwrite` is `null`, a file that already has an attachment's name is kept, and the attachment is saved as `name (1).ext`. |
| [Mailbox][Mailbox Property] | `($)Mailbox`, with value `null` | `($)Mailbox` is a variable of type [String][]<br><br>As `($)Mailbox` is `null`, the mailbox of the user in [Object Id][ObjectId Certificate Credentials] on the credentials is used. A mailbox is also commonly given as the email address of a user or shared mailbox, such as `orders@contoso.com`. For all the ways a mailbox can be given, see [Mailbox][Mailbox Property]. For an example that accesses a different mailbox, see [Get emails from a shared mailbox][Shared Mailbox Example]. |
| [Credentials][Credentials Property] | `($)Credentials`, with value `{"CertificatePath": "C:\\certificate.pfx", "CertificatePassword": "encryptedPassword", "ClientId": "clientId", "TenantId": "tenantId", "ObjectId": "objectId"}`<br><br>In this example `($)Credentials` has been set up using the following [Expression][]:<br><br> `new Microsoft365OAuthCertificateCredentials(certificatePath: @"C:\certificate.pfx", certificatePassword: "encryptedPassword", clientId: "clientId", tenantId: "tenantId", objectId: "objectId")` | `($)Credentials` is a variable of type [Microsoft365OAuthCertificateCredentials][]<br><br>The [Certificate Password][] property in the [Microsoft365OAuthCertificateCredentials][] must be encrypted, for more information on how to encrypt the password, see [EncryptedText][]. |
| [Proxy][Proxy Property] | `($)Proxy`, with value `null` | `($)Proxy` is a variable of type [ProxySessionDetails][]<br><br>As `($)Proxy` is `null`, the requests are sent to Microsoft 365 directly. |
| [File Paths][FilePaths Property] | `($)FilePaths`, with no value | `($)FilePaths` is a variable that will be set to an [IDictionary][]&lt;[String][], [IDictionary][]&lt;[String][], [String][]&gt;&gt; value |

#### Result

The two attachments on `AAMkAGEmail1` that are not inline, `invoice.pdf` and `receipt.pdf`, and the only attachment on `AAMkAGEmail2`, `agenda.ics`, are saved under `C:\Attachments`. `($)FilePaths` is set to the following. The outer key is the message id, and each inner key is the attachment id:

```json
{
  "AAMkAGEmail1": {
    "AAMkAGAttachment1": "C:\\Attachments\\invoice.pdf",
    "AAMkAGAttachment2": "C:\\Attachments\\receipt.pdf"
  },
  "AAMkAGEmail2": {
    "AAMkAGAttachment3": "C:\\Attachments\\agenda.ics"
  }
}
```

For an example that uses client credentials, see the [Download Attachment Using Microsoft 365 examples][Download Attachment Using Microsoft 365 Examples].

***

## Properties

### Attachment Ids

The attachments to download, keyed by the message id of the email holding them. The value for each key is an [IEnumerable][]&lt;[String][]&gt;, which can be a list of attachment ids to download specific attachments, or `null` to download every attachment on that email that can be downloaded, in the order they are on the email. A `null` value skips inline attachments unless [Include Inline Attachments][IncludeInlineAttachments Property] is `true`. An attachment asked for by its id is downloaded whether or not it is inline. A duplicate attachment id in an email's list is only processed at its first occurrence, and any later occurrences are skipped. If the first occurrence fails, the block throws an [OperationFailedException][] once every email has been attempted. See [Exceptions][Exceptions Section]. A [Reference][] attachment asked for by its id cannot be downloaded, so the block throws an [OperationFailedException][] once every email has been attempted. See [Exceptions][Exceptions Section]. For examples of how to build this value from a `($)Emails` output from a [Get Emails Using Microsoft 365][] block, see [Setting up Attachment Ids][].

| | |
|----------|----------|
| Data Type | [IDictionary][]&lt;[String][], [IEnumerable][]&lt;[String][]&gt;&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Expression][] |
| Default Value | [IDictionary][]&lt;[String][], [IEnumerable][]&lt;[String][]&gt;&gt; with value shown below: |

```csharp
new Dictionary<string, IEnumerable<string>>()
{
    {
        ($)MessageId,
        null
    }
}
```

### Destination Folder Path

The path of the folder to save the attachments into. The folder is created before any attachment is downloaded. A problem creating it fails every email and nothing is downloaded. See [File & Folder Paths][].

| | |
|----------|----------|
| Data Type | [String][] |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Literal][] |
| Default Value | No value (defaults to `""`) |

### Include Inline Attachments

`true` also downloads attachments embedded in the body when the list of attachment ids for an email is `null`. `false` skips those inline attachments. An attachment requested by id is downloaded either way.

| | |
|----------|----------|
| Data Type | [Boolean][] |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Literal][] |
| Default Value | `false` |

### Overwrite

What happens when a file with an attachment's name already exists.

- `null` keeps the existing file and saves the attachment as `name (1).ext`, then `name (2).ext`, and so on. A folder with that name counts as taken too.
- `true` replaces the existing file. A file that is read-only, hidden or in use by another application, or a folder with the attachment's name, is not replaced, so the block throws an [OperationFailedException][] once every email has been attempted. See [Exceptions][Exceptions Section].
- `false` does not save the attachment when the file already exists, so the block throws an [OperationFailedException][] once every email has been attempted. See [Exceptions][Exceptions Section].

| | |
|----------|----------|
| Data Type | [Nullable][]&lt;[Boolean][]&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Expression][] |
| Default Value | No value (defaults to `null`) |

### Mailbox

The mailbox holding the emails. An empty or `null` value uses the mailbox of the user in [Object Id][ObjectId Client Credentials] on the credentials. The mailbox is read once before any attachment is downloaded.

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

### File Paths

The paths of the files the attachments were saved to, keyed by message id and then by attachment id. When the block throws, this is still set to the files saved before the failure, unless execution was stopped.

| | |
|----------|----------|
| Data Type | [IDictionary][]&lt;[String][], [IDictionary][]&lt;[String][], [String][]&gt;&gt; |
| Property Type | [Output][] |
| Is [Advanced][] | `false` |
| Default Editor | [Variable][] |
| Default Value | `($)FilePaths` with no value |

## Exceptions

The exceptions thrown by the block can be found below:

| Name     | Description |
|----------|----------|
| [ArgumentException][] | Thrown when [Proxy][Proxy Property] is set and its type is not a named [ProxyType][] value (e.g. `(ProxyType)99`). |
| [CryptographicException][] | Thrown when an incorrect [Certificate Path][] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| | Thrown when an incorrect [Certificate Password][] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| [HttpRequestException][] | Thrown when [Proxy][Proxy Property] is set and the proxy host or port is unreachable, or nothing is listening on the port. |
| | Thrown when [Proxy][Proxy Property] is set and the proxy host cannot be resolved. |
| | Thrown when [Proxy][Proxy Property] is set against a secured proxy and the proxy credentials are omitted, or the username or password is incorrect. |
| | Thrown when [Proxy][Proxy Property] type is HTTPS and the proxy only accepts HTTP, or the type is HTTP and the proxy only accepts HTTPS. |
| | Thrown when [Proxy][Proxy Property] type is HTTPS and the proxy certificate fails validation. |
| [InvalidPathException][] | The [Destination Folder Path][DestinationFolderPath Property] points to a file. |
|                              | The [Destination Folder Path][DestinationFolderPath Property] contains leading spaces. |
|                              | The [Destination Folder Path][DestinationFolderPath Property] contains only whitespace, or the NUL character (i.e. `\0`), or contains one or more invalid characters (i.e. `"`, `*`, `?`, `\|`, `<`, `>`, `:`, `\`, `/`) in any file or folder names. |
|                              | The [Destination Folder Path][DestinationFolderPath Property] exceeds the system-defined maximum length (typically 32,767 characters). |
| [MsalServiceException][] | Thrown when an invalid [Client Id][ClientId Client Credentials] is provided within [Microsoft365OAuthCredentials][]. |
| | Thrown when an invalid [Client Secret][ClientSecret Client Credentials] is provided within [Microsoft365OAuthCredentials][]. |
| | Thrown when an invalid [Tenant Id][TenantId Client Credentials] is provided within [Microsoft365OAuthCredentials][]. |
| | Thrown when an invalid [Client Id][ClientId Certificate Credentials] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| | Thrown when an invalid [Tenant Id][TenantId Certificate Credentials] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| [ODataError][] | Thrown when [Mailbox][Mailbox Property] does not exist. |
| | Thrown when an invalid [Object Id][ObjectId Client Credentials] is provided within [Microsoft365OAuthCredentials][]. |
| | Thrown when an invalid [Object Id][ObjectId Certificate Credentials] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| | Thrown when the client application does not have rights to read mail on behalf of the user in the credentials, or in [Mailbox][Mailbox Property]. |
| [OperationFailedException][] | An email in [Attachment Ids][AttachmentIds Property] cannot be read. |
|                              | A message id in [Attachment Ids][AttachmentIds Property] is not a valid identifier. |
|                              | A message id in [Attachment Ids][AttachmentIds Property] is `""`. |
|                              | An attachment id is `null`. |
|                              | An attachment id is empty (i.e. `""`). |
|                              | An attachment id is not a valid identifier. |
|                              | An attachment id is duplicated and downloading the first occurrence failed. |
|                              | An attachment id is not an attachment of that email. |
|                              | An attachment asked for by its id has an [Attachment Type][] of [Reference][]. |
|                              | An attachment asked for by its id has an [Attachment Type][] of [Unknown][]. |
|                              | The [Destination Folder Path][DestinationFolderPath Property] is invalid (for example, it is on an unmapped drive). |
|                              | The network name in the [Destination Folder Path][DestinationFolderPath Property] is unknown. |
|                              | The user the flow is executing as does not have the required permissions to create the [Destination Folder Path][DestinationFolderPath Property]. |
|                              | The user the flow is executing as does not have the required permissions to write an attachment into the [Destination Folder Path][DestinationFolderPath Property]. |
|                              | There is not enough space to save an attachment. |
|                              | The file an attachment would be saved to is in use by another application. |
|                              | An attachment's file name is longer than 255 characters. |
|                              | An unexpected error occurs when saving an attachment. |
|                              | A file with an attachment's name already exists and [Overwrite][Overwrite Property] is `false`. |
|                              | A file with an attachment's name already exists, is read-only, and [Overwrite][Overwrite Property] is `true`. |
|                              | A file with an attachment's name already exists, is hidden, and [Overwrite][Overwrite Property] is `true`. |
|                              | A folder with an attachment's name already exists in the [Destination Folder Path][DestinationFolderPath Property]. |
| [PropertyEmptyException][] | Thrown when [Attachment Ids][AttachmentIds Property] is empty. |
| | Thrown when [Destination Folder Path][DestinationFolderPath Property] is empty (i.e. `""`). |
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
| [PropertyNullException][] | Thrown when [Attachment Ids][AttachmentIds Property] is `null`. |
| | Thrown when [Destination Folder Path][DestinationFolderPath Property] is `null`. |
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

### Handling of Exceptions

If an attachment cannot be downloaded, the exception is recorded and the block carries on with the remaining attachments and emails. Once every email has been attempted, all of the recorded exceptions are thrown together within one [OperationFailedException][]. [File Paths][FilePaths Property] still contains the files that were saved.

The [Id Exceptions][] property within the [OperationFailedException][] contains all failures encountered by block:

- The [Id Exceptions][] has one entry for each email that failed, keyed by message id.
- When the email itself could not be read, for example because its message id is not valid, the value of that key is the exception thrown for that email.
- When one or more of the email's attachments failed, the value is another [OperationFailedException][]. Its own [Id Exceptions][] has one entry for each attachment that failed, keyed by attachment id, with the value being the exception thrown when downloading that attachment.

For example, if `AAMkAGAttachment9` is not an attachment of `AAMkAGEmail1`, the [OperationFailedException's][OperationFailedException] [Id Exceptions][] dictionary would have the key `AAMkAGEmail1` and its value would be another [OperationFailedException][], which would have the [Id Exceptions][] dictionary with the key `AAMkAGAttachment9` and its value the [ODataError][] returned by Microsoft 365.

A problem creating the [Destination Folder Path][DestinationFolderPath Property] is recorded against every email, and nothing is downloaded.

### File names

The file is named after the attachment. Microsoft 365 returns that name as the sender's system gave it, so it can contain characters Windows does not allow in a file name. This is most common for an attached email, whose name is its subject, for example `RE: Budget?`.

Each of `"`, `<`, `>`, `|`, `:`, `*`, `?`, `\`, `/` and the characters `0`–`31` is replaced with `_`. `RE: Budget?` is saved as `RE_ Budget_.eml`.

Trailing spaces and periods are removed, because Windows drops them from a file name. A name that is empty once those characters are removed is saved as `attachment`.

A file name Windows reserves, such as `con.pdf`, is saved with `_` inserted before the extension, for example `con_.pdf`. The reserved names are `CON`, `PRN`, `AUX`, `NUL`, `COM0`–`COM9` and `LPT0`–`LPT9`, in any case, with or without an extension.

The characters are replaced before the name is compared with the files already in the folder, so `a:b.pdf` and `a?b.pdf` are both saved as `a_b.pdf`. [Overwrite][Overwrite Property] decides that clash the same way as any other. An [Item][] attachment, such as an attached email, event or contact, has no extension of its own, so the block chooses one from its content once the characters have been replaced: `.ics` for an event, `.vcf` for a contact, and `.eml` for an email or any other kind of item. For example, an attached email with the subject `RE: Budget?` is saved as `RE_ Budget_.eml`.

### Setting up Attachment Ids

In the following examples, `($)Emails` is the output of a [Get Emails Using Microsoft 365][] block with [Include Attachment Details][] set to `true`.

Each expression that picks attachments by their details only keeps attachments whose `IsDownloadable` is `true`, because a [Reference][] attachment asked for by its id cannot be downloaded.

#### All emails

These examples download attachments from every email in `($)Emails`. When attachments are picked by their details, emails without a matching attachment are left out.

##### Every attachment

```csharp
($)Emails.ToDictionary(
    email => email.Key,
    email => (IEnumerable<string>)null)
```

A `null` value downloads every attachment on the email that can be downloaded. It skips inline attachments unless [Include Inline Attachments][IncludeInlineAttachments Property] is `true`.

##### Attachments whose name contains text

This downloads the attachments whose name contains `invoice`, ignoring case.

```csharp
($)Emails
    .Where(email => email.Value.Attachments.Any(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase)))
    .ToDictionary(
        email => email.Key,
        email => email.Value.Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase))
            .Select(attachment => attachment.Id))
```

##### Attachments with a specific extension

This downloads the attachments whose name ends with `.pdf`, ignoring case.

```csharp
($)Emails
    .Where(email => email.Value.Attachments.Any(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.EndsWith(".pdf", StringComparison.OrdinalIgnoreCase)))
    .ToDictionary(
        email => email.Key,
        email => email.Value.Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.EndsWith(".pdf", StringComparison.OrdinalIgnoreCase))
            .Select(attachment => attachment.Id))
```

##### Attachments of one type

This downloads the [File][Attachment Type File] attachments. The same expression with `OutlookAttachmentType.Item` downloads the [Item][] attachments, such as attached emails, events and contacts. [Reference][] and [Unknown][] attachments cannot be downloaded, so they are left out by `attachment.IsDownloadable`. For all the attachment types, see [Attachment types][].

```csharp
($)Emails
    .Where(email => email.Value.Attachments.Any(attachment => attachment.IsDownloadable && attachment.AttachmentType == OutlookAttachmentType.File))
    .ToDictionary(
        email => email.Key,
        email => email.Value.Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.AttachmentType == OutlookAttachmentType.File)
            .Select(attachment => attachment.Id))
```

##### Attachments up to a size

This downloads the attachments that are 5 MB or smaller. The size of an attachment is in bytes, so 5 MB is `5 * 1024 * 1024`.

```csharp
($)Emails
    .Where(email => email.Value.Attachments.Any(attachment => attachment.IsDownloadable && attachment.Size <= 5 * 1024 * 1024))
    .ToDictionary(
        email => email.Key,
        email => email.Value.Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Size <= 5 * 1024 * 1024)
            .Select(attachment => attachment.Id))
```

For a different size, replace `attachment.Size <= 5 * 1024 * 1024` in both places with one of the following:

| Attachments | Condition |
|-|-|
| 500 KB or smaller | `attachment.Size <= 500 * 1024` |
| 1 MB or smaller | `attachment.Size <= 1024 * 1024` |
| 25 MB or smaller | `attachment.Size <= 25 * 1024 * 1024` |
| Larger than 10 MB | `attachment.Size > 10 * 1024 * 1024` |
| Between 1 MB and 5 MB | `attachment.Size >= 1024 * 1024 && attachment.Size <= 5 * 1024 * 1024` |

##### Inline attachments

This downloads only the inline attachments, such as images shown in the body of the email. An attachment asked for by its id is downloaded whether or not it is inline, so [Include Inline Attachments][IncludeInlineAttachments Property] does not need to be `true`.

```csharp
($)Emails
    .Where(email => email.Value.Attachments.Any(attachment => attachment.IsDownloadable && attachment.IsInline))
    .ToDictionary(
        email => email.Key,
        email => email.Value.Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.IsInline)
            .Select(attachment => attachment.Id))
```

##### Attachments matching several details

This downloads the attachments whose name contains `invoice`, ignoring case, that are 5 MB or smaller, and that are not inline. The details are joined with `&&`, so an attachment is only downloaded when it matches all of them. Any of the details in the examples above can be combined in the same way.

```csharp
($)Emails
    .Where(email => email.Value.Attachments.Any(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase) && attachment.Size <= 5 * 1024 * 1024 && !attachment.IsInline))
    .ToDictionary(
        email => email.Key,
        email => email.Value.Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase) && attachment.Size <= 5 * 1024 * 1024 && !attachment.IsInline)
            .Select(attachment => attachment.Id))
```

#### Several emails

In these examples, `($)MessageIds` is a list of the message ids of the emails to download the attachments from, such as `new List<string>(){ "AAMkAGEmail1", "AAMkAGEmail2" }`. Each message id must be one of the keys in `($)Emails`, and must only appear once. When attachments are picked by their details, emails without a matching attachment are left out.

##### Every attachment

```csharp
($)MessageIds.ToDictionary(
    messageId => messageId,
    messageId => (IEnumerable<string>)null)
```

A `null` value downloads every attachment on the email that can be downloaded. It skips inline attachments unless [Include Inline Attachments][IncludeInlineAttachments Property] is `true`. This expression does not use `($)Emails`, so [Include Attachment Details][] does not need to be `true`.

##### Attachments whose name contains text

This downloads the attachments whose name contains `invoice`, ignoring case.

```csharp
($)MessageIds
    .Where(messageId => ($)Emails[messageId].Attachments.Any(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase)))
    .ToDictionary(
        messageId => messageId,
        messageId => ($)Emails[messageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase))
            .Select(attachment => attachment.Id))
```

##### Attachments with a specific extension

This downloads the attachments whose name ends with `.pdf`, ignoring case.

```csharp
($)MessageIds
    .Where(messageId => ($)Emails[messageId].Attachments.Any(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.EndsWith(".pdf", StringComparison.OrdinalIgnoreCase)))
    .ToDictionary(
        messageId => messageId,
        messageId => ($)Emails[messageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.EndsWith(".pdf", StringComparison.OrdinalIgnoreCase))
            .Select(attachment => attachment.Id))
```

##### Attachments of one type

This downloads the [File][Attachment Type File] attachments. The same expression with `OutlookAttachmentType.Item` downloads the [Item][] attachments, such as attached emails, events and contacts. [Reference][] and [Unknown][] attachments cannot be downloaded, so they are left out by `attachment.IsDownloadable`. For all the attachment types, see [Attachment types][].

```csharp
($)MessageIds
    .Where(messageId => ($)Emails[messageId].Attachments.Any(attachment => attachment.IsDownloadable && attachment.AttachmentType == OutlookAttachmentType.File))
    .ToDictionary(
        messageId => messageId,
        messageId => ($)Emails[messageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.AttachmentType == OutlookAttachmentType.File)
            .Select(attachment => attachment.Id))
```

##### Attachments up to a size

This downloads the attachments that are 5 MB or smaller. The size of an attachment is in bytes, so 5 MB is `5 * 1024 * 1024`.

```csharp
($)MessageIds
    .Where(messageId => ($)Emails[messageId].Attachments.Any(attachment => attachment.IsDownloadable && attachment.Size <= 5 * 1024 * 1024))
    .ToDictionary(
        messageId => messageId,
        messageId => ($)Emails[messageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Size <= 5 * 1024 * 1024)
            .Select(attachment => attachment.Id))
```

For a different size, replace `attachment.Size <= 5 * 1024 * 1024` in both places with one of the following:

| Attachments | Condition |
|-|-|
| 500 KB or smaller | `attachment.Size <= 500 * 1024` |
| 1 MB or smaller | `attachment.Size <= 1024 * 1024` |
| 25 MB or smaller | `attachment.Size <= 25 * 1024 * 1024` |
| Larger than 10 MB | `attachment.Size > 10 * 1024 * 1024` |
| Between 1 MB and 5 MB | `attachment.Size >= 1024 * 1024 && attachment.Size <= 5 * 1024 * 1024` |

##### Inline attachments

This downloads only the inline attachments, such as images shown in the body of the email. An attachment asked for by its id is downloaded whether or not it is inline, so [Include Inline Attachments][IncludeInlineAttachments Property] does not need to be `true`.

```csharp
($)MessageIds
    .Where(messageId => ($)Emails[messageId].Attachments.Any(attachment => attachment.IsDownloadable && attachment.IsInline))
    .ToDictionary(
        messageId => messageId,
        messageId => ($)Emails[messageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.IsInline)
            .Select(attachment => attachment.Id))
```

##### Attachments matching several details

This downloads the attachments whose name contains `invoice`, ignoring case, that are 5 MB or smaller, and that are not inline. The details are joined with `&&`, so an attachment is only downloaded when it matches all of them. Any of the details in the examples above can be combined in the same way.

```csharp
($)MessageIds
    .Where(messageId => ($)Emails[messageId].Attachments.Any(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase) && attachment.Size <= 5 * 1024 * 1024 && !attachment.IsInline))
    .ToDictionary(
        messageId => messageId,
        messageId => ($)Emails[messageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase) && attachment.Size <= 5 * 1024 * 1024 && !attachment.IsInline)
            .Select(attachment => attachment.Id))
```

#### One email

In these examples, `($)MessageId` is the message id of the email to download the attachments from, such as `"AAMkAGEmail1"`, and must be one of the keys in `($)Emails`. When no attachment on the email matches, nothing is downloaded and the entry for the email in [File Paths][FilePaths Property] is empty.

##### Every attachment

```csharp
new Dictionary<string, IEnumerable<string>>()
{
    {
        ($)MessageId,
        null
    }
}
```

A `null` value downloads every attachment on the email that can be downloaded. It skips inline attachments unless [Include Inline Attachments][IncludeInlineAttachments Property] is `true`. This is the default value of [Attachment Ids][AttachmentIds Property], and does not use `($)Emails`.

##### Attachments whose name contains text

This downloads the attachments whose name contains `invoice`, ignoring case.

```csharp
new Dictionary<string, IEnumerable<string>>()
{
    {
        ($)MessageId,
        ($)Emails[($)MessageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase))
            .Select(attachment => attachment.Id)
    }
}
```

##### Attachments with a specific extension

This downloads the attachments whose name ends with `.pdf`, ignoring case.

```csharp
new Dictionary<string, IEnumerable<string>>()
{
    {
        ($)MessageId,
        ($)Emails[($)MessageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.EndsWith(".pdf", StringComparison.OrdinalIgnoreCase))
            .Select(attachment => attachment.Id)
    }
}
```

##### Attachments of one type

This downloads the [File][Attachment Type File] attachments. The same expression with `OutlookAttachmentType.Item` downloads the [Item][] attachments, such as attached emails, events and contacts. [Reference][] and [Unknown][] attachments cannot be downloaded, so they are left out by `attachment.IsDownloadable`. For all the attachment types, see [Attachment types][].

```csharp
new Dictionary<string, IEnumerable<string>>()
{
    {
        ($)MessageId,
        ($)Emails[($)MessageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.AttachmentType == OutlookAttachmentType.File)
            .Select(attachment => attachment.Id)
    }
}
```

##### Attachments up to a size

This downloads the attachments that are 5 MB or smaller. The size of an attachment is in bytes, so 5 MB is `5 * 1024 * 1024`.

```csharp
new Dictionary<string, IEnumerable<string>>()
{
    {
        ($)MessageId,
        ($)Emails[($)MessageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Size <= 5 * 1024 * 1024)
            .Select(attachment => attachment.Id)
    }
}
```

For a different size, replace `attachment.Size <= 5 * 1024 * 1024` with one of the following:

| Attachments | Condition |
|-|-|
| 500 KB or smaller | `attachment.Size <= 500 * 1024` |
| 1 MB or smaller | `attachment.Size <= 1024 * 1024` |
| 25 MB or smaller | `attachment.Size <= 25 * 1024 * 1024` |
| Larger than 10 MB | `attachment.Size > 10 * 1024 * 1024` |
| Between 1 MB and 5 MB | `attachment.Size >= 1024 * 1024 && attachment.Size <= 5 * 1024 * 1024` |

##### Inline attachments

This downloads only the inline attachments, such as images shown in the body of the email. An attachment asked for by its id is downloaded whether or not it is inline, so [Include Inline Attachments][IncludeInlineAttachments Property] does not need to be `true`.

```csharp
new Dictionary<string, IEnumerable<string>>()
{
    {
        ($)MessageId,
        ($)Emails[($)MessageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.IsInline)
            .Select(attachment => attachment.Id)
    }
}
```

##### Attachments matching several details

This downloads the attachments whose name contains `invoice`, ignoring case, that are 5 MB or smaller, and that are not inline. The details are joined with `&&`, so an attachment is only downloaded when it matches all of them. Any of the details in the examples above can be combined in the same way.

```csharp
new Dictionary<string, IEnumerable<string>>()
{
    {
        ($)MessageId,
        ($)Emails[($)MessageId].Attachments
            .Where(attachment => attachment.IsDownloadable && attachment.Name != null && attachment.Name.Contains("invoice", StringComparison.OrdinalIgnoreCase) && attachment.Size <= 5 * 1024 * 1024 && !attachment.IsInline)
            .Select(attachment => attachment.Id)
    }
}
```

### Known Limitations

- A reference attachment (eg. OneDrive or SharePoint file) has no content stored in the email, so it cannot be downloaded.

[AttachmentIds Property]: {{< ref "#attachment-ids" >}}
[Setting up Attachment Ids]: {{< ref "#setting-up-attachment-ids" >}}
[DestinationFolderPath Property]: {{< ref "#destination-folder-path" >}}
[Overwrite Property]: {{< ref "#overwrite" >}}
[IncludeInlineAttachments Property]: {{< ref "#include-inline-attachments" >}}
[Mailbox Property]: {{< ref "#mailbox" >}}
[Credentials Property]: {{< ref "#credentials" >}}
[Proxy Property]: {{< ref "#proxy" >}}
[Exceptions Section]: {{< ref "#exceptions" >}}
[FilePaths Property]: {{< ref "#file-paths" >}}

[Input]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.WhatIsABlockProperty.Input" >}}
[Output]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.WhatIsABlockProperty.Output" >}}
[Advanced]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.AdvancedProperties.MainDoc" >}}
[Variable]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.VariableEditor.MainDoc" >}}
[Literal]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.LiteralEditor.MainDoc" >}}
[Setting up an Outlook account for OAuth authentication using client credentials]: {{< url path="Cortex.Reference.Concepts.WorkingWith.Email.Authentication.SettingUpClientCredentialsOutlook" >}}
[Setting up an Outlook account for OAuth authentication using certificate credentials]: {{< url path="Cortex.Reference.Concepts.WorkingWith.Email.Authentication.SettingUpCertificateCredentialsOutlook" >}}
[SMTP]: {{< url path="Cortex.Reference.Glossary.P-T.SMTP" >}}
[Outlook]: {{< url path="Cortex.Reference.Glossary.K-O.Outlook" >}}
[Expression]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.ExpressionEditor.MainDoc" >}}
[Download Attachment Using Microsoft 365 Examples]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.DownloadAttachment.DownloadAttachmentUsingMicrosoft365.Examples" >}}
[EncryptedText]: {{< url path="Cortex.Reference.DataTypes.Text.EncryptedText.MainDoc" >}}

[String]: {{< url path="Cortex.Reference.DataTypes.Text.String.MainDoc" >}}
[Boolean]: {{< url path="Cortex.Reference.DataTypes.ConditionalLogic.Boolean.MainDoc" >}}
[Nullable]: {{< url path="Cortex.Reference.DataTypes.Other.Nullable.MainDoc" >}}
[IDictionary]: {{< url path="Cortex.Reference.DataTypes.Collections.IDictionary.MainDoc" >}}
[IEnumerable]: {{< url path="Cortex.Reference.DataTypes.Collections.IEnumerable_TItem.MainDoc" >}}
[OutlookEmail]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.MainDoc" >}}
[OutlookAttachment]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachment.MainDoc" >}}
[Id]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.Id" >}}
[Attachment Id]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachment.Id" >}}
[Reference]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachmentType.Reference" >}}
[Unknown]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachmentType.Unknown" >}}
[Attachment Type]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachment.AttachmentType" >}}
[Attachment types]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachmentType.MainDoc" >}}
[Item]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachmentType.Item" >}}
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

[CryptographicException]: {{< url path="MSDocs.DotNet.Api.System.Security.Cryptography.CryptographicException.MainDoc" >}}
[HttpRequestException]: {{< url path="MSDocs.DotNet.Api.System.Net.Http.HttpRequestException" >}}
[InvalidPathException]: {{< url path="Cortex.Reference.Exceptions.FilesAndFolders.InvalidPathException.MainDoc" >}}
[MsalServiceException]: {{< url path="MSDocs.DotNet.Api.Microsoft.Identity.Client.MsalServiceException.MainDoc" >}}
[ODataError]: {{< url path="MSDocs.DotNet.Api.Microsoft.Graph.Models.ODataErrors.ODataError.MainDoc" >}}
[OperationFailedException]: {{< url path="Cortex.Reference.Exceptions.Email.OperationFailedException.MainDoc" >}}
[Id Exceptions]: {{< url path="Cortex.Reference.Exceptions.Email.OperationFailedException.IdExceptions" >}}
[PropertyNullException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyNullException.MainDoc" >}}
[PropertyEmptyException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyEmptyException.MainDoc" >}}
[PropertyValueOutOfRangeException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyValueOutOfRangeException.MainDoc" >}}
[Property Is Invalid]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyValueOutOfRangeException.PropertyIsInvalid" >}}
[ArgumentException]: {{< url path="MSDocs.DotNet.Api.System.ArgumentException" >}}

[File & Folder Paths]: {{< url path="Cortex.Reference.Concepts.WorkingWith.FilesAndFolders.Paths.MainDoc" >}}
[Get Emails Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.GetEmails.GetEmailsUsingMicrosoft365.MainDoc" >}}
[Include Attachment Details]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.GetEmails.GetEmailsUsingMicrosoft365.IncludeAttachmentDetails" >}}
[Attachment Type File]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachmentType.File" >}}
[Download Attachment Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.DownloadAttachment.DownloadAttachmentUsingMicrosoft365.MainDoc" >}}
[Shared Mailbox Example]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.GetEmails.GetEmailsUsingMicrosoft365.SharedMailboxExample" >}}
