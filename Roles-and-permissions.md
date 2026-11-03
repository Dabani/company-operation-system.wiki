> 🌐 **English** · [Français](FR-Roles-et-permissions)

# 🔑 4. Roles and permissions

| At a glance | |
|---|---|
| **Where** | Administration > Access control > Roles & permissions (administrators); the effect is visible everywhere |
| **Who** | Everyone is affected; administrators configure |
| **You need** | To change roles: permission to manage roles |

## 4.1 The hierarchy

<div align="justify">

Roles are arranged in levels. A higher level means more authority, and nobody can create, edit or suspend a person whose level is above their own. The standard roles are shown below; your organization can add roles at any level.

</div>

<p align="center">
  <img src="images/roles_pyramid.png" alt="Figure 7. The standard role levels." width="600"><br>
  <em>Figure 7. The standard role levels.</em>
</p>

| Role | Level | What it adds |
|---|---|---|
| Guest | 10 | Read-mostly access to what is explicitly shared. |
| Staff | 20 | Create and follow own cases, work with files, request equipment. |
| Team leader | 40 | See all cases, assign them, update statuses, view people and read reports. |
| Manager | 60 | Create and update users, close cases, restore files, manage the archive and assets, approve equipment movements, view the audit log, export data and reports. |
| Administrator | 100 | Everything, including roles, organization settings and lookup lists. |

## 4.2 Permissions in plain words

<div align="justify">

A **permission** is one action, such as *upload files* or *approve a disposal*. A **role** is a bundle of permissions. The platform checks permissions on the server for every request, which means that hiding a button is not the only protection: even a guessed address will not open something you are not allowed to see.

</div>

> [!NOTE]
> **Note**
> If you cannot find a menu entry or button that a colleague has, you probably do not have the matching permission. Ask your administrator rather than asking a colleague to share a password.

## 4.3 Creating your own role (administrators)

1. Open **Administration > Access control > Roles & permissions** and select **New role**.
2. Give it a name, a colour and a **level**. The level decides who can manage people with this role.
3. Tick the permissions the role needs, grouped by area, then save.
4. Choose which dashboard cards the role sees. Changes apply the next time those users load a page.

> [!WARNING]
> **Warning**
> Give the lowest level that does the job. A role with a high level can manage every person below it.

---
← [Finding your way around](Finding-your-way-around)  |  [Home](Home)  |  [Service desk](Service-desk) →
