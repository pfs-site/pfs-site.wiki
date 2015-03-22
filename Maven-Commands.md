These are helpfull maven command when building and running the project.

`mvn clean install`
Builds the project

Further parameters
------------------

`-Djrebel`
Prepares the use of JRebel. Needs "REBEL_HOME" to point to a directory with "jrebel.jar".

`-Dbootstrap=true`
Enforces bootstrapping of the JCR. This causes to look for changes in any JCR nodes, even of the repository is not recreated. This does not deleted or add deleted or added nodes.

`-Drepo.path=path/to/your/repo`
Defines a specific path for the JCR repository. Default is within your target folder, thus this is helpfull if you don't want your repo to be deleted on each "clean install".

`mvn -Pcargo.run`
Starts the website by using the cargo Tomcat container. Afterwards the page is avalable at "localhost:8080/site" and the editors' frontend at "localhost:8080/website-cms". The JCR console is available when adding "/console" to the editors' frontend's url.

`-Djrebel`
Enables JRebel, which hot deploys most if not all changes at the code to the running site instance. You normally do not need to restart your tomcat. Also need REBEL_HOME to be set (see above).