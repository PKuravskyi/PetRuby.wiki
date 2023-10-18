You have to install fresh version of [Appium 2 server](https://github.com/appium/appium) - mobile automation tool to run your tests on emulator. To install Appium go following steps:

### 1. Install node.js
To install node.js you have to open terminal and follow next steps:

* Add the plugin for Node:
```
asdf plugin add nodejs https://github.com/asdf-vm/asdf-nodejs.git
```
* Install a version:

```
asdf install nodejs 19.8.1
```
* Select a global version:
```
asdf global nodejs 19.8.1
npm -v     # validate npm version
node -v    # validate node version
```
<img width="583" alt="Screen Shot 2023-03-17 at 12 53 27 PM" src="https://user-images.githubusercontent.com/104436034/225984557-62efdc2f-3c60-4361-8474-84415b76b18a.png">


### 2. Install appium
Open terminal and install appium for CLI (terminal version):

```shell
npm install -g appium@next                 # get appium
appium driver install uiautomator2         # install android driver
appium driver install xcuitest             # install iOS driver
appium --version                           # validate appium version
```

Now you can run your server, which will be work with your emulator. But you have to install Java and setup ANDROID_HOME with JAVA_HOME. 


### 3. Install Java
To install java you have to open your terminal and follow next steps:

* Add the plugin for Java:

```
asdf plugin-add java
```

* Install a version:

```
asdf install java openjdk-17.0.2
```

* Select a global version:

```
asdf global java openjdk-17.0.2
```

* Set JAVA_HOME for zsh:

```
. ~/.asdf/plugins/java/set-java-home.zsh
```

### Setup JAVA_HOME and ANDROID_HOME

<details><summary>How to set JAVA_HOME and ANDROID_HOME in CLI</summary><p> 

* Open CLI(Terminal)
* Confirm you have JDK by typing “which java”. It should show something like /usr/bin/java.
* Check you have the needed version of Java, by typing “java -version”.
* JAVA_HOME is essentially the full path of the directory that contains a sub-directory named bin which in turn contains the java.
* For Mac OSX – it is /Library/Java/Home
* Set JAVA_HOME using this command in Terminal: export JAVA_HOME=/Library/Java/Home
* echo $JAVA_HOME on Terminal to confirm the path

You should now be able to run your application.

`Note: this sets JAVA_HOME only for this session. If you want it to persist, you will have to add the command to your zsh or bash ~/.profile  according to your machine.`

Below are instructions on how to accomplish this instead:

* Open up Terminal.app (Applications >> Utilities >> Terminal)
* Type: nano ~/.bash_profile
* add this to the end of the .profile file:

```bash
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-17.0.2.jdk/Contents/Home

export PATH=$JAVA_HOME/bin:$PATH

export ANDROID_HOME=/Users/YOUR_USER/Library/Android/sdk/

export PATH=$PATH:$ANDROID_HOME/tools:/Users/YOUR_USER/Library/Android/sdk/platform-tools/
```

## NOTICE: You have to enter your JDK version and your currently USERNAME

* Save and exit emacs (CTRL+X, If program will ask you **Save modified buffer** just press Y)
* Open a new Terminal window (cmd-n) and type: $JAVA_HOME/bin/java -version
If you see something like:
**openjdk version "17.0.2" 2022-01-18
OpenJDK Runtime Environment (build 17.0.2+8-86)
OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)**

Then you’ve successfully set your **JAVA_HOME** environment variable to the binary stored in **/Library/Java/Home/bin/java**
</p>
</details> 

### 4. Run Appium Server
To start appium server type **"appium --base-path=/wd/hub"** in command prompt and enter hit.
```shell
appium --base-path=/wd/hub                           #run appium
```

### 5. Install Appium Inspector
* You have to install latest version of [Appium Inspector](https://github.com/appium/appium-inspector) for be able to connect to your virtual device (IOS/Android) and look for elements in testing program. Download the latest version from [repo](https://github.com/appium/appium-inspector/releases).
* On macOS, when you run it you may be greeted with some error about the app not being able to be opened, or not verified by Apple, or something similar. To get around this, copy `Appium Inspector.app` in `/Applications` inside the disk image. Then you would run `xattr -cr "/Applications/Appium Inspector.app"` before opening it.
* After installing, you have to set your Remote path as **/wd/hub/**

![Screenshot 2022-06-14 at 09 49 39](https://user-images.githubusercontent.com/102244367/173512017-ebc74bb1-f147-4362-b330-04d534a5ac16.png)

To connect to your device while using Appium Inspector you can choose one of this ways:
```bash
You must be running "Appium server" before start working with Appium Inspector
```
1) You can use [Desired Capabilities](https://appium.io/docs/en/writing-running-appium/caps/) 
2) You can follow these steps:

* Step 1: Click on "Attach to Session..." button
* Step 2: Click on "Refresh data" button
* Step 3: Click on "Attach to Session" button in bottom-right corner

![Screenshot 2022-06-14 at 10 18 15](https://user-images.githubusercontent.com/102244367/173518570-81d1df54-66a5-4a85-84cf-f4a5ac0396dd.png)

## Notice: If you are running your tests in Debug and "Refresh" button are not working in Inspector, try to select the last session ID from the list of sessions.

Once the inspector is started, select any of the objects on the screen. It will show you the complete hierarchy and properties of that object.

![Screenshot 2022-06-14 at 10 34 39](https://user-images.githubusercontent.com/102244367/173520270-93a82c41-6511-4ea1-9a45-d9f596375fc1.png)

We can take a look about every accessible element in DOM and information about attributes.

Also on screenshot below we can see toolbar, which contains:

![Screenshot 2022-06-14 at 10 41 12](https://user-images.githubusercontent.com/102244367/173521558-6523d6d1-8f9b-4cab-8ea2-749a4b8f859b.png)

1) In first section you can switch between **Native** and **Web/Hybrid** app mode
2) The second section has the following functions: **Select Element**, **Swipe By Coordinates** and **Tap By Coordinates**
3) The next section contains: **Back**, **Refresh screen**, **Start recording**, **Search for element**, **Copy XML Source** and **Quit Session** buttons.

* **Back** button is moving you on previous page/screen.
* The **Refresh screen** button speaks for itself. For example: you went to the next page on your emulator, and you need to go to it in the inspector. So you have to click on **Refresh screen** button to be up to date with your emulator.
* **Record** button which is used to record all the actions taken and record the script. As soon as you perform an action on an object, it is recorded in the form of a script. Once you are done with the recording you can copy the script and paste in eclipse editor. For more details follow this [link](https://www.pcloudy.com/writing-the-first-appium-test-automation-script-android/).
* **Search for element** button will allow you to search elements via different Locator strategy.
* **Quit Session & Close Inspector** button will close your inspector and interrupt active session on your emulator.


