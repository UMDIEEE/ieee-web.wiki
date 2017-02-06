# Introduction
This is our roadmap for development - just steps that we need to take (small and large) before we get to a certain feature. This is meant to be more of a structured TODO list in terms of how everything is put together. All of the items here are sourced from the [projects page](https://github.com/UMDIEEE/ieee-web/projects/1), but are dependency ordered and possibly explained a bit better here.

Without further ado, let's get going!

# Development Roadmap

## Stage 0: Plumbing Repairs

### Consolidate Google Drive logic into one file (Issue #2)
The goal is to put all of the weird network logic for Google Drive into one file. That way, there is no spaghetti code lying around, and problems with Google Drive can be fixed in a single file. Google Drive code should NOT be mixed with view (or other) code.

See issue #2 for progress.

### Better reliability with renewing Google Drive tokens
There seems to be a lot of strange errors with regards to getting (and keeping) the Google Drive tokens. We need to investigate if our tokens are allowed to be used "offline" (e.g. no repeated prompting), and if there is a good way of keeping these tokens valid.

## Stage 1: Spit and Polish

### File Previewing
Add file previewing when clicking on the link directly. This could be done by showing the file in a popup or in an [expanded collapsible pane](http://www.w3schools.com/Bootstrap/bootstrap_collapse.asp) (potentially panel style?). If done the collapsible pane way, make sure that the link does NOT load until the user asks for it. (And when hiding, unload the link!)

### New Window Option
Add icon next to filename with option to open the file in a new window (e.g. via `glyphicon glyphicon-new-window`).

### Direct Download Option
Add icon next to filename to directly download the file (e.g. via `glyphicon glyphicon-download`).

From doing some initial research, the link https://drive.google.com/file/d/0BxaFQesLWqjqeERObURzckFPd1U/view becomes
https://drive.google.com/uc?export=download&id=0BxaFQesLWqjqeERObURzckFPd1U. (This does seem to work, but please verify that this is a valid way of getting the DDL link!)

## Stage 2: User Roles

### Add User Editing/Deleting Functionality
Modifying the existing user listing in the admin panel to allow editing and deletion of users. Make sure that role editing (assigning/removing from users) is considered as well.

### New User Role "Limited"
Add new user role "limited". This is a user who has not uploaded any tests yet. (This means that they can't see the "Browse" portion... or if you are devious, they can't download anything, only explore... evil evil evil!) This should be the default for newly registered users.

**Note that this might not even be necessary - we could just leave the default role to be blank, and then you "gain" a role if you submitted enough tests to our testbank.** (This is probably a better idea, might as well skip to the next one! If you reach this point, open an issue to discuss.)

To implement this, a few steps need to be taken:

- [ ] Add "Limited" user role to database (via `userctl.py`)
- [ ] Set the default user role to "Limited"
- [ ] Add restriction on access to "Limited" role

### To be continued...