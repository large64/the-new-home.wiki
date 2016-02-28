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