
* Install fresh version of [XCode](https://developer.apple.com/xcode/). Also you can download it from App Store on your Mac.
* Add preferred iOS simulator to XCode

### How to create your iOS Device in emulator
1) Open **XCode** application and create your first project

![Screenshot 2022-06-14 at 12 15 39](https://user-images.githubusercontent.com/102244367/173556509-f1f1a76e-6a9a-4d39-ae19-c7878399c36f.png)  

2) Select "APP" in application field and click on the "Next" button

![Screenshot 2022-06-14 at 12 15 58](https://user-images.githubusercontent.com/102244367/173557274-04912200-4f68-484d-b21f-84e0f2fc1a9f.png)

3) Enter name in "Product Name" field and click on the "Next" button.

![Screenshot 2022-06-14 at 12 16 28](https://user-images.githubusercontent.com/102244367/173557493-fdc490b4-7c1b-4ca5-b802-b0287320592e.png)

4) Select path/folder where your project will be saved.

![Screenshot 2022-06-14 at 12 16 50](https://user-images.githubusercontent.com/102244367/173557799-05b9520c-c193-4f94-9e95-65737f9e9c71.png)

#

<details><summary> 5.(Optional. drop-down instruction) How to use specific iOS version</summary><p> 

5.1 In order to download iOS Operating System for our emulator click on the "**My Mac**" icon on the top toolbar. Click on "**Add additional Simulators...**" button.

<img width="781" alt="Screen Shot 2023-03-17 at 12 31 22 PM" src="https://user-images.githubusercontent.com/104436034/225975210-de0d040e-4b5d-4483-9794-c0b84584c9c7.png">

5.2 Click on "**Download more simulator runtimes..**" on "**OS Version**" field.

<img width="1044" alt="Screen Shot 2023-03-17 at 7 29 21 PM" src="https://user-images.githubusercontent.com/104436034/225977354-9282ad0f-295b-45cc-b60a-37cf9705bf61.png">

 
5.3 Click on the "**plus**" icon in bottom-left corner and tap on "**iOS...**" button. 

<img width="834" alt="Screen Shot 2023-03-17 at 12 33 24 PM" src="https://user-images.githubusercontent.com/104436034/225975797-51ba4e46-d3f5-434e-a244-c870e975d57e.png">

5.4 Select iOS simulator version and tap on "**Download&Install**" button.

<img width="834" alt="Screen Shot 2023-03-17 at 12 33 39 PM" src="https://user-images.githubusercontent.com/104436034/225978328-88d016e4-46bb-42c0-b89d-80988f12abe3.png">

It will start downloading automatically.

</p>
</details> 

#

6) After performing all the previous steps, you will be able to run your Simulator. To run simulator you have to Right-click XCode icon on toolbar, navigate on "**Open Developer Tool**" and select "**Simulator**". 

![Screenshot 2022-06-15 at 16 27 14](https://user-images.githubusercontent.com/102244367/173861482-4b5315a3-26d1-4c31-8965-71df7ea93033.png)

Then **Simulator** icon will appear on your toolbar. Right-click them and navigate to **Device**, select required **iOS** version and **Phone** model.

![Screenshot 2022-06-15 at 18 06 43](https://user-images.githubusercontent.com/102244367/173861527-67a6a31a-a529-47a8-b05d-03d69b44a2df.png)

## Tools to run automation tests and work with the emulator

You need to install latest version of [Appium 2 server](https://github.com/appium/appium) and [Appium Inspector](https://github.com/appium/appium-inspector) for run tests locally and being able to connect to your virtual device to work with elements in testing program. More information about them you can find in [Mobile tools to work with framework](https://github.com/Teladoc/acceptance_tests_redesign/wiki/Mobile-tools-to-work-with-framework) page.

## Preparing to work with Appium

1) Find **UDID** of your device.
2) Find **.env** and configure it in project.

* To find **UDID** of your device, run this command in terminal (keep your emulator enabled meanwhile):

```shell
xcrun simctl list
```

<details><summary>Example of booted device</summary><p> 

`I use the hot key (CTRL + F) to quickly find out which device is booted`
![image](https://user-images.githubusercontent.com/102244367/173575195-60f6f071-83c0-4fd3-a0ac-463b9e0b953b.png)

</p>
</details> 

* Follow path below to navigate to **.env**:

```shell
ios/teladoc_member/config/.env
```

Configure your **.env**:

* Step 1: Enter your phone model into **IOS_DEVICE** field.
* Step 2: Enter your iOS version into **IOS_VERSION** on which your phone is working.
* Step 3: Enter your **UDID** of your emulated phone into **IOS_DEVICE_UDID** field which we found by entering command in terminal.

`Also you can edit timeout between new commands by changing NEW_COMMAND_TIMEOUT and API_CLIENT_TIMEOUT fields. This will increase the duration of your session. By default its 120 and 60 seconds. Just add a few zeros to these values.`

![Screenshot 2022-06-14 at 15 19 35](https://user-images.githubusercontent.com/102244367/173576795-240b005e-574d-4151-a9f2-2c167a77a5ee.png)

**iOS emulator can be lanched in two ways:**

1) When you run your iOS test, emulator will be launched automatically.
2) If the emulator does not start automatically you can do it manually (follow step **6** in instruction above)

## Troubleshooting

If you are using M1 MacBook, you might face an issue with launching your IOS autotests, and getting this message, which alerts you about problems starting driver for xcode build:

`xcodebuild failed with code 65` 

It happens, because M1 MacBooks and XCode of version 1.14 are not compatible (for now). In order to fix this you need to previously uninstall XCode 1.14, after that you need to get Xcode 1.13.1. Here is a [repository](https://xcodereleases.com/?scope=release) for older versions of Xcode

**WARNING: don't install Xcode 1.13.1 unless you delete XCode 1.14, cause the following flow won't solve your problem!**

Once you install Xcode 1.13.1, you need to move it manually to Applications (cause you can't get previous versions from App Store).
After this you can face another issue during running your IOS autotests:

`Could not determine iOS SDK version: Could not find path to Xcode by symlinks located in /var/db/xcode_select_link`

First you need to check your path for XCode using this command:

```shell
xcode-select --print-path
```

Your output must be like this:

```shell
/Applications/Xcode.app/Contents/Developer
```

After that execute next commands in your terminal:

```shell
readlink/var/db/xcode_select_link 
```

```shell
sudo xcode-select --reset
```

**restart your Mac**

```shell
readlink /var/db/xcode_select_link
```

This should help you to run your tests properly