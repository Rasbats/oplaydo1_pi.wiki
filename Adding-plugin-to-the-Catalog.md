### Add your new Metadata xml to the Plugin Manager Catalog
 
### Make Pull Request to github.com/openCPN/Plugins

After Circleci, Travis and Appveyor have built the environments and deployed to one of the Cloudsmith Repositories, 
the resultant metadata files (.xml) must be copied and pushed to [[https://github.com/openCPN/plugins | https://github.com/openCPN/plugins]]
to become part of the the master catalog. 
Jon Gough has provided some bash/python scripts that accomplish copy to your local branch to assist or you can simply do this part manually.

Generally try not to use raw git commands unless really needed, 
In Linux & Windows install the 'beta' testing version (for free opensource work) SmartGit (sometimes it hasn't had all the capabilities of git).

#### Use a Manual process and script to move metadata.xml to github.com/plugins.
After completing  [[the work described here. | Local-Build#use-a-manual-process-not-using-smartgit ]]
1. Initial Setup of Remote Fork and Local Repository
1. Set remote upstream and origin
1. Create a new local branch, i.e. master or beta or alpha using upstream/master

Update your local github/plugins  (master, beta, alpha branches)
1. git pull upstream master  <---need our local repos to match opencpn/plugins (master branch)
1. git push origin master  <---just updating our remote repository.

Next copy the metadata.xml files from Cloudsmith to your local github/plugins metadirectory (master branch)
Use the Git-Gui (bash prompt) from your local github/plugins' folder, to run Jon's bash script.
Note if you used an "_" in the name, try using "-" to get it to work!
1. Run: 'download_xml_bash.sh' with the correct parameters for your cloudsmith repository and build.
1. Examples

      ./download_xml_bash.sh <cloudsmith_repository> <plugin_version> <cloudsmith_user> <cloudsmith_level>

      $ download_xml_bash.sh oplaydo1_pi 1.0.0.1 mike-rossiter prod

      $ download_xml_bash.sh oplaydo1_pi 1.0.0.1 opencpn prod

Next remove only your own OLD metadata.xml files from your local github/plugins/metadata directory. 
Leave the other xml files alone!

Then add the changed files, commit and push to remote origin master branch

      $ git add metadata/    To add the metadata files
      $ git commit -am "[pluginname] v[version number]" Commit the metadata files
      $ git push -u origin master    (Does the same as two commands 'git branch --set-upstream-to=origin/master'  and 'git push')

Goto upstream/master in a web browser and create pull request to OpenCPN/plugins master  <---- from [gitusername]/plugins master 
We can leave the local master branch in place until the next job (see above) 	

