---
title: "Get Emails Using Microsoft 365"
linkTitle: "Get Emails Using Microsoft 365"
description: "Gets the emails in a mail folder that match the given search and filters."
---

{{< figure src="/blocks/Cortex_Blocks_Microsoft365_Outlook_GetEmails_GetEmailsUsingMicrosoft365Block.png" alt="Icon" class="block-icon" >}}

# {{% param title %}}

<p class="namespace">(Cortex.Blocks.Microsoft365.Outlook.GetEmails.GetEmailsUsingMicrosoft365Block)</p>

## Description

Gets the emails in the specified [Mail Folder][MailFolder Property] that match the given [Search][Search Property] and filters, authenticating with the provided [Credentials][Credentials Property].

Each returned email is an [OutlookEmail][]. The block returns them in [Emails][Emails Property], an [IDictionary][]&lt;[String][], [OutlookEmail][]&gt; keyed by the email's immutable [Id][]. That id does not change when the email is moved, and it is the id the [Delete Email Using Microsoft 365][], [Move Email Using Microsoft 365][], [Update Email Using Microsoft 365][] and [Download Attachment Using Microsoft 365][] blocks use.

The block reads the mailbox through Microsoft Graph. This block only supports authentication via OAuth (using [Microsoft365OAuthCredentials][] or [Microsoft365OAuthCertificateCredentials][]).

## Examples

### Get unread supplier invoices with a PDF attached

This example reads up to 10 unread emails in `Inbox` that were received during September 2026, oldest first. An email is only returned when it was sent to an `accounts` address by a `contoso.com` address, its subject contains `invoice`, its body contains `amount due`, and it has an attachment whose name ends with `.pdf`. Each email includes its body as plain text, but not the details of its attachments.

#### Properties

| Property | Value | Notes |
|--------------------|---------------------------|------------------------------------------|
| [Mail Folder][MailFolder Property] | `($)MailFolder`, with value `"Inbox"` | `($)MailFolder` is a variable of type [String][]<br><br>`Inbox` is a well-known folder name. A folder is also commonly given as a `/` separated path of folder display names, such as `Projects/Invoices`. For all the ways a folder can be given, see [Mail Folder][MailFolder Property]. |
| [Search][Search Property] | `($)Search`, with value:<br><br>To: starts with `"accounts"`<br>From: ends with `"@contoso.com"`<br>Cc: `null`<br>Bcc: `null`<br>Subject: contains `"invoice"`<br>Body: contains `"amount due"`<br>Attachment Name: ends with `".pdf"`<br>Comparison Type: `StringComparison.OrdinalIgnoreCase`<br><br>Each part that is set uses `SearchOptions.LiteralText`.<br><br>In this example `($)Search` has been set up using the following [Expression][]:<br><br>`new EmailSearchSettings(`<br>&nbsp;&nbsp;&nbsp;&nbsp;`to: new TextToFindAdvanced(startsWith: "accounts", contains: null, endsWith: null, searchOptions: SearchOptions.LiteralText),`<br>&nbsp;&nbsp;&nbsp;&nbsp;`from: new TextToFindAdvanced(startsWith: null, contains: null, endsWith: "@contoso.com", searchOptions: SearchOptions.LiteralText),`<br>&nbsp;&nbsp;&nbsp;&nbsp;`cc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`bcc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`subject: new TextToFindAdvanced(startsWith: null, contains: "invoice", endsWith: null, searchOptions: SearchOptions.LiteralText),`<br>&nbsp;&nbsp;&nbsp;&nbsp;`body: new TextToFindAdvanced(startsWith: null, contains: "amount due", endsWith: null, searchOptions: SearchOptions.LiteralText),`<br>&nbsp;&nbsp;&nbsp;&nbsp;`attachmentName: new TextToFindAdvanced(startsWith: null, contains: null, endsWith: ".pdf", searchOptions: SearchOptions.LiteralText),`<br>&nbsp;&nbsp;&nbsp;&nbsp;`comparisonType: StringComparison.OrdinalIgnoreCase)` | `($)Search` is a variable of type [EmailSearchSettings][]<br><br>An email is only returned when every part that is set matches, ignoring case. For To and From, either the address or the display name can match. For Attachment Name, at least one attachment must match.<br><br>Cc and Bcc are `null`, so they are not searched. |
| [Read State][ReadState Property] | `($)ReadState`, with value `EmailReadState.Unread` | `($)ReadState` is a variable of type [EmailReadState][] |
| [Received After][ReceivedAfter Property] | `($)ReceivedAfter`, with value of [DateTimeOffset][] that has a text representation of `2026-09-01T00:00:00+00:00` | `($)ReceivedAfter` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Received Before][ReceivedBefore Property] | `($)ReceivedBefore`, with value of [DateTimeOffset][] that has a text representation of `2026-09-30T23:59:59+00:00` | `($)ReceivedBefore` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Max Results][MaxResults Property] | `($)MaxResults`, with value `10` | `($)MaxResults` is a variable of type [Nullable][]&lt;[Int32][]&gt; |
| [Page Bookmark][PageBookmark Property] | `($)NextPageBookmark`, with value `null` | `($)NextPageBookmark` is a variable of type [String][]<br><br>As `($)NextPageBookmark` is `null`, the first page of matching emails is returned. |
| [Next Page Bookmark][NextPageBookmark Property] | `($)NextPageBookmark`, with no value | `($)NextPageBookmark` is a variable that will only be set to a [String][] value when more emails match than [Max Results][MaxResults Property] (`10`). Otherwise it is set to `null`. |
| [Sort Order][SortOrder Property] | `($)SortOrder`, with value `EmailSortOrder.OldestFirst` | `($)SortOrder` is a variable of type [EmailSortOrder][] |
| [Include Body][IncludeBody Property] | `($)IncludeBody`, with value `true` | `($)IncludeBody` is a variable of type [Boolean][] |
| [Body Format][BodyFormat Property] | `($)BodyFormat`, with value `OutlookBodyFormat.Text` | `($)BodyFormat` is a variable of type [OutlookBodyFormat][] |
| [Include Attachment Details][IncludeAttachmentDetails Property] | `($)IncludeAttachmentDetails`, with value `false` | `($)IncludeAttachmentDetails` is a variable of type [Boolean][]<br><br>As `($)IncludeAttachmentDetails` is `false`, the [Attachments][] of each email is empty. [Has Attachments][] is still set. The attachment names are still read so that Attachment Name in `($)Search` can be matched. |
| [Mailbox][Mailbox Property] | `($)Mailbox`, with value `null` | `($)Mailbox` is a variable of type [String][]<br><br>As `($)Mailbox` is `null`, the mailbox of the user in [Object Id][ObjectId Client Credentials] on the credentials is searched. A mailbox is also commonly given as the email address of a user or shared mailbox, such as `orders@contoso.com`. For all the ways a mailbox can be given, see [Mailbox][Mailbox Property]. For an example that accesses a different mailbox, see [Get emails from a shared mailbox][Shared Mailbox Example]. |
| [Credentials][Credentials Property] | `($)Credentials`, with value `{"ClientId": "clientId", "ClientSecret": "encryptedClientSecret", "TenantId": "tenantId", "ObjectId": "objectId"}`<br><br>In this example `($)Credentials` has been set up using the following [Expression][]:<br><br> `new Microsoft365OAuthCredentials(clientId: "clientId", clientSecret: "encryptedClientSecret", tenantId: "tenantId", objectId: "objectId")` | `($)Credentials` is a variable of type [Microsoft365OAuthCredentials][]<br><br>The [ClientSecret][ClientSecret Client Credentials] property in the [Microsoft365OAuthCredentials][] must be encrypted, for more information on how to encrypt the password, see [EncryptedText][]. |
| [Proxy][Proxy Property] | `($)Proxy`, with value `null` | `($)Proxy` is a variable of type [ProxySessionDetails][]<br><br>As `($)Proxy` is `null`, the requests are sent to Microsoft 365 directly. |
| [Emails][Emails Property] | `($)Emails`, with no value | `($)Emails` is a variable that will be set to an [IDictionary][]&lt;[String][], [OutlookEmail][]&gt; value |

#### Result

`($)Emails` is set to 10 or fewer matching emails, oldest first, keyed by their immutable [Id][]. Each [OutlookEmail][] has its [Body][] as plain text. Its [Attachments][] is empty, as `($)IncludeAttachmentDetails` is `false`. For an example that includes the details of the attachments, see [Get emails with their attachment details][Attachment Details Example].

When 10 or fewer emails match, `($)NextPageBookmark` is set to `null`. When more emails match, `($)NextPageBookmark` is set to a bookmark. Running the block again with the same mailbox, mail folder, search, read state and sort order reads the next page. For an example, see [Get emails one page at a time][Paging Example].

***

### Get emails one page at a time

This example reads the emails in `Projects/Invoices` that were received during October 2026 and whose subject contains `invoice`, 25 at a time, newest first. In this example, 40 emails match.

The block is run twice. The first run returns the first page and a bookmark. The second run passes that bookmark back in and returns the next page. In a flow, the block would typically be ran in a loop until `($)NextPageBookmark` is `null`.

#### First Run

The first run starts from the first page, because `($)NextPageBookmark` has no bookmark yet.

##### Properties

| Property | Value | Notes |
|--------------------|---------------------------|------------------------------------------|
| [Mail Folder][MailFolder Property] | `($)MailFolder`, with value `"Projects/Invoices"` | `($)MailFolder` is a variable of type [String][]<br><br>The folder is commonly given as a `/` separated path of folder display names, as it is here. For all the ways a folder can be given, see [Mail Folder][MailFolder Property]. |
| [Search][Search Property] | `($)Search`, with value:<br><br>To: `null`<br>From: `null`<br>Cc: `null`<br>Bcc: `null`<br>Subject: contains `"invoice"`<br>Body: `null`<br>Attachment Name: `null`<br>Comparison Type: `StringComparison.OrdinalIgnoreCase`<br><br>Subject uses `SearchOptions.LiteralText`.<br><br>In this example `($)Search` has been set up using the following [Expression][]:<br><br>`new EmailSearchSettings(`<br>&nbsp;&nbsp;&nbsp;&nbsp;`to: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`from: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`cc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`bcc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`subject: new TextToFindAdvanced(startsWith: null, contains: "invoice", endsWith: null, searchOptions: SearchOptions.LiteralText),`<br>&nbsp;&nbsp;&nbsp;&nbsp;`body: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`attachmentName: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`comparisonType: StringComparison.OrdinalIgnoreCase)` | `($)Search` is a variable of type [EmailSearchSettings][]<br><br>An email is only returned when its subject contains `invoice`, ignoring case.<br><br>The other parts are `null`, so they are not searched. |
| [Read State][ReadState Property] | `($)ReadState`, with value `EmailReadState.All` | `($)ReadState` is a variable of type [EmailReadState][] |
| [Received After][ReceivedAfter Property] | `($)ReceivedAfter`, with value of [DateTimeOffset][] that has a text representation of `2026-10-01T00:00:00+00:00` | `($)ReceivedAfter` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Received Before][ReceivedBefore Property] | `($)ReceivedBefore`, with value of [DateTimeOffset][] that has a text representation of `2026-10-31T23:59:59+00:00` | `($)ReceivedBefore` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Max Results][MaxResults Property] | `($)MaxResults`, with value `25` | `($)MaxResults` is a variable of type [Nullable][]&lt;[Int32][]&gt; |
| [Page Bookmark][PageBookmark Property] | `($)NextPageBookmark`, with value `null` | `($)NextPageBookmark` is a variable of type [String][]<br><br>As `($)NextPageBookmark` is `null`, the first page of matching emails is returned. |
| [Next Page Bookmark][NextPageBookmark Property] | `($)NextPageBookmark`, with no value | `($)NextPageBookmark` is a variable that will be set to a [String][] value, because more emails match than [Max Results][MaxResults Property] (`25`). |
| [Sort Order][SortOrder Property] | `($)SortOrder`, with value `EmailSortOrder.NewestFirst` | `($)SortOrder` is a variable of type [EmailSortOrder][] |
| [Include Body][IncludeBody Property] | `($)IncludeBody`, with value `true` | `($)IncludeBody` is a variable of type [Boolean][] |
| [Body Format][BodyFormat Property] | `($)BodyFormat`, with value `OutlookBodyFormat.Html` | `($)BodyFormat` is a variable of type [OutlookBodyFormat][] |
| [Include Attachment Details][IncludeAttachmentDetails Property] | `($)IncludeAttachmentDetails`, with value `false` | `($)IncludeAttachmentDetails` is a variable of type [Boolean][]<br><br>As `($)IncludeAttachmentDetails` is `false`, the [Attachments][] of each email is empty. [Has Attachments][] is still set. |
| [Mailbox][Mailbox Property] | `($)Mailbox`, with value `null` | `($)Mailbox` is a variable of type [String][]<br><br>As `($)Mailbox` is `null`, the mailbox of the user in [Object Id][ObjectId Client Credentials] on the credentials is searched. A mailbox is also commonly given as the email address of a user or shared mailbox, such as `orders@contoso.com`. For all the ways a mailbox can be given, see [Mailbox][Mailbox Property]. For an example that accesses a different mailbox, see [Get emails from a shared mailbox][Shared Mailbox Example]. |
| [Credentials][Credentials Property] | `($)Credentials`, with value `{"ClientId": "clientId", "ClientSecret": "encryptedClientSecret", "TenantId": "tenantId", "ObjectId": "objectId"}`<br><br>In this example `($)Credentials` has been set up using the following [Expression][]:<br><br> `new Microsoft365OAuthCredentials(clientId: "clientId", clientSecret: "encryptedClientSecret", tenantId: "tenantId", objectId: "objectId")` | `($)Credentials` is a variable of type [Microsoft365OAuthCredentials][]<br><br>The [ClientSecret][ClientSecret Client Credentials] property in the [Microsoft365OAuthCredentials][] must be encrypted, for more information on how to encrypt the password, see [EncryptedText][]. |
| [Proxy][Proxy Property] | `($)Proxy`, with value `null` | `($)Proxy` is a variable of type [ProxySessionDetails][]<br><br>As `($)Proxy` is `null`, the requests are sent to Microsoft 365 directly. |
| [Emails][Emails Property] | `($)Emails`, with no value | `($)Emails` is a variable that will be set to an [IDictionary][]&lt;[String][], [OutlookEmail][]&gt; value |

##### Result

`($)Emails` is set to the 25 newest matching emails, keyed by their immutable [Id][]. Each [OutlookEmail][] has its [Body][] as HTML.

As 40 emails match, which is more than [Max Results][MaxResults Property] (`25`), `($)NextPageBookmark` is set to a bookmark for the next page, such as `"eyJ0IjoiMjAyNi0xMC0xOFQwOTo0MjoxNyswMDowMCIsInMiOjAsImkiOlsiS1hJemV6TTZMVEQzIl0sImYiOiI0MVduOU1BTUJmb3o2Y3hrTDd5b0dnPT0ifQ=="`.

#### Second Run

The block is run again with the same properties. `($)NextPageBookmark` now holds the bookmark returned by the first run, so the block carries on from where the first page ended.

Before the second run, the emails in `($)Emails` should be processed or copied to a different variable as the next run will overwrite `($)Emails`.

##### Properties

| Property | Value | Notes |
|--------------------|---------------------------|------------------------------------------|
| [Mail Folder][MailFolder Property] | `($)MailFolder`, with value `"Projects/Invoices"` | `($)MailFolder` is a variable of type [String][]<br><br>The folder is commonly given as a `/` separated path of folder display names, as it is here. For all the ways a folder can be given, see [Mail Folder][MailFolder Property]. |
| [Search][Search Property] | `($)Search`, with value:<br><br>To: `null`<br>From: `null`<br>Cc: `null`<br>Bcc: `null`<br>Subject: contains `"invoice"`<br>Body: `null`<br>Attachment Name: `null`<br>Comparison Type: `StringComparison.OrdinalIgnoreCase`<br><br>Subject uses `SearchOptions.LiteralText`.<br><br>In this example `($)Search` has been set up using the following [Expression][]:<br><br>`new EmailSearchSettings(`<br>&nbsp;&nbsp;&nbsp;&nbsp;`to: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`from: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`cc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`bcc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`subject: new TextToFindAdvanced(startsWith: null, contains: "invoice", endsWith: null, searchOptions: SearchOptions.LiteralText),`<br>&nbsp;&nbsp;&nbsp;&nbsp;`body: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`attachmentName: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`comparisonType: StringComparison.OrdinalIgnoreCase)` | `($)Search` is a variable of type [EmailSearchSettings][]<br><br>An email is only returned when its subject contains `invoice`, ignoring case.<br><br>The other parts are `null`, so they are not searched. |
| [Read State][ReadState Property] | `($)ReadState`, with value `EmailReadState.All` | `($)ReadState` is a variable of type [EmailReadState][] |
| [Received After][ReceivedAfter Property] | `($)ReceivedAfter`, with value of [DateTimeOffset][] that has a text representation of `2026-10-01T00:00:00+00:00` | `($)ReceivedAfter` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Received Before][ReceivedBefore Property] | `($)ReceivedBefore`, with value of [DateTimeOffset][] that has a text representation of `2026-10-31T23:59:59+00:00` | `($)ReceivedBefore` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Max Results][MaxResults Property] | `($)MaxResults`, with value `25` | `($)MaxResults` is a variable of type [Nullable][]&lt;[Int32][]&gt; |
| [Page Bookmark][PageBookmark Property] | `($)NextPageBookmark`, with value `"eyJ0IjoiMjAyNi0xMC0xOFQwOTo0MjoxNyswMDowMCIsInMiOjAsImkiOlsiS1hJemV6TTZMVEQzIl0sImYiOiI0MVduOU1BTUJmb3o2Y3hrTDd5b0dnPT0ifQ=="` | `($)NextPageBookmark` is a variable of type [String][]<br><br>`($)NextPageBookmark` holds the bookmark returned by the first run, so the block carries on from the last email on the first page. The bookmark must be passed back as it was returned.<br><br>A bookmark can only be used with the same [Mailbox][Mailbox Property], [Mail Folder][MailFolder Property], [Search][Search Property], [Read State][ReadState Property] and [Sort Order][SortOrder Property] it was returned for. |
| [Next Page Bookmark][NextPageBookmark Property] | `($)NextPageBookmark`, with value `"eyJ0IjoiMjAyNi0xMC0xOFQwOTo0MjoxNyswMDowMCIsInMiOjAsImkiOlsiS1hJemV6TTZMVEQzIl0sImYiOiI0MVduOU1BTUJmb3o2Y3hrTDd5b0dnPT0ifQ=="` | `($)NextPageBookmark` is an output variable that will be set to `null`, because only 15 matching emails are left, which is fewer than [Max Results][MaxResults Property] (`25`). |
| [Sort Order][SortOrder Property] | `($)SortOrder`, with value `EmailSortOrder.NewestFirst` | `($)SortOrder` is a variable of type [EmailSortOrder][] |
| [Include Body][IncludeBody Property] | `($)IncludeBody`, with value `true` | `($)IncludeBody` is a variable of type [Boolean][] |
| [Body Format][BodyFormat Property] | `($)BodyFormat`, with value `OutlookBodyFormat.Html` | `($)BodyFormat` is a variable of type [OutlookBodyFormat][] |
| [Include Attachment Details][IncludeAttachmentDetails Property] | `($)IncludeAttachmentDetails`, with value `false` | `($)IncludeAttachmentDetails` is a variable of type [Boolean][]<br><br>As `($)IncludeAttachmentDetails` is `false`, the [Attachments][] of each email is empty. [Has Attachments][] is still set. |
| [Mailbox][Mailbox Property] | `($)Mailbox`, with value `null` | `($)Mailbox` is a variable of type [String][]<br><br>As `($)Mailbox` is `null`, the mailbox of the user in [Object Id][ObjectId Client Credentials] on the credentials is searched. A mailbox is also commonly given as the email address of a user or shared mailbox, such as `orders@contoso.com`. For all the ways a mailbox can be given, see [Mailbox][Mailbox Property]. For an example that accesses a different mailbox, see [Get emails from a shared mailbox][Shared Mailbox Example]. |
| [Credentials][Credentials Property] | `($)Credentials`, with value `{"ClientId": "clientId", "ClientSecret": "encryptedClientSecret", "TenantId": "tenantId", "ObjectId": "objectId"}`<br><br>In this example `($)Credentials` has been set up using the following [Expression][]:<br><br> `new Microsoft365OAuthCredentials(clientId: "clientId", clientSecret: "encryptedClientSecret", tenantId: "tenantId", objectId: "objectId")` | `($)Credentials` is a variable of type [Microsoft365OAuthCredentials][]<br><br>The [ClientSecret][ClientSecret Client Credentials] property in the [Microsoft365OAuthCredentials][] must be encrypted, for more information on how to encrypt the password, see [EncryptedText][]. |
| [Proxy][Proxy Property] | `($)Proxy`, with value `null` | `($)Proxy` is a variable of type [ProxySessionDetails][]<br><br>As `($)Proxy` is `null`, the requests are sent to Microsoft 365 directly. |
| [Emails][Emails Property] | `($)Emails`, with value of the 25 emails returned by the first run | `($)Emails` is a variable that will be set to an [IDictionary][]&lt;[String][], [OutlookEmail][]&gt; value, replacing the emails returned by the first run |

##### Result

`($)Emails` is set to the remaining 15 matching emails, newest first, replacing the 25 emails returned by the first run.

As fewer than [Max Results][MaxResults Property] (`25`) matching emails were left, `($)NextPageBookmark` is set to `null`, so there are no more pages.

***

### Get emails with their attachment details

This example reads the emails in `Inbox` that were sent by a `fabrikam.com` address during November 2026, newest first. Each email includes the details of its attachments, but not its body. In this example, 2 emails match.

#### Properties

| Property | Value | Notes |
|--------------------|---------------------------|------------------------------------------|
| [Mail Folder][MailFolder Property] | `($)MailFolder`, with value `"Inbox"` | `($)MailFolder` is a variable of type [String][]<br><br>`Inbox` is a well-known folder name. A folder is also commonly given as a `/` separated path of folder display names, such as `Projects/Invoices`. For all the ways a folder can be given, see [Mail Folder][MailFolder Property]. |
| [Search][Search Property] | `($)Search`, with value:<br><br>To: `null`<br>From: ends with `"@fabrikam.com"`<br>Cc: `null`<br>Bcc: `null`<br>Subject: `null`<br>Body: `null`<br>Attachment Name: `null`<br>Comparison Type: `StringComparison.OrdinalIgnoreCase`<br><br>From uses `SearchOptions.LiteralText`.<br><br>In this example `($)Search` has been set up using the following [Expression][]:<br><br>`new EmailSearchSettings(`<br>&nbsp;&nbsp;&nbsp;&nbsp;`to: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`from: new TextToFindAdvanced(startsWith: null, contains: null, endsWith: "@fabrikam.com", searchOptions: SearchOptions.LiteralText),`<br>&nbsp;&nbsp;&nbsp;&nbsp;`cc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`bcc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`subject: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`body: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`attachmentName: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`comparisonType: StringComparison.OrdinalIgnoreCase)` | `($)Search` is a variable of type [EmailSearchSettings][]<br><br>An email is only returned when its sender's address or display name ends with `@fabrikam.com`, ignoring case.<br><br>The other parts are `null`, so they are not searched. |
| [Read State][ReadState Property] | `($)ReadState`, with value `EmailReadState.All` | `($)ReadState` is a variable of type [EmailReadState][] |
| [Received After][ReceivedAfter Property] | `($)ReceivedAfter`, with value of [DateTimeOffset][] that has a text representation of `2026-11-01T00:00:00+00:00` | `($)ReceivedAfter` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Received Before][ReceivedBefore Property] | `($)ReceivedBefore`, with value of [DateTimeOffset][] that has a text representation of `2026-11-30T23:59:59+00:00` | `($)ReceivedBefore` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Max Results][MaxResults Property] | `($)MaxResults`, with value `10` | `($)MaxResults` is a variable of type [Nullable][]&lt;[Int32][]&gt; |
| [Page Bookmark][PageBookmark Property] | `($)NextPageBookmark`, with value `null` | `($)NextPageBookmark` is a variable of type [String][]<br><br>As `($)NextPageBookmark` is `null`, the first page of matching emails is returned. |
| [Next Page Bookmark][NextPageBookmark Property] | `($)NextPageBookmark`, with no value | `($)NextPageBookmark` is a variable that will be set to `null`, because only 2 emails match, which is fewer than [Max Results][MaxResults Property] (`10`). |
| [Sort Order][SortOrder Property] | `($)SortOrder`, with value `EmailSortOrder.NewestFirst` | `($)SortOrder` is a variable of type [EmailSortOrder][] |
| [Include Body][IncludeBody Property] | `($)IncludeBody`, with value `false` | `($)IncludeBody` is a variable of type [Boolean][]<br><br>As `($)IncludeBody` is `false`, the [Body][] and [Body Format][OutlookEmail Body Format] of each email are `null`. |
| [Body Format][BodyFormat Property] | `($)BodyFormat`, with value `OutlookBodyFormat.AsStored` | `($)BodyFormat` is a variable of type [OutlookBodyFormat][]<br><br>As `($)IncludeBody` is `false` and `($)Search` does not match on the body, the body is not read, so `($)BodyFormat` is not used. |
| [Include Attachment Details][IncludeAttachmentDetails Property] | `($)IncludeAttachmentDetails`, with value `true` | `($)IncludeAttachmentDetails` is a variable of type [Boolean][]<br><br>As `($)IncludeAttachmentDetails` is `true`, the [Attachments][] of each email are set to the details of its attachments. |
| [Mailbox][Mailbox Property] | `($)Mailbox`, with value `null` | `($)Mailbox` is a variable of type [String][]<br><br>As `($)Mailbox` is `null`, the mailbox of the user in [Object Id][ObjectId Client Credentials] on the credentials is searched. A mailbox is also commonly given as the email address of a user or shared mailbox, such as `orders@contoso.com`. For all the ways a mailbox can be given, see [Mailbox][Mailbox Property]. For an example that accesses a different mailbox, see [Get emails from a shared mailbox][Shared Mailbox Example]. |
| [Credentials][Credentials Property] | `($)Credentials`, with value `{"ClientId": "clientId", "ClientSecret": "encryptedClientSecret", "TenantId": "tenantId", "ObjectId": "objectId"}`<br><br>In this example `($)Credentials` has been set up using the following [Expression][]:<br><br> `new Microsoft365OAuthCredentials(clientId: "clientId", clientSecret: "encryptedClientSecret", tenantId: "tenantId", objectId: "objectId")` | `($)Credentials` is a variable of type [Microsoft365OAuthCredentials][]<br><br>The [ClientSecret][ClientSecret Client Credentials] property in the [Microsoft365OAuthCredentials][] must be encrypted, for more information on how to encrypt the password, see [EncryptedText][]. |
| [Proxy][Proxy Property] | `($)Proxy`, with value `null` | `($)Proxy` is a variable of type [ProxySessionDetails][]<br><br>As `($)Proxy` is `null`, the requests are sent to Microsoft 365 directly. |
| [Emails][Emails Property] | `($)Emails`, with no value | `($)Emails` is a variable that will be set to an [IDictionary][]&lt;[String][], [OutlookEmail][]&gt; value |

#### Result

`($)Emails` is set to the following, newest first. Each key is the immutable [Id][] of the email:

```json
{
  "AAMkAGEmail1": {
    "Id": "AAMkAGEmail1",
    "From": {"Name": "Fabrikam Billing", "Address": "billing@fabrikam.com"},
    "To": [{"Name": "Accounts", "Address": "accounts@contoso.com"}],
    "Cc": [],
    "Bcc": [],
    "Subject": "Invoice INV-004213",
    "BodyFormat": null,
    "Body": null,
    "Importance": "EmailMessagePriority.Normal",
    "ReceivedDateTime": "2026-11-17T09:15:42+00:00",
    "IsRead": false,
    "HasAttachments": true,
    "Attachments": [
      {
        "Id": "AAMkAGAttachment1",
        "Name": "invoice.pdf",
        "ContentType": "application/pdf",
        "Size": 48213,
        "IsInline": false,
        "AttachmentType": "OutlookAttachmentType.File",
        "IsDownloadable": true
      },
      {
        "Id": "AAMkAGAttachment2",
        "Name": "receipt.pdf",
        "ContentType": "application/pdf",
        "Size": 20517,
        "IsInline": false,
        "AttachmentType": "OutlookAttachmentType.File",
        "IsDownloadable": true
      },
      {
        "Id": "AAMkAGAttachment4",
        "Name": "logo.png",
        "ContentType": "image/png",
        "Size": 7342,
        "IsInline": true,
        "AttachmentType": "OutlookAttachmentType.File",
        "IsDownloadable": true
      }
    ]
  },
  "AAMkAGEmail2": {
    "Id": "AAMkAGEmail2",
    "From": {"Name": "Fabrikam Accounts", "Address": "accounts@fabrikam.com"},
    "To": [{"Name": "Accounts", "Address": "accounts@contoso.com"}],
    "Cc": [],
    "Bcc": [],
    "Subject": "Quarterly review meeting",
    "BodyFormat": null,
    "Body": null,
    "Importance": "EmailMessagePriority.Normal",
    "ReceivedDateTime": "2026-11-16T14:03:10+00:00",
    "IsRead": true,
    "HasAttachments": true,
    "Attachments": [
      {
        "Id": "AAMkAGAttachment3",
        "Name": "agenda",
        "ContentType": null,
        "Size": 15872,
        "IsInline": false,
        "AttachmentType": "OutlookAttachmentType.Item",
        "IsDownloadable": true
      }
    ]
  }
}
```

The attachments on these emails are:

- `invoice.pdf` and `receipt.pdf` are [File][] attachments.
- `logo.png` is a [File][] attachment that is inline, as it is an image shown in the body of the email.
- `agenda` is an [Item][] attachment, an attached event. It has no extension and no content type of its own.

The [Body][] and [Body Format][OutlookEmail Body Format] of each email are `null`, as `($)IncludeBody` is `false`.

As only 2 emails match, which is fewer than [Max Results][MaxResults Property] (`10`), `($)NextPageBookmark` is set to `null`.

The [Id][] of each email and the [Id][Attachment Id] of each attachment can be used to download the attachments with [Download Attachment Using Microsoft 365][] or [Download Attachments Using Microsoft 365][].

***

### Get emails from a shared mailbox

This example reads up to 10 unread emails in the `Inbox` of the shared mailbox `orders@contoso.com` that were received during November 2026 and whose subject contains `order`, newest first. Each email includes its body as plain text.

#### Properties

| Property | Value | Notes |
|--------------------|---------------------------|------------------------------------------|
| [Mail Folder][MailFolder Property] | `($)MailFolder`, with value `"Inbox"` | `($)MailFolder` is a variable of type [String][]<br><br>`Inbox` is a well-known folder name. A folder is also commonly given as a `/` separated path of folder display names, such as `Projects/Invoices`. For all the ways a folder can be given, see [Mail Folder][MailFolder Property]. |
| [Search][Search Property] | `($)Search`, with value:<br><br>To: `null`<br>From: `null`<br>Cc: `null`<br>Bcc: `null`<br>Subject: contains `"order"`<br>Body: `null`<br>Attachment Name: `null`<br>Comparison Type: `StringComparison.OrdinalIgnoreCase`<br><br>Subject uses `SearchOptions.LiteralText`.<br><br>In this example `($)Search` has been set up using the following [Expression][]:<br><br>`new EmailSearchSettings(`<br>&nbsp;&nbsp;&nbsp;&nbsp;`to: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`from: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`cc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`bcc: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`subject: new TextToFindAdvanced(startsWith: null, contains: "order", endsWith: null, searchOptions: SearchOptions.LiteralText),`<br>&nbsp;&nbsp;&nbsp;&nbsp;`body: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`attachmentName: null,`<br>&nbsp;&nbsp;&nbsp;&nbsp;`comparisonType: StringComparison.OrdinalIgnoreCase)` | `($)Search` is a variable of type [EmailSearchSettings][]<br><br>An email is only returned when its subject contains `order`, ignoring case.<br><br>The other parts are `null`, so they are not searched. |
| [Read State][ReadState Property] | `($)ReadState`, with value `EmailReadState.Unread` | `($)ReadState` is a variable of type [EmailReadState][] |
| [Received After][ReceivedAfter Property] | `($)ReceivedAfter`, with value of [DateTimeOffset][] that has a text representation of `2026-11-01T00:00:00+00:00` | `($)ReceivedAfter` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Received Before][ReceivedBefore Property] | `($)ReceivedBefore`, with value of [DateTimeOffset][] that has a text representation of `2026-11-30T23:59:59+00:00` | `($)ReceivedBefore` is a variable of type [Nullable][]&lt;[DateTimeOffset][]&gt; |
| [Max Results][MaxResults Property] | `($)MaxResults`, with value `10` | `($)MaxResults` is a variable of type [Nullable][]&lt;[Int32][]&gt; |
| [Page Bookmark][PageBookmark Property] | `($)NextPageBookmark`, with value `null` | `($)NextPageBookmark` is a variable of type [String][]<br><br>As `($)NextPageBookmark` is `null`, the first page of matching emails is returned. |
| [Next Page Bookmark][NextPageBookmark Property] | `($)NextPageBookmark`, with no value | `($)NextPageBookmark` is a variable that will only be set to a [String][] value when more emails match than [Max Results][MaxResults Property] (`10`). Otherwise it is set to `null`. |
| [Sort Order][SortOrder Property] | `($)SortOrder`, with value `EmailSortOrder.NewestFirst` | `($)SortOrder` is a variable of type [EmailSortOrder][] |
| [Include Body][IncludeBody Property] | `($)IncludeBody`, with value `true` | `($)IncludeBody` is a variable of type [Boolean][] |
| [Body Format][BodyFormat Property] | `($)BodyFormat`, with value `OutlookBodyFormat.Text` | `($)BodyFormat` is a variable of type [OutlookBodyFormat][] |
| [Include Attachment Details][IncludeAttachmentDetails Property] | `($)IncludeAttachmentDetails`, with value `false` | `($)IncludeAttachmentDetails` is a variable of type [Boolean][]<br><br>As `($)IncludeAttachmentDetails` is `false`, the [Attachments][] of each email is empty. [Has Attachments][] is still set. |
| [Mailbox][Mailbox Property] | `($)Mailbox`, with value `"orders@contoso.com"` | `($)Mailbox` is a variable of type [String][]<br><br>As `($)Mailbox` is set, the shared mailbox `orders@contoso.com` is searched, rather than the mailbox of the user in [Object Id][ObjectId Client Credentials] on the credentials. The mailbox is commonly given as the email address of a user or shared mailbox, as it is here. For all the ways a mailbox can be given, see [Mailbox][Mailbox Property].<br><br>The client application in the credentials must have rights to read mail in this mailbox. |
| [Credentials][Credentials Property] | `($)Credentials`, with value `{"ClientId": "clientId", "ClientSecret": "encryptedClientSecret", "TenantId": "tenantId", "ObjectId": "objectId"}`<br><br>In this example `($)Credentials` has been set up using the following [Expression][]:<br><br> `new Microsoft365OAuthCredentials(clientId: "clientId", clientSecret: "encryptedClientSecret", tenantId: "tenantId", objectId: "objectId")` | `($)Credentials` is a variable of type [Microsoft365OAuthCredentials][]<br><br>The [ClientSecret][ClientSecret Client Credentials] property in the [Microsoft365OAuthCredentials][] must be encrypted, for more information on how to encrypt the password, see [EncryptedText][]. |
| [Proxy][Proxy Property] | `($)Proxy`, with value `null` | `($)Proxy` is a variable of type [ProxySessionDetails][]<br><br>As `($)Proxy` is `null`, the requests are sent to Microsoft 365 directly. |
| [Emails][Emails Property] | `($)Emails`, with no value | `($)Emails` is a variable that will be set to an [IDictionary][]&lt;[String][], [OutlookEmail][]&gt; value |

#### Result

`($)Emails` is set to 10 or fewer matching emails from the `Inbox` of `orders@contoso.com`, newest first, keyed by their immutable [Id][]. Each [OutlookEmail][] has its [Body][] as plain text.

When 10 or fewer emails match, `($)NextPageBookmark` is set to `null`. When more emails match, `($)NextPageBookmark` is set to a bookmark. A bookmark returned for this mailbox can only be used to read the next page of this mailbox.

To act on these emails with the [Delete Email Using Microsoft 365][], [Move Email Using Microsoft 365][], [Update Email Using Microsoft 365][] or [Download Attachment Using Microsoft 365][] blocks, set the Mailbox property of those blocks to the same shared mailbox.

***

## Properties

### Mail Folder

The mail folder to get the emails from.

An empty or `null` value reads `Inbox`.

The folder can be:

- A well-known folder name: `archive`, `clutter`, `conflicts`, `conversationhistory`, `deleteditems`, `drafts`, `inbox`, `junkemail`, `localfailures`, `msgfolderroot`, `outbox`, `recoverableitemsdeletions`, `scheduled`, `searchfolders`, `sentitems`, `serverfailures`, `syncissues`. These names are case-insensitive.
- A display name, or a `/` separated path of display names, such as `Projects/Invoices`. Each segment is the display name of a folder under the previous one.
- A folder id. A segment is used as an id when no folder has that display name and the segment is at least 40 characters, made up of letters, digits, `-`, `_` and `=`. Microsoft 365 supports folder ids, but no Microsoft 365 Outlook block currently outputs one. This may change in future releases.

| | |
|----------|----------|
| Data Type | [String][] |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Literal][] |
| Default Value | [String][] with value `"Inbox"` |

### Search

The per-part search applied to each email. See [EmailSearchSettings][].

A `null` search, or a search whose parts are all null or empty, matches every email that passes the other filters. An email matches when every specified part satisfies its query.

| | |
|----------|----------|
| Data Type | [EmailSearchSettings][] |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Literal][] |
| Default Value | [EmailSearchSettings][] with value shown below: |

```json
{
  "To": {
    "StartsWith": "",
    "Contains": "",
    "EndsWith": "",
    "SearchOptions": "SearchOptions.LiteralText"
  },
  "From": {
    "StartsWith": "",
    "Contains": "",
    "EndsWith": "",
    "SearchOptions": "SearchOptions.LiteralText"
  },
  "Cc": {
    "StartsWith": "",
    "Contains": "",
    "EndsWith": "",
    "SearchOptions": "SearchOptions.LiteralText"
  },
  "Bcc": {
    "StartsWith": "",
    "Contains": "",
    "EndsWith": "",
    "SearchOptions": "SearchOptions.LiteralText"
  },
  "Subject": {
    "StartsWith": "",
    "Contains": "",
    "EndsWith": "",
    "SearchOptions": "SearchOptions.LiteralText"
  },
  "Body": {
    "StartsWith": "",
    "Contains": "",
    "EndsWith": "",
    "SearchOptions": "SearchOptions.LiteralText"
  },
  "AttachmentName": {
    "StartsWith": "",
    "Contains": "",
    "EndsWith": "",
    "SearchOptions": "SearchOptions.LiteralText"
  },
  "ComparisonType": "StringComparison.Ordinal"
}
```

### Read State

Filters the emails by their read state. See [EmailReadState][].

| | |
|----------|----------|
| Data Type | [EmailReadState][] |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Literal][] |
| Default Value | `All` |

### Received After

Only emails received on or after this date and time are returned. `null` applies no lower bound.

| | |
|----------|----------|
| Data Type | [Nullable][]&lt;[DateTimeOffset][]&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Expression][] |
| Default Value | No value (defaults to `null`) |

### Received Before

Only emails received on or before this date and time are returned. `null` applies no upper bound. The same instant as [Received After][ReceivedAfter Property] is a valid range.

| | |
|----------|----------|
| Data Type | [Nullable][]&lt;[DateTimeOffset][]&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Expression][] |
| Default Value | No value (defaults to `null`) |

### Max Results

The maximum number of matching emails to return per page. Defaults to `50`. `null` returns every match in one page. A value, when set, must be greater than zero.

| | |
|----------|----------|
| Data Type | [Nullable][]&lt;[Int32][]&gt; |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Expression][] |
| Default Value | `50` |

### Page Bookmark

A bookmark returned as the [Next Page Bookmark][NextPageBookmark Property] of a previous call, used to retrieve the next page of results. The default variable is [Next Page Bookmark][NextPageBookmark Property]. `null` or `""` starts from the first page.

A bookmark can only be used with the mailbox, mail folder, search, read state and sort order it was returned for. Page size, whether the body and attachment details are included, body format, the received date range, credentials and proxy can change between pages.

| | |
|----------|----------|
| Data Type | [String][] |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Variable][] |
| Default Value | `($)NextPageBookmark` with no value |

### Next Page Bookmark

A bookmark that can be passed as [Page Bookmark][PageBookmark Property] on a subsequent call to retrieve the next page of results. `null` when this page holds the last matching emails.

| | |
|----------|----------|
| Data Type | [String][] |
| Property Type | [Output][] |
| Is [Advanced][] | `true` |
| Default Editor | [Variable][] |
| Default Value | `($)NextPageBookmark` with no value |

### Sort Order

The order in which the emails are returned. See [EmailSortOrder][].

| | |
|----------|----------|
| Data Type | [EmailSortOrder][] |
| Property Type | [Input][] |
| Is [Advanced][] | `false` |
| Default Editor | [Literal][] |
| Default Value | `NewestFirst` |

### Include Body

`true` populates [Body][] and [Body Format][OutlookEmail Body Format] on each email. `false` leaves the body `null`. The body is still read when [Search][Search Property] matches on it, so the search can be applied, and is only copied onto the email when this property is `true`.

| | |
|----------|----------|
| Data Type | [Boolean][] |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Literal][] |
| Default Value | [Boolean][] with value `true` |

### Body Format

The format the body of each email is requested in. See [OutlookBodyFormat][]. Used when the body is read, either because [Include Body][IncludeBody Property] is `true` or because the search matches on the body.

| | |
|----------|----------|
| Data Type | [OutlookBodyFormat][] |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Literal][] |
| Default Value | `AsStored` |

### Include Attachment Details

`true` populates [Attachments][] on each email with [OutlookAttachment][] metadata. `false` leaves that list empty. [Has Attachments][] is set either way. Attachment content is not included; use [Download Attachment Using Microsoft 365][] to save it.

| | |
|----------|----------|
| Data Type | [Boolean][] |
| Property Type | [Input][] |
| Is [Advanced][] | `true` |
| Default Editor | [Literal][] |
| Default Value | [Boolean][] with value `true` |

### Mailbox

The mailbox to search. An empty or `null` value searches the mailbox of the user in [Object Id][ObjectId Client Credentials] on the credentials.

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

### Emails

The emails that match the mail folder, search and filters, keyed by their immutable id.

| | |
|----------|----------|
| Data Type | [IDictionary][]&lt;[String][], [OutlookEmail][]&gt; |
| Property Type | [Output][] |
| Is [Advanced][] | `false` |
| Default Editor | [Variable][] |
| Default Value | `($)Emails` with no value |

## Exceptions

The exceptions thrown by the block can be found below:

| Name | Description |
|--------------------------------------|-------------|
| [ArgumentException][] | Thrown when [Read State][ReadState Property] is not one of the [EmailReadState][] values (e.g. `(EmailReadState)99`). |
| | Thrown when [Sort Order][SortOrder Property] is not one of the [EmailSortOrder][] values (e.g. `(EmailSortOrder)99`). |
| | Thrown when [Body Format][BodyFormat Property] is not one of the [OutlookBodyFormat][] values (e.g. `(OutlookBodyFormat)99`). |
| | Thrown when [Comparison Type][] on [Search][Search Property] is not a [StringComparison][] value (e.g. `(StringComparison)99`). |
| | Thrown when a query's [Search Options][] on [Search][Search Property] is not a [SearchOptions][] value (e.g. `(SearchOptions)99`). |
| | Thrown when [Proxy][Proxy Property] is set and its type is not a named [ProxyType][] value (e.g. `(ProxyType)99`). |
| | Thrown when [Max Results][MaxResults Property] is set and is less than `1`. |
| | Thrown when [Received After][ReceivedAfter Property] is later than [Received Before][ReceivedBefore Property]. |
| | Thrown when [Mail Folder][MailFolder Property] names a folder that does not exist. |
| | Thrown when [Page Bookmark][PageBookmark Property] was not returned by this block. |
| | Thrown when [Page Bookmark][PageBookmark Property] was returned for a different mailbox, mail folder, search, read state or sort order. |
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
| [ODataError][] | Thrown when [Mail Folder][MailFolder Property] is a well-known folder name or a folder id that does not exist. |
| | Thrown when [Mailbox][Mailbox Property] does not exist. |
| | Thrown when an invalid [Object Id][ObjectId Client Credentials] is provided within [Microsoft365OAuthCredentials][]. |
| | Thrown when an invalid [Object Id][ObjectId Certificate Credentials] is provided within [Microsoft365OAuthCertificateCredentials][]. |
| | Thrown when the client application does not have rights to read mail on behalf of the user in the credentials, or in [Mailbox][Mailbox Property]. |
| [PropertyEmptyException][] | Thrown when the [Client Id][ClientId Client Credentials] within [Microsoft365OAuthCredentials][] is empty (i.e. `""`). |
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
| [PropertyNullException][] | Thrown when [Credentials][Credentials Property] is `null`. |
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
| [RegexMatchTimeoutException][] | Thrown when matching a part of [Search][Search Property] against an email takes longer than `30` seconds. |
| [RegexParsingFailedException][] | Thrown when a part of [Search][Search Property] has [Search Options][] of `Regex` and its [Starts With][] is not a valid regular expression (e.g. `(`). |
| | Thrown when a part of [Search][Search Property] has [Search Options][] of `Regex` and its [Contains][] is not a valid regular expression (e.g. `(`). |
| | Thrown when a part of [Search][Search Property] has [Search Options][] of `Regex` and its [Ends With][] is not a valid regular expression (e.g. `(`). |

## Remarks

### Paging

[Max Results][MaxResults Property] is the number of matching emails on one page, not the number of emails read from Microsoft 365 in one request. The block keeps reading until the page is full or the folder runs out of candidates. Pass [Next Page Bookmark][NextPageBookmark Property] back in as [Page Bookmark][PageBookmark Property] to continue. The folder is resolved again on every page, so a bookmark cannot choose a different folder. For an example, see [Get emails one page at a time][Paging Example].

### Known Limitations

- A Bcc search only matches in a folder that still holds the Bcc, such as Sent Items or Drafts. In a folder of received mail, a Bcc query matches nothing.
- A [Mail Folder][MailFolder Property] can be given as a folder id, which Microsoft 365 supports, but no Microsoft 365 Outlook block currently outputs a folder id. This may change in future releases.

[MailFolder Property]: {{< ref "#mail-folder" >}}
[Search Property]: {{< ref "#search" >}}
[ReadState Property]: {{< ref "#read-state" >}}
[ReceivedAfter Property]: {{< ref "#received-after" >}}
[ReceivedBefore Property]: {{< ref "#received-before" >}}
[MaxResults Property]: {{< ref "#max-results" >}}
[PageBookmark Property]: {{< ref "#page-bookmark" >}}
[NextPageBookmark Property]: {{< ref "#next-page-bookmark" >}}
[SortOrder Property]: {{< ref "#sort-order" >}}
[IncludeBody Property]: {{< ref "#include-body" >}}
[BodyFormat Property]: {{< ref "#body-format" >}}
[IncludeAttachmentDetails Property]: {{< ref "#include-attachment-details" >}}
[Mailbox Property]: {{< ref "#mailbox" >}}
[Credentials Property]: {{< ref "#credentials" >}}
[Proxy Property]: {{< ref "#proxy" >}}
[Emails Property]: {{< ref "#emails" >}}
[Paging Example]: {{< ref "#get-emails-one-page-at-a-time" >}}
[Attachment Details Example]: {{< ref "#get-emails-with-their-attachment-details" >}}
[Shared Mailbox Example]: {{< ref "#get-emails-from-a-shared-mailbox" >}}

[Input]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.WhatIsABlockProperty.Input" >}}
[Output]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.WhatIsABlockProperty.Output" >}}
[Advanced]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.AdvancedProperties.MainDoc" >}}
[Variable]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.VariableEditor.MainDoc" >}}
[Literal]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.LiteralEditor.MainDoc" >}}
[Expression]: {{< url path="Cortex.Reference.Concepts.Fundamentals.Blocks.BlockProperties.PropertyEditors.ExpressionEditor.MainDoc" >}}
[EncryptedText]: {{< url path="Cortex.Reference.DataTypes.Text.EncryptedText.MainDoc" >}}

[String]: {{< url path="Cortex.Reference.DataTypes.Text.String.MainDoc" >}}
[Boolean]: {{< url path="Cortex.Reference.DataTypes.ConditionalLogic.Boolean.MainDoc" >}}
[Int32]: {{< url path="Cortex.Reference.DataTypes.Numbers.Int32.MainDoc" >}}
[Nullable]: {{< url path="Cortex.Reference.DataTypes.Other.Nullable.MainDoc" >}}
[DateTimeOffset]: {{< url path="Cortex.Reference.DataTypes.DateAndTime.DateTimeOffset.MainDoc" >}}
[IDictionary]: {{< url path="Cortex.Reference.DataTypes.Collections.IDictionary.MainDoc" >}}
[StringComparison]: {{< url path="Cortex.Reference.DataTypes.Text.StringComparison.MainDoc" >}}
[SearchOptions]: {{< url path="Cortex.Reference.DataTypes.Text.SearchOptions.MainDoc" >}}
[Search Options]: {{< url path="Cortex.Reference.DataTypes.Text.TextToFindAdvanced.SearchOptions" >}}

[OutlookEmail]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.MainDoc" >}}
[Id]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.Id" >}}
[Body]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.Body" >}}
[OutlookEmail Body Format]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.BodyFormat" >}}
[Has Attachments]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.HasAttachments" >}}
[Attachments]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookEmail.Attachments" >}}
[OutlookAttachment]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachment.MainDoc" >}}
[Attachment Id]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachment.Id" >}}
[File]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachmentType.File" >}}
[Item]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookAttachmentType.Item" >}}
[EmailSearchSettings]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.EmailSearchSettings.MainDoc" >}}
[Comparison Type]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.EmailSearchSettings.ComparisonType" >}}
[EmailReadState]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.EmailReadState.MainDoc" >}}
[EmailSortOrder]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.EmailSortOrder.MainDoc" >}}
[OutlookBodyFormat]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.OutlookBodyFormat.MainDoc" >}}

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
[ClientId Client Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCredentials.ClientId" >}}
[ClientSecret Client Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCredentials.ClientSecret" >}}
[TenantId Client Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCredentials.TenantId" >}}
[ObjectId Client Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCredentials.ObjectId" >}}
[Microsoft365OAuthCertificateCredentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.MainDoc" >}}
[Certificate Path]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.CertificatePath" >}}
[Certificate Password]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.CertificatePassword" >}}
[ClientId Certificate Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.ClientId" >}}
[TenantId Certificate Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.TenantId" >}}
[ObjectId Certificate Credentials]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Authentication.OAuth.Microsoft365OAuthCertificateCredentials.ObjectId" >}}

[ArgumentException]: {{< url path="MSDocs.DotNet.Api.System.ArgumentException" >}}
[CryptographicException]: {{< url path="MSDocs.DotNet.Api.System.Security.Cryptography.CryptographicException.MainDoc" >}}
[HttpRequestException]: {{< url path="MSDocs.DotNet.Api.System.Net.Http.HttpRequestException" >}}
[MsalServiceException]: {{< url path="MSDocs.DotNet.Api.Microsoft.Identity.Client.MsalServiceException.MainDoc" >}}
[ODataError]: {{< url path="MSDocs.DotNet.Api.Microsoft.Graph.Models.ODataErrors.ODataError.MainDoc" >}}
[PropertyNullException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyNullException.MainDoc" >}}
[PropertyEmptyException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyEmptyException.MainDoc" >}}
[PropertyValueOutOfRangeException]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyValueOutOfRangeException.MainDoc" >}}
[Property Is Invalid]: {{< url path="Cortex.Reference.Exceptions.Common.Property.PropertyValueOutOfRangeException.PropertyIsInvalid" >}}
[RegexMatchTimeoutException]: {{< url path="MSDocs.DotNet.Api.System.Text.RegularExpressions.RegexMatchTimeoutException" >}}
[RegexParsingFailedException]: {{< url path="Cortex.Reference.Exceptions.Text.Regex.RegexParsingFailedException.MainDoc" >}}
[Starts With]: {{< url path="Cortex.Reference.DataTypes.Text.TextToFindAdvanced.StartsWith" >}}
[Contains]: {{< url path="Cortex.Reference.DataTypes.Text.TextToFindAdvanced.Contains" >}}
[Ends With]: {{< url path="Cortex.Reference.DataTypes.Text.TextToFindAdvanced.EndsWith" >}}

[Delete Email Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.DeleteEmail.DeleteEmailUsingMicrosoft365.MainDoc" >}}
[Move Email Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.MoveEmail.MoveEmailUsingMicrosoft365.MainDoc" >}}
[Update Email Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.UpdateEmail.UpdateEmailUsingMicrosoft365.MainDoc" >}}
[Download Attachment Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.DownloadAttachment.DownloadAttachmentUsingMicrosoft365.MainDoc" >}}
[Download Attachments Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.DownloadAttachment.DownloadAttachmentsUsingMicrosoft365.MainDoc" >}}
[Setting up an Outlook account for OAuth authentication using client credentials]: {{< url path="Cortex.Reference.Concepts.WorkingWith.Email.Authentication.SettingUpClientCredentialsOutlook" >}}
[Setting up an Outlook account for OAuth authentication using certificate credentials]: {{< url path="Cortex.Reference.Concepts.WorkingWith.Email.Authentication.SettingUpCertificateCredentialsOutlook" >}}
[SMTP]: {{< url path="Cortex.Reference.Glossary.P-T.SMTP" >}}
[Outlook]: {{< url path="Cortex.Reference.Glossary.K-O.Outlook" >}}
