First clone this repository or download the zip file.

Then, if you want to modify this code or just look at it in eclipse without annoying errors, read the following paragraph:

This is an eclipse project dependencies on a lot of libraries that it expects to live in its lib and test-lib folders, but after initially cloned, these folders are empty. To populate these folders, execute build.xml with ant on the target "resolve".

Note that to function properly, this plugin needs a [Birt Machine](https://github.com/pipebaum/birtReportMachine) REST Server. Installation instructions can be found [here](https://github.com/pipebaum/birtReportMachine/wiki).

To install this plugin do this:

1. Install Pentaho biserver-ce.  This should include tomcat.

1. Install the BIRT viewer web application into the tomcat webapps folder.  Just putting the war file in there should be enough.

1. Copy package-res and all its contents to biserver-ce/pentaho-solutions/system/ and rename it to birt-reporting-plugin. Warning: make sure only one copy of the plugin exists in the system directory.

1. Copy dist/birt-reporting-classic-core-platform-plugin-TRUNK-SNAPSHOT.jar to biserver-ce/tomcat/webapps/pentaho/WEB-INF/lib/.

1. Restart Pentaho

Alternatively if you have made changes to the code, ant can install it for you:

1. Make sure biserver-ce and BIRT are installed as above.

1. Edit build.properties and change the install.target-dir property to point to the root folder of where biserver-ce was installed..

1. Execute build.xml with ant with the targets build, assemble and install.

1. See [Configuration](Configuration) before you start or restart Pentaho.
