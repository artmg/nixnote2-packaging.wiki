The repo `nixnote2-packaging` is only currently used for the Nixnote2 daily PPA. However, in the absence of any other packages built and available for ubuntu, there are quite a number of users of the PPA - and to them it's a "live" service.

In order develop and test changes to the packaging definitions in the debian control files, we need somewhere _safe_ to try things out. I wanted to fork the main packaging repo, but github won't let you do that. Instead I'm following the [suggestion to create a new repo and make this main one it's upstream master](http://stackoverflow.com/a/31620308). 

