> 🌐 **English** · [Français](FR-Administration)

# ⚙️ 11. Administration

| At a glance | |
|---|---|
| **Where** | Administration |
| **Who** | Administrators (some entries also managers) |
| **Key permissions** | Create and update users; suspend users; manage roles; organization, department, location and lookup management; view the audit log |

## 11.1 Users

<div align="justify">

Open **Administration > Access control > Users**. The row of cards at the top counts your people by situation and acts as a quick filter: **All**, **Active**, **Invited**, **Invitation expired**, **Suspended**, **Never signed in** and **No sign-in for 90 days**.

</div>

### Inviting a person

1. Select **New user**.
2. Enter the name and e-mail address (the address is stored in lower case), and optionally phone, language, department and job title.
3. Choose one or more **roles**. You can only choose roles at or below your own level.
4. Select **Send invitation**. COPS tells you immediately whether the e-mail was handed to the mail server.

> [!NOTE]
> **Note**
> The person chooses their own password through the link. You never see or set it. The invitation is valid for seven days and can be used once.

### Following invitations

<div align="justify">

People who have not activated their account appear with the status **Invited** and a line saying until when the invitation is valid, or **Invitation expired**. Select a person to open the **details panel** with their profile, the invitation history (when it was sent, how many times) and, if you may see the audit log, their recent activity.

</div>

| Action | How | Effect |
|---|---|---|
| Send the invitation again | Row menu or details panel > **Send invitation again** | A new link is e-mailed and the previous link stops working. Allowed once a minute. |
| Cancel an invitation | Row menu > **Cancel invitation** | Removes an account that was never activated. Not possible once the person has signed in. |
| Suspend | Row menu > **Suspend** (asks for an optional reason) | The person is signed out at once and cannot sign in. Pending invitations are cancelled. |
| Reactivate | Row menu > **Reactivate** | The person can sign in again. If they never activated, they receive a new invitation instead. |
| Edit | Pencil icon | Change name, contact details, department, language or roles. Changing the e-mail of someone still invited sends the invitation to the new address. |

### Working on several people at once

<div align="justify">

Tick the boxes at the left of the rows. A bar appears with the available bulk actions: **Send invitation again**, **Reactivate**, **Suspend** and **Cancel invitation**. Suspending and cancelling ask for confirmation. When the action ends, a summary lists how many people were updated and, for those who could not be, the reason. You cannot select yourself.

</div>

### Importing users

<div align="justify">

Select **Import** and upload a CSV or Excel file with one person per row and the columns `name`, `email`, `phone`, `role_code` and `department_code` (phone and department are optional). Each valid row creates a user and sends an invitation; rows with errors are listed with their line number, and duplicates within the file are skipped. The result also tells you how many invitation e-mails could not be sent.

</div>

> [!TIP]
> **Tip**
> If many invitations fail to send, check the mail settings with your system administrator, then select the **Invited** card, tick everyone and choose **Send invitation again**.

## 11.2 Roles and permissions

<div align="justify">

See chapter 4. Open **Administration > Access control > Roles & permissions** to see the permission matrix, create roles, and choose what each role can do and which dashboard cards it sees.

</div>

## 11.3 Organization, departments and locations

- **Organization > Profile.** Name, logo, contact details, time zone and other identity settings. The logo appears in the header, on the sign-in page and in e-mails. Until you upload one, a neutral icon is used.
- **Departments.** The structure of your organization. Cases, assets and records can be linked to a department.
- **Locations.** Buildings, floors, rooms and archive rooms used by assets and records.

## 11.4 Lookup tables

<div align="justify">

Every list of choices in COPS (case types, priorities, asset statuses, record categories and many more) lives in **Administration > System > Lookup tables**. This means your organization can rename a value, translate it into the four languages, change its colour, or add new values **without any programming**. Values that the system relies on cannot be deleted, only renamed or hidden.

</div>

> [!WARNING]
> **Warning**
> Do not rename the meaning of a value that reports depend on, for example turning *Resolved* into something else. Rename the wording, not the meaning.

## 11.5 Audit log

<div align="justify">

**Administration > System > Audit log** records who did what and when: sign-ins, user and role changes, file actions, report views and exports, and more. Filter by person, action or date. The log cannot be edited. Use it to answer questions such as *Who restored this file?* or *Who exported the training report?*

</div>

## 11.6 Health of the platform

<div align="justify">

Technical administrators can check that the platform is running: the address `/api/v1/health` answers with a simple *ok*, and signed-in administrators can open `/api/v1/health/details` to see the database, storage, queue, scheduler, last verified backup and recent notification failures. The **Notification delivery** report shows e-mail and SMS problems.

</div>

---
← [Reports](Reports)  |  [Home](Home)  |  [Using COPS safely](Using-COPS-safely) →
