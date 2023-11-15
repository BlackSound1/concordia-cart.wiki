If you have problems with the server (normal pages being 404, etc.), it may be that you have the wrong version of Tomcat.

Although the README says Tomcat 8.0+ is acceptable, this does not mean any version 8.0 or beyond. For instance, when clicking on normal pages on the site, I was met with Tomcat 404 pages, unexplainably. I was using Tomcat 10.1 at the time.

When I downgraded to Tomcat 8.5, it worked perfectly. Try downloading it from https://tomcat.apache.org/download-80.cgi.