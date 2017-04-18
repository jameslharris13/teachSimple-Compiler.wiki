### Windows Powershell Tips & Tricks ### 

Windows Powershell is what we are going to use to operate the compiler. First open up Powershell, next we are going to need to point to where the clone of the repository has been saved. In my case I have it saved on the desktop of my computer. 

The command we are going to use is `cd`

![cd powershell](http://i67.tinypic.com/124bm9x.png)

The clone of the repository is located on my desktop so I have used the following command:

`cd C:\Users\James\Desktop\Project` 

This tells Windows Powershell where the folder is located. If you want to see what files are held in a folder you can use the command `ls` and this will list everything that is held in the folder.

![ls command](http://i63.tinypic.com/1zml3yx.png)

## Compiling the teachSimple language ##

When compiling the language you need to be be in the finalProject so that we can run the `javac`command on the teachSimple folder.

![FinalProject folder](http://i65.tinypic.com/qq7dhh.png)

The way that we are going to compile in Windows Powershell is by using the `javac`command.
* **Note**: Every time a change is made this command needs to be used to recompile the changes.

![Javac compiling](http://i63.tinypic.com/msmaki.png)

When running the `javac` command the Windows Powershell will expect the foldername and then we need to specify that it's a java file that we are compiling. The command I used is:

`..\javac.bat teachSimple\*.java`

## Running the compiler ##

When running the compiler you need to be be in the finalProject so that we can run the java command on the teachSimple.Main and pass in a sample program.

![FinalProject folder](http://i65.tinypic.com/qq7dhh.png)

The command that we use to run the compiler is the `java` command. It will expect a Main.java file and a sample program to be passed into the compiler so that it can transpile the teachSimple to different languages.

![java command](http://i64.tinypic.com/10mpmpj.png)

This will command will run the compiler and transpile the program that you pass in, so in this case sample1.txt. The command I used is:

`java teachSimple.Main sample1.txt`

The selected language will then be outputted, in this case JavaScript.

![JavaScript Output](http://i65.tinypic.com/30mmyv7.png)

## Misc commands ##

The command `..\`tells PowerShell that we are going up a folder from the current position.

The command `\*` tells PowerShell that we want to go down a folder from the current position.

The command `cls` in PowerShell clears the entire terminal window.

The command `..\antlr.bat -o teachSimple -package teachSimple teachSimple.g4` in PowerShell compiles the grammar file.

## Error Handling ##

* If the commands in this guide aren't working as described then the JDK directory/version hasn't been updated and you must refer back to the _**Installing JDK**_ section.