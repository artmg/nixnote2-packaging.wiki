
## Join Package Maintainers ##

TBC - contact **artmg** for now

## Maintain the builds ##

### Example for tweaking the Recipe ###

Check the changes you wish to make and ensure that you update [the nixnote recipe page](https://github.com/artmg/nixnote2-packaging/wiki/Launchpad-Recipes) with changes to:

* requirements
* recipe code
* other reasoning or issues


#### Edit Recipe ####

* https://code.launchpad.net/~nixnote/+recipe/nixnote2-daily

#### Steps to rebuild manually

Normally, the automatic import and build recipe will perform the rebuild automatically. However if you are in an intense phase of development, you may not want to wait several hours for your changes to percolate through.

* View the **packaging** branch
    * https://code.launchpad.net/~nixnote/nixnote2/+git/packaging
    * click Import Now
    * wait a minute or three
    * Refresh the page to ensure the most Recent Revisions have appeared 
* View the **nixnote2-daily** recipe
    * https://code.launchpad.net/~nixnote/+recipe/nixnote2-daily
    * click Request Build(s)
    * the more distros you choose the longer it will take, so try first with just one
    * wait however long suggested in the "When Complete" column
    * Refresh the page to see the status
    * click on the link to the Buildlog to check (especially towards the end)

