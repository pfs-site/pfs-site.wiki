JRebel ist a tool for hot deployment of code changes into a running Tomcat instance. It supports various IDEs and containers, but we'll just be using it from NetBeans, IntelliJ or Eclipse for a running Tomcat. It removed the need to restart the tomcat or redeploy a webpage, which saves loads of time in the long run (and nobody can go for a up of coffee that often).

Setting up JRebel for Hippo is very simple. Just install the plugin, set the "REBEL_HOME" environment variable and use the right Maven parameters. Installting the JRebel plugin for your IDE is explained here: http://manuals.zeroturnaround.com/jrebel/ide/index.html

REBEL_HOME needs to point to a folder containing the file "jrebel.jar". For NetBeans should be "/home/pfs-programmierer/.netbeans/7.3.1/jrebel" or a similar directory. Using "find * | grep jrebel.jar" in your home directory or the installation directory of your IDE should get you the right path. Beware: You need the path to the directory containing the jrebel.jar not the path to the file itself. Then add "export REBEL_HOME=path/to/jrebel" to your .bash_rc in your home directory.

Now you can compile the website using "mvn clean install -Djrebel" and run it with "mvn -Pcargo.run -Djrebel" and JRebel will be used, provided you have valid JRebel license. That's it!

How to get a license

The easiest way to get a license it to use a social license. This requires a facebook account and JRebel will accasionally launch posts to your fb wall. This surely is announing but as a start this should be fine. If you get tired of them, you can try a different licensing model later. We haven't yet tried to apply for the open source license though.

Okay, how do you get the social license? Check out https://my.jrebel.com/ and register using Facebook or Twitter. Checkout "Install and activate" (at least I guess it should be there, I can't check, because I already have a license) and apply for the social license.