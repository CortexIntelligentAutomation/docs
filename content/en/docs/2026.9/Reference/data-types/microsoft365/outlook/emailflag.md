---
title: "EmailFlag"
linkTitle: "EmailFlag"
description: "The follow-up flag that can be set on an Outlook email."
---

# {{% param title %}}

<p class="namespace">(Cortex.DataTypes.Microsoft365.Outlook.EmailFlag)</p>

## Summary

The `EmailFlag` data type is the follow-up flag that [Update Email Using Microsoft 365][] and [Update Emails Using Microsoft 365][] can set on an email. A `null` flag leaves the email's flag unchanged.

| | |
|-|-|
| **Category:**          | Microsoft 365 |
| **Name:**              | `EmailFlag` |
| **Full Name:**         | `Cortex.DataTypes.Microsoft365.Outlook.EmailFlag` |
| **Alias:**             | N/A |
| **Description:**       | The follow-up flag that can be set on an Outlook email. |
| **Default Value:**     | `null` |
| **Can be used as:**    | `Object`, `dynamic` |
| **Can be cast to:**    | N/A |

## Remarks

### Most Common EmailFlag Data Types

Any of the following data types can be used where an `EmailFlag` is required:

- [AddOrUpdateEmailFlag][] flags an email, or replaces the flag it already has
- [CompleteEmailFlag][] marks the follow-up as complete
- [RemoveEmailFlag][] removes the flag and all of its dates

### Create an EmailFlag

For some of the ways that an `EmailFlag` can be created, please see each of the `EmailFlag` data types:

- [AddOrUpdateEmailFlag][]
- [CompleteEmailFlag][]
- [RemoveEmailFlag][]

### Convert EmailFlag to Text

For some of the ways that an `EmailFlag` can be converted to text, please see each of the `EmailFlag` data types:

- [AddOrUpdateEmailFlag][]
- [CompleteEmailFlag][]
- [RemoveEmailFlag][]

### Known Limitations

- Microsoft 365 stores flag dates in UTC. The Update Email blocks convert the dates on the flag to that form before sending them.
- Microsoft 365 does not allow a start date without a due date, or a due date without a start date. [AddOrUpdateEmailFlag][] fills in the date that was left unset. See [AddOrUpdateEmailFlag][] for the rules.
- A completed flag keeps the date and drops the time. See [CompleteEmailFlag][].

## See Also

### Related Data Types

- [AddOrUpdateEmailFlag][]
- [CompleteEmailFlag][]
- [RemoveEmailFlag][]

### Related Blocks

- [Update Email Using Microsoft 365][]
- [Update Emails Using Microsoft 365][]

### External Documentation

None

[AddOrUpdateEmailFlag]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.AddOrUpdateEmailFlag.MainDoc" >}}
[CompleteEmailFlag]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.CompleteEmailFlag.MainDoc" >}}
[RemoveEmailFlag]: {{< url path="Cortex.Reference.DataTypes.Microsoft365.Outlook.RemoveEmailFlag.MainDoc" >}}

[Update Email Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.UpdateEmail.UpdateEmailUsingMicrosoft365.MainDoc" >}}
[Update Emails Using Microsoft 365]: {{< url path="Cortex.Reference.Blocks.Microsoft365.Outlook.UpdateEmail.UpdateEmailsUsingMicrosoft365.MainDoc" >}}
