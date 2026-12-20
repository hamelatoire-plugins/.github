---
name: update-roadmap
description: Add, move or finish items on the Open Plugins Roadmap, the organization's GitHub project. Use when the user says to put something on the roadmap or backlog, asks what's planned, or when work for a roadmap item starts, goes into review or ships.
---

# Update the roadmap

The roadmap is one GitHub project for every plugin: <https://github.com/orgs/hamelatoire-plugins/projects/1> (project number 1, owner `hamelatoire-plugins`). `gh` needs the `project` scope (`gh auth refresh -s project`).

The project is private and this repository is public: don't copy its contents into files, commits, issues or pull requests here.

## 1. Read it first

```sh
gh project item-list 1 --owner hamelatoire-plugins -L 500 --format json
gh project field-list 1 --owner hamelatoire-plugins --format json
```

Look for an item that already covers the request, and update that one instead of adding a second.

## 2. Add an item

Items are draft issues. The title says what will be done ("New plugin: Arpeggiator", "Port the pedalboard improvements to open-delay"), and the body says it in a sentence or two.

```sh
gh project item-create 1 --owner hamelatoire-plugins --title "<title>" --body "<body>" --format json
```

## 3. Set its fields

```sh
gh project view 1 --owner hamelatoire-plugins --format json   # the project's id
gh project item-edit --project-id <project-id> --id <item-id> --field-id <field-id> --single-select-option-id <option-id>
```

Take the field and option ids from `field-list`; don't write them down here.

- **Status:** `Backlog` for a new idea, `Todo` when it's planned next, `In progress` when work starts, `In review` when its pull request is open, `Done` when it has merged.
- **Plugin:** the repository name without `open-`. Leave it empty for work across several plugins, or when there's no option for the repository.
- **Priority:** only when the user gives one.

Add one item for a change that covers every plugin, unless the user wants one per plugin.

## 4. Report

Say which item you added or changed, and its status. Only change the items the request is about, and don't delete or archive any unless the user asks.
