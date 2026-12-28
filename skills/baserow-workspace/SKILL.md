---
name: baserow-workspace
description: Use when the user asks to find something anywhere in their Baserow workspace, to read or post row comments, or who changed what (the audit log), through the Baserow MCP server. Read baserow-basics first for results and missing tools.
---

## Search

`search_workspace` searches databases, tables, fields, rows, application builders,
automations, dashboards and agents by name or content, and returns only what the user
can access. Use it when the user names something without saying where it is. Narrow it
with `types`: `database`, `database_table`, `database_field`, `database_row`, `builder`,
`automation`, `dashboard` or `agent`. It returns at most 50 results a page; fetch the
next `page` before saying something doesn't exist.

A row result has its `table_id` and `row_id` in its metadata. Use them with
`list_table_rows` or `get_table_schema` to read the row and its fields. Search data is
built in the background, so something created a moment ago may not show up yet. If
search finds nothing, look it up with the list tools instead.

`search_workspace` is in "Search the workspace" under Workspace, part of the "Read only"
preset.

## Row comments

`list_row_comments` reads the comments of one row as plain text, newest first.
`search_row_comments` finds comments across a database, newest first, by table, author,
mentioned user or date. A page can be short or empty while `has_more` is true, so go on to
the next `page`. Page 100 is the last one: if `has_more` is still true there, search again
from page 1 with `created_before` set to the `created_on` of the oldest comment you got.
Both are in "Read tables and rows" under Databases.

`create_row_comments` posts plain text comments, at most 100 a call, and is in "Create and
change" there. It can't mention users. Comments can't be edited, deleted or undone with
these tools, so show the user the text before posting. All three tools need a premium
licence.

## Audit log

`list_audit_log` lists who did what in the workspace, newest first: the user, the
action and when. Filter by `query`, `user_id` or `action_types`, such as `create_table`
or `delete_rows`, and by time with `from_timestamp` and `to_timestamp`, in ISO format
with the user's timezone offset, like `2026-11-02T09:00:00+01:00`.

It needs an advanced or enterprise licence, and only workspace admins can use it. It's
off unless the user turned on "Read the audit log", even with the "Read only" preset. It
only covers this workspace. If the user isn't an admin, say so rather than retrying.
