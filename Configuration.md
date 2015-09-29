You will need to tell this plugin where to find the BIRT Machine REST Server.  This is done by defining three java system properites in Pentaho startup.

- com.innoventsolutions.bmr.username

- com.innoventsolutions.bmr.password

- com.innoventsolutions.bmr.resource-dir

- com.innoventsolutions.bmr.uri

Add the following line to the beginning of startup.sh located in tomcat/bin:

export CATALINA_OPTS="-Xms128m -Xmx512m -XX:MaxPermSize=256m -Dcom.innoventsolutions.bmr.username=steve -Dcom.innoventsolutions.bmr.password=foobar -Dcom.innoventsolutions.bmr.resource-dir=/home/admin/birt-resources -Dcom.innoventsolutions.bmr.uri=http://localhost:9080/bmr"
