There are some methods to get more debugging information in Hippo, apart from e.g. using the "Remote Java Application" debugger from Eclipse.

"diagnosticsenabled" from the JCR console
-------------------------

While Hippo is running open <htpp://localhost:8080/cms/console> and go to "hst:hst" > "hst:hosts" and activate "diagnosticsenabled". This will add further output to stdout, e.g. the JSPs that are added to a page. See the following image:
![diagnosticsenabled](http://www.cloneworks.de/rpg-homepage/wikiimages/image001.png)

Logger configuration page
-------------------------
Go to <http://localhost:8080/cms/logging/>, log in with your admin account. You will see a page, where you can set the log levels for a whole load of different packages.

Show Template Names in site
-------------------------
Each JSP in Hippo usually includes the file "htmlTags.jspf" (located in the folder "site/src/main/webapp/jspf"). just add the following line to it and every template will print out it's name as first thing (and please don't commit that ;) ):

~~~~~~
<div style="color:blue"><%= this.getClass().getName() %></div>
~~~~~~