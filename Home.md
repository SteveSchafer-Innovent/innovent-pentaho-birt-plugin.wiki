This plugin will act upon files with the .rptdesign file extension.  When you click "Schedule" for one of these files it will create a background job to run the report and create a report document file.  You can then view this file in the BIRT viewer.  Note:  Due to a limitation in the Pentaho plugin architecture, this plugin is not able to give the generated file a name with the .rptdocument extension, however the plugin that allows this file to be viewed depends on it having that extension, so, it's up to you to give it the right name or rename it later.

First clone this repository.

Then, if you want to modify this code or just look at it in eclipse without annoying errors, read the following paragraph:

This is an eclipse project dependencies on a lot of libraries that it expects to live in its lib and test-lib folders, but after initially cloned, these folders are empty. To populate these folders, execute build.xml with ant on the target "resolve".

To install this plugin do this:

1. Install Pentaho biserver-ce.  This should include tomcat.

1. Install the BIRT viewer web application into the tomcat webapps folder.  Just putting the war file in there should be enough.

1. Copy package-res and all its contents to biserver-ce/pentaho-solutions/ and rename it to birt-reporting-plugin.

1. Copy dist/birt-reporting-classic-core-platform-plugin-TRUNK-SNAPSHOT.jar to biserver-ce/tomcat/webapps/pentaho/WEB-INF/lib/.

1. Restart Pentaho

Alternatively if you have made changes to the code, ant can install it for you:

1. Make sure biserver-ce and BIRT are installed as above.

1. Edit build.properties and change the install.target-dir property to point to the root folder of where biserver-ce was installed..

1. Execute build.xml with ant with the targets build, assemble and install.

1. Restart Pentaho.
