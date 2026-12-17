---
title: "Roles and permissions"
stoplightId: "oiwhteuj9v7em"
---

## How do roles and permissions work

### Introduction

Implio features a granular permission model with preset roles that control which parts of Implio system can various user groups access, and what actions they are allowed to perform.

Roles are set at a *per-team* level. Users who are part of multiple teams may have different roles *per* team.

### User roles and permissions
Implio currently supports the following roles: **Admin**, **Automation specialist**, **Moderator** and **Spectator**.

The table below indicates the actions that each role is able to perform:

Permissions / Roles | Admin |Automation Specialist | Moderator | Spectator
---------|----------|---------|----------|---------
 See statistics | Yes | Yes | Yes | Yes
 Export statistics | Yes | Yes | No | No
 Moderate items | Yes | Yes | Yes | No
 View/search moderated items | Yes | Yes | Yes | No
 Manage rules and lists | Yes | Yes | No | No
 Import items with CSV importer | Yes | No | No | No
 Delete items | Yes | No | No | No
 Manage team and API settings | Yes | No | No | No
 Manage team members | Yes | No | No | No

The initial user creating a new Implio team is the team **Admin** and can perform any action, including manage team members.

> **Note:** The "Export" button on the dashboard is only available to Admin and Automation Specialist roles. Moderators and Spectators do not have access to export functionality.

### Setting roles for your team members

Users and their roles can be managed by going to the Settings > Team Settings > Team Members section.

Only users with Admin role can access this section and manage users.

#### *Setting the role of a new team member*

When inviting a user to join Implio, a role has to be assigned to this new user:![Admin 5.png](/images/e1b5a8da71-admin-5.png)

#### *Changing the role of an existing team member*

The role of an existing team member can be changed at any time by selecting a new value in the drop-down menu :![Admin 6.png](/images/d06ad0cba4-admin-6.png)

It is worth noting that Admin team members can't change their own role, but other Admin team members can.

#### Revoking access to a team

Access to a team can be revoked at any time by change the user's role to No access:![Admin 7.png](/images/9cb8f99b5d-admin-7.png)

This will prevent further access to the team. 
Note that users disabled in a team will still be able to access other teams they are part of, unless their access has also been revoked there.

This operation can be reverted by picking a new role for the user, allowing team access to be temporarily suspended.

Access can also be changed or revoked for users who have been invited but have not confirmed the invitation yet:![Admin 8.png](/images/0e966609fc-admin-8.png)

### Best practices
- Only invite users who you trust with your team's contents.
- Email addresses used for registering users should be personal and not shared by multiple individuals.
- Grant new users the lowest possible role based on the actions they need to perform. In particular, only grant the **Admin** role to users who absolutely need to manage your team. **Automation specialist** role should be enough for most team members.
- Be sure to revoke team access for employees who have left your company or who don't need to access the team anymore.