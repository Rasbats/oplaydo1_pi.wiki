Welcome to the oplaydo1_pi wiki!

##### Frontend2  v1.0.155.0

GOAL: Assist plugin developers to convert their plugins to the Plugin Manager system which:
* Uses tarballs and metadata.xml files to store the necessary files and provide information.
* Deploys directly to Cloudsmith repositories
* Files are accessed by the OpenCPN Plugin Manager
* Installed via options > Plugins > Plugin Manager Catalogs "master" and "beta"

This "Frontend2" configuration is found in jongough/testplugin_pi and can be configured from CMakeLists.txt. 

## RENAME EXISTING DIRECTORIES AND FILES

#### Important:
* As a backup make a new branch. The default will be a copy of your master branch

#### Preparation: 

#### KEEP these directories, don't over-write them:
- data
- src
- po
- Any other specific plugin directories essential to your plugin.


## FOLDERS & FILES copied from TESTPLUGIN_PI

#### Add these Directories + Sub-directories + Files

Copy the following directories and files from testplugin_pi to the same location in the plugin directory you are working on:
- testplugin_pi/.circleci
- testplugin_pi/api-16
- testplugin_pi/ci
- testplugin_pi/cmake
- testplugin_pi/buildosx (if not already present)
- testplugin_pi/include
- testplugin_pi/mingw

#### Files
- testplugin_pi/appveyor.yml
- testplugin_pi/.travis.yml
- testplugin_pi/CMakeLists.txt  (see in line notes, major editing comparing to old file)
- See notes below for more detail

## CHANGES REQUIRED

1. Modify CMakeLists.txt file, following the in-line notes
   - Modify Personal Specifics about Line 20 to 75.
   - Enter setup information:
     - Plugin name types
     - CommonName -search "plugin"_pi.cpp for "GetCommon"
     - Version numbers and date
     - Parent, Package and Git User. Git Repository
     - Cloudsmith User
     - Cloudsmith Base Repository (optional) 
     - Plugin XML Info_url, Summary and Description
   - In the section that replaces testplugin specific code:
     - Modify/configure the set(SRCS and HDRS and 'Include' Directories using CMakeLists.save.txt
     - Modify/configure 'Set(SRCS & HDRS' Directories using CMakeLists.save.txt
     - Modify/configure 'Add Library' listings for the plugin.
     - Make sure all your necessary libraries are found.
     - Add/Modify a statement like this to join all of your project's set(
       - EG: add_library(${PACKAGE_NAME} SHARED ${SRCS} ${HDRS} ${NMEA0183} ${LIBSSRC})
1. API Number must be at least 1.16 for the new Plugin Manager, due to a change in how directories are found and location.
1. API Names have been changed from MY_API_VERSION_MAJOR and MY_API_VERSION_MINOR, to OCPN_API_VERSION_MAJOR/MINOR
   - OCPN_API_VERSION_MAJOR/MINOR are now used in cmake/in-files/version.h.in
   - In the file (pluginname_pi).cpp the are several lines which need to be changed from MY_API_VERSION_MAJOR/MINOR to 
     - EG: "return OCPN_API_VERSION_MAJOR;"
     - EG: "return OCPN_API_VERSION_MINOR;"
   - Also in file (pluginname_pi).cpp find   wxString (pluginname_pi)::GetCommonName() and change 
	 - return _("(pluginname-pi)");  to
     - return _T(PLUGIN_COMMON_NAME);		
   - In the file (plugin_pi).h there are several lines which need to be commented out.
     - // #define     MY_API_VERSION_MAJOR    1
     - // #define     MY_API_VERSION_MINOR    16
	 - or removed.
     - Because the new values definitions are defined in cmake/in-files/version.h.in	   

1. Get the ci/environment scripts working on Circleci, Appveyor and .travis-ci

1. Then get the uploads to Cloudsmith working.
   - First create your Cloudsmith Account, then join the OpenCPN Organization as a member of the Plugins Team.
   - Once you are accepted as a member, you will be able to create three repositories for your plugin.
   - The management of Cloudsmith has advised that Organizations will in the future be restricted to having repositories in the Organization's Folder, so it is best to start out that way.  
   - Configuration of uploads to Cloudsmith destinations:
     - ci\cloudsmith-upload.sh points to  ..cmake\in-files\cloudsmith-upload.sh.in
     - See for standard repository directories.
       - @CLOUDSMITH_BASE_REPOSITORY@-prod
       - @CLOUDSMITH_BASE_REPOSITORY@-beta
       - @CLOUDSMITH_BASE_REPOSITORY@-alpha
     - The Frontend2 defaults to 'CLOUDSMITH_BASE_REPOSTORY' = 'yoour Github Repository', however you should set this value in CMakeLists.txt as "opencpn"
     - In the organization "OpenCPN" create (pluginname)-alpha, (pluginname)-beta and (pluginname)-alpha repositories.
	 - Make sure that you select "Open Source", not just "public". It must be "Open Source"
     - See the more detailed instructions in the Developer's Manual wiki.
   - For custom Cloudsmith repository destinations, modify if needed.


