# Want to help with the testing?

* Clone this repo for yourself by clicking on "[Download ZIP](https://github.com/large64/the-new-home/archive/development.zip)" button or by using clone command of git.
* Extract the downloaded zip file to somewhere.
* Download JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html),
* install it.

**It is highly recommended to use an IDE.**

## Netbeans
* Open up Netbeans and create a new project.
* Choose category "Java" and project "Java Project with Existing Sources".
* Click "Next".
* Name your project and set the folder of it to be the extracted "the-new-home-development" directory that contains folder "src".
* Click "Next".
* Click "Add folder" and browse for the location where you have extracted the downloaded zip file, and choose the "src" folder.
* On the next page you have to include all the files that Netbeans shows to you.
* Click "Finish".
* Then, in the projects window in Netbeans (ctrl+1 if not visible) right click on the name of the project, and choose "Properties".
* In the window that comes up, click on "Libraries" category on the left side,
* then click on "Add JAR/Folder" button.
* Browse for the extracted "the-new-home-development/libs" folder.
* Select all the jar files here, and click "Open".
* Then click on "Add JAR/Folder" button again,
* and inside of libs folder go into lwjgl-2.9.3/jar, and add lwjgl.jar and lwjgl_util.jar files.
* For the last step, go to category "Run" on the left side,
* and write this line to VM Options: `-Djava.library.path="path/to/natives"`, where _"path/to/natives"_ is the absolute path to _libs/lwjgl-2.9.3/native/**operating system**_

## IntelliJ
* Simply open the extracted folder "the-new-home-development".
* Look for Project Structure menu item under File.
* Setup SDK by clicking on "New..." button,
* click on "JDK",
* browse for the JDK you have just installed.
* After clicking on "Ok", you should see the version number of the selected SDK.
* Project language level should be set to "8 - Lambdas...".
* Click on "Apply", then move to "Modules" tab on the left.
* The name of the default module should be the name of the project. Under this, notice the three tabs: Sources, Paths, Dependencies.
* Under sources, click on "src" folder, and then mark it as "sources".
* Create a new folder by right clickin on the root, name it to "out", and mark it as "excluded"; "libs" as "resources".
* Apply changes.
* Go to tab "Paths", and select "Use module compile output path", and set the output path to folder "out" (**should be an absolute path**).
* Go to tab "Dependencies" and using the plus sign on the right, "Add JARs or dirs", add all the jar files mentioned under the previous section (Netbeans settings).
* Set the module SDK at the top to the formerly added one, then apply changes.
* Next, open up MainGameLoop.java and hit CTRL+SHIFT+F10. This creates a "Run configuration" for you, and runs the game but it fails to run correctly right now, so close it.
* Open the newly created conf by hitting "Run", then "Edit configurations". By default, the last used is selected on the left.
* Write this line to VM Options: `-Djava.library.path="path/to/natives"`, where _"path/to/natives"_ is the absolute path to _libs/lwjgl-2.9.3/native/**operating system**_
