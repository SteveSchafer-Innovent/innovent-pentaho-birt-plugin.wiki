You will need to tell this plugin where to find the BIRT Machine REST Server.  This is done by defining three java system properites in Pentaho startup.

- com.innoventsolutions.bmr.username - User name for the BIRT Machine REST Server.

- com.innoventsolutions.bmr.password - Password for the BIRT Machine REST Server.

- com.innoventsolutions.bmr.resource-dir - Where resource files are kept.  This is a path in the Pentaho file system that will contain files like report libraries, javascript files, and CSS files that are used by BIRT reports. Example: /home/admin/birt-resources.

- com.innoventsolutions.bmr.uri - The URL where the BIRT Machine REST Server can be found.  Example: http://localhost:9080/bmr.

Add the following line to the beginning of startup.sh located in tomcat/bin. The values are just examples.  -Xms, -Xmx, -XX:MaxPermSize are to give Tomcat a little more memory to play with.  This is a good idea since it will be generating BIRT reports.

For Linux:

```
export CATALINA_OPTS="-Xms128m -Xmx512m -XX:MaxPermSize=256m -Dcom.innoventsolutions.bmr.username=steve -Dcom.innoventsolutions.bmr.password=foobar -Dcom.innoventsolutions.bmr.resource-dir=/home/admin/birt-resources -Dcom.innoventsolutions.bmr.uri=http://localhost:9080/bmr"
```

For Windows:

```
set "CATALINA_OPTS=-Xms128m -Xmx512m -XX:MaxPermSize=256m -Dcom.innoventsolutions.bmr.username=steve -Dcom.innoventsolutions.bmr.password=foobar -Dcom.innoventsolutions.bmr.resource-dir=/home/admin/birt-resources -Dcom.innoventsolutions.bmr.uri=http://localhost:9080/bmr"
```
