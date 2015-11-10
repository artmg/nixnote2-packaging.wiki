## Before you start

These instructions assume you have already

* Created Launchpad account
* Uploaded PGP key to Sign the Code of Conduct (see [help for creating PPA](https://developer.ubuntu.com/en/publish/other-forms-of-submitting-apps/ppa/))

## Create basic Launchpad entities

_Note: Many of the "Create Xxxxx" options in Launchpad use generic URLs, rather than sub-URLs of any user / site / repo you may already be browsed to._

* Log into Launchpad
    *  https://launchpad.net/+login

### Team 

* Create a Team: [_help_](https://help.launchpad.net/Teams/CreatingAndRunning)
    * https://launchpad.net/people/+newteam
    * Name: nixnote
    * Display name and title: NixNote
    * Summary and description: 
    * Membership policy: Moderated

### PPA

Under the team...
 
* Create ('activate') a PPA
    * Name: nixnote2-daily

### Project

* Create a new project: [_help_](https://help.launchpad.net/Projects/Registering)
    * https://launchpad.net/projects/+new
    * Display name and title: NixNote2
    * URL: nixnote2
    * Summary: Launchpad project for re-publishing NixNote2 to Ubuntu and derivative distros, NOT for code or issues.
    * Description: This is a Launchpad project created simply for building and publishing NixNote2 packages. Note that source, issues, knowledge etc are all maintained in GitHub, NOT here. See https://github.com/baumgarr/Nixnote2 
    * Homepage: https://github.com/baumgarr/Nixnote2
    * Licenses: GNU GPL v2
    * Maintainer: nixnote

### Branch

* Request a code import: [introduction](https://help.launchpad.net/Code/Imports) and [detail]7(https://help.launchpad.net/VcsImports) 
    * https://code.launchpad.net/+code-imports/+new
    * Owner: NixNote
    * Project: nixnote2
    * Branch: artemgy_head
        * once baumgarr repo contains any required pulls we can redo for just "head"
    * Git repo: https://github.com/artmg/Nixnote2.git
        * just as with git commands, you must suffix your repo URL with **.git**
    * Request Import



  
