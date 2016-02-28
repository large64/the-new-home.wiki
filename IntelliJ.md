### Setup IntelliJ to run the game:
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