Rest.li may be run in a variety of http frameworks.  Out of the box,  Rest.li supports both Netty and Servlet containers like Jetty.

This describes how to run Rest.li with Jetty.

h2. Step 5. Creating a Server Class

We've now completed the bulk of our application-specific server-side code. We've defined our data model, and implemented a Resource class that can respond to a GET request by returning data according to the model. The only thing remaining is to configure a web application to call our application logic. Rest.li provides a class RestliServlet, which handles dispatching of requests to your Resource classes. Rest.li also includes a Request Response layer (R2) that provides a transport abstraction and other services.  To use RestliServlet you will add a web.xml file.  @example-standalone-app/server/src/main/webapp/WEB-INF/web.xml@ is an extremely simple web.xml example that creates a RestliServlet and configures it to load all rest.li resources in the @com.example.fortune.impl@ package.

Notice that RestliServlet automatically scans all resource classes in the specified package and initializes the REST endpoints/routes without any hard-coded connection. Adding additional resources or operations can be done simply by expanding your data schema and providing additional functionality in your Resource class(es).

h4. file: example-standalone-app/server/src/main/webapp/WEB-INF/web.xml

<pre><code>
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE web-app PUBLIC '-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN' 'http://java.sun.com/dtd/web-app_2_3.dtd'>

<web-app>
  <display-name>Fortunes App</display-name>
  <description>Tells fortunes</description>

  <!-- servlet definitions -->
  <servlet>
    <servlet-name>FortunesServlet</servlet-name>
    <servlet-class>com.linkedin.restli.server.RestliServlet</servlet-class>
      <init-param>
        <param-name>resourcePackages</param-name>
        <param-value>com.example.fortune.impl</param-value>
      </init-param>
      <load-on-startup>1</load-on-startup>
  </servlet>

  <!-- servlet mappings -->
  <servlet-mapping>
    <servlet-name>FortunesServlet</servlet-name>
    <url-pattern>/*</url-pattern>
  </servlet-mapping>

</web-app>
</code></pre>

h2. Step 6. Build and Run the Server

To compile and run the server, we need a @build.gradle@ file in the server directory, which should look like this:

h4. file: example-standalone-app/server/build.gradle

<pre><code>
apply plugin: 'jetty'
apply plugin: 'pegasus'

ext.apiProject = project(':api')

dependencies {
  compile project(path: ':api', configuration: 'dataTemplate')
  compile spec.product.pegasus.r2Jetty
  compile spec.product.pegasus.restliServer
}
</code></pre>

Note that you don't need to use 'jetty' when building actual apps, you could use 'war' instead.  We use 'jetty' here because it will allow us to quickly start a jetty container from gradle.