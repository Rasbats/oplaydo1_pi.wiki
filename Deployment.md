## Deployment

The current setup for Frontend2 plugins does this:
- Non-Master branch - Push with no tag -> Alpha repository
- Non-Master branch - Push with tag -> Beta repository
- Master branch - Push with no tag -> Beta repository
- Master branch - Push with tag -> Prod repository

 There are several ways to issue a "push with tag" or "tagged push"
    - See https://opencpn.org/wiki/dokuwiki/doku.php?id=opencpn:developer_manual:pi_installer_procedure#deploy_to_prod_repository

          $ git commit -am "my last changes")
          $ git tag v[new version number]
          $ git push <repo-name> <tag-name>  OR
          $ git push origin refs/tags/tag_a

Not preferred:
  $ git push --tags origin master:master  <--- Is not preferred due possibility of pushing all old tags..

Example:
1. Change version number and date in  CMakeLists.txt . Save it.  

         $ git add CMakeLists.txt
         $ git commit -am "v1.9.5.10"
         $ git tag v1.9.5.10
         $ git push origin refs/tags/v1.9.5.10

  - Enumerating objects: 5, done.
  - remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
  - To https://github.com/xxxx/weatherfax_pi.git  
  - * [new tag]           v1.9.5.10 -> v1.9.5.10
1. git push origin master 

The builder services will run and tarballs and metadata files will be created in the Cloudsmith repository.
To enable the plugin to be installed in OpenCPN the metadata files need to be added to the OpenCPN/plugins repository.

## Adding the plugin to the Catalog:

[[Adding the plugin to the OpenCPN Catalog | Adding-plugin-to-the-Catalog]]

For information about building locally for local deployment refer to [[Local Build | Local-Build ]]

[[ Home page | Home ]]