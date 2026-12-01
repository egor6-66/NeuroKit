---
name: use-shared-workspace
description: Work in the shared project tree and use the team's existing service instances.
---

Work in the current repository, working tree, and branch. Create a separate repository, clone, worktree, or branch only at the user's explicit request. The user coordinates parallel tasks and assigns files to participants. Treat the files assigned to your task as available without repeatedly checking for concurrent edits. Keep changes within your task and preserve other participants' work.
If your task needs a file you know another participant is editing, explain the overlap and wait for the user's decision before editing that file. Leave other participants' changes in place, including when you need to switch tasks.

Use the shared deployment and its service instances on the configured ports. A separate deployment or server instance requires an explicit request from the user. When a service is already running, connect to it for development and verification. If it is unavailable or needs a restart, coordinate with the user first.

When an application check requires sign-in, use the credentials configured in the project's environment file. If the file or a required value is missing, report what is missing and which check it blocks. Keep credential values out of commands shown to the user, logs, and reports.
