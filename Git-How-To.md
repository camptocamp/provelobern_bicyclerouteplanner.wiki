
**IMPORTANT**
In order to have your changes attributed to you on Github and in the changelog, please type the following commands (once far all):
```
git config --global user.name "Your Name"
git config --global user.email you@example.com
```

Add your public key to your github account: https://github.com/settings/ssh

# Get the code from github to the server

* Log into the server in a terminal (see the [main wiki page, section server](https://github.com/camptocamp/provelobern_bicyclerouteplanner/wiki#server))
 * attention: don't forget the trailing `-A`
 * change to the sigdev user (`sudo -u sigdev bash -l`)
* Go to the directory with `cd /var/www/vhosts/provelobern-geomapfish/private/provelobern_bicyclerouteplanner/`
* `git pull origin master`
* `git status` to control the state of the git repository
* sometimes, you have to do a `git fetch` to avoid the message  `Your branch is ahead of 'origin/master' by 1 commit.`
