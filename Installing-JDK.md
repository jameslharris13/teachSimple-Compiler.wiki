### First, we need to download and install the Java Development Kit (JDK) so that we can run java commands on Windows Powershell.


## Step 1
Download and install JDK from the official java website [official oracle website](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html).
* JDK is installed using a simple set-up wizard.
* Keep all default settings when installing.

![JDK download page](http://i68.tinypic.com/slthfn.png)

Select the JDK version **without** the Netbeans IDE included.

## Step 2
Navigate to where the cloned repository is saved on your computer and open up the folder named "Project". Inside the project you will see 4 Windows Batch Files. There should also be a antlr-4.6-complete file which is an executable jar file.

![Folder Directory](http://i63.tinypic.com/opxrap.png)

## Step 3
Right click the antlr.bat file and select the edit with option and use the text editor you have installed on your computer.
![Opening antlr.bat](http://i67.tinypic.com/j81lop.png)

## Step 4
You will now need to change the directory of the version of JDK that is installed on your PC.
* **NOTE** As new JDK versions are released you will have to manually change the directory.
* This project will only work with JDK and will **not** work with the JRE download.

![Changing JDK version](http://i64.tinypic.com/nqcqo0.png)

## Step 5
_This step can be skipped if you have the following step working without any issue_

To find the version of JDK you have installed on your machine simply have to navigate to the following folder directory:
* C:\Program Files (x86)\Java

![Directory to X86 Program Files > Java ](http://i63.tinypic.com/2z9b9fq.png)

Once you have found out the JDK version installed on your machine repeat Step 4.

## Step 6
Now you have the JDK version changed correctly on the antlr.bat file we need to repeat the same process for the following files:
* grun.bat
* java.bat
* javac.bat

The following line of code will appear in all three of the Windows Batch files. Select the line from the antlr.bat file and then paste it into all three batch files and save them all before closing your text editor.

![Line of code for Directory](http://i64.tinypic.com/2exvy3q.png)

## Step 7
You are now ready to start using Windows Powershell to use the project. Please refer to the "Getting started" section of the Wiki.

