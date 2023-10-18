**All what you have to do is:**

* Install fresh version of [Android Studio](https://developer.android.com/studio).
* Add preferred Android simulator to Android Studio

### How to create your Android device in emulator

1) Open your Android Studio and click on "New project" button.

![Screenshot 2022-06-10 at 13 31 50](https://user-images.githubusercontent.com/102244367/173047659-716636fd-c7c1-4d89-8db0-73e8e85eb045.png)

2) Select **Phone and Tablet** in left column and tap on **Next** button.

![Screenshot 2022-06-10 at 13 36 41](https://user-images.githubusercontent.com/102244367/173048048-5d1fbe50-8d7d-4088-8a39-06815d01c299.png)

3) Rename your project and/or choose SDK. After that click on **Finish** button.

![Screenshot 2022-06-10 at 13 44 36](https://user-images.githubusercontent.com/102244367/173049098-9c7f7438-51be-4bd3-a05e-75ff4af94e41.png)

4) Wait until your project will load all preference. After that you can manage your SDK or Devices. 

`You can find Device Manager button in top navigation bar (1 on screenshot) or in right side of you project (2 on screenshot)`

![Screenshot 2022-06-10 at 13 48 43](https://user-images.githubusercontent.com/102244367/173050293-f4b85e26-867a-49ad-9930-02e018bc015c.png)

#

<details><summary>5. (Optional. Drop-down instruction) Install/choose another SDK</summary><p> 

Click on **SDK Manager** button in top navigation bar.

![Screenshot 2022-06-10 at 13 54 38](https://user-images.githubusercontent.com/102244367/173050588-07596332-7493-41bc-89e7-5b99e3735735.png)

# Select checkbox in front of Android version and click on **OK** button. It will start downloading new components. 

![Screenshot 2022-06-10 at 14 05 06](https://user-images.githubusercontent.com/102244367/173837082-c94f8486-acf7-4ef5-b6e6-7d37bed68245.png)

Click **Finish** when your downloading was done. 

![Screenshot 2022-06-10 at 14 07 11](https://user-images.githubusercontent.com/102244367/173052350-2cad1f21-bc87-4b4d-a500-b2eb471303ab.png)

</p>
</details> 

#

6) To create your device open **Device Manage** and click **Create Device**. You will be redirected on Virtual Device Configuration window. Select phone which you want to use(Example: Pixel XL) and click on the **Next** button. After that you will be able to select/download any Android version for your phone(Example: R - Android 11.0). Click **NEXT** button if you are done with.

![Screenshot 2022-06-10 at 14 14 13](https://user-images.githubusercontent.com/102244367/173053463-07f41d83-000c-4493-a71e-12b7cc8706bc.png)

<details><summary> If there is no reuqired device in the list, yo can create custom device</summary><p> 

## How to create a custom device in Android Studio

  When you are on **Virtual Device Configuration** window. Click on the **New Hardwire Profile** button and go to the **Hardware Configuration** window.

  ![Screenshot 2022-06-10 at 13 48 43](https://user-images.githubusercontent.com/109666425/188986289-d48761ed-ef6a-4e04-8928-34094a09c255.png)

  Print your device's name and fill in all the required specifications and press **Finish** button.
  ![Screenshot 2022-06-10 at 13 48 43](https://user-images.githubusercontent.com/109666425/189119038-a9459b48-2bca-482b-b757-fbf1506b46e9.png)

  <details><summary>(Optional. Add skin to your device)</summary><p>
  You can add a skin to your Custom Device:

  1. Download archive with required skin to your machine (for Samsung devices you can use [official site])(https://developer.samsung.com/galaxy-emulator-skin/)
  2. Unzip that archive to /Applications/Android Studio/Contents/plugins/android/resources/device-art-resources
  3. Click on the **...** button on the **Device Section** on the **Hardware Configuration** window.

  ![Screenshot 2022-06-10 at 13 48 43](https://user-images.githubusercontent.com/109666425/188989765-d95c9350-1fea-4e7c-abb1-e7310e2427da.png)

  4. Select unziped folder from step 2 exp: /Applications/Android Studio/Contents/plugins/android/resources/device-art-resources/Galaxy_S21
  ![Screenshot 2022-06-10 at 13 48 43](https://user-images.githubusercontent.com/109666425/189118681-85331d36-2abb-40c6-a761-5782ea451ab9.png)

  </p>
  </details>

</p>
</details>


7) On AVD page you can optionally give name to your emaluted device, change amount of pixels, change Android version etc. After you finish with - just click **Finish** button and your device will be added in **Device manager**.

## Tools to run automation tests and work with the emulator

You need to install latest version of [Appium Server GUI(Desktop)](http://appium.io/) and [Appium Inspector](https://github.com/appium/appium-inspector) for run tests locally and being able to connect to your virtual device to work with elements in testing program. More information about them you can find in [Mobile tools to work with framework](https://github.com/Teladoc/acceptance_tests_redesign/wiki/Mobile-tools-to-work-with-framework) page.

## Preparing to work with Appium

1) Launch your emulator.
2) Find **.env** and configure it in project.

To launch your **emulator** you have to run Android Studio, open **Device Manager** and click on green triangle near your device.

Follow path below to navigate to **.env**:
```shell
android/teladoc/config/.env
```
Configure your **.env**

* Step 1: Enter your phone name into **ANDROID_DEVICE** field.
* Step 2: Enter your Android version into **ANDROID_VERSION** field.

`Also you can edit timeout between new commands by changing NEW_COMMAND_TIMEOUT and API_CLIENT_TIMEOUT fields. This will increase the duration of your session in Debug. By default its 120 and 60 seconds. Just add a few zeros to these values.`

![Screenshot 2022-06-15 at 17 08 14](https://user-images.githubusercontent.com/102244367/173848247-55b044c1-f55e-44b6-bede-ad3c481c5e86.png)

## Installing testing application on your emulator
* You have to build application on [Jenkins automation apps building](https://ci.intouchhealth.io/tdh-qa-primary-01/job/automation_apps_building/)
* Android application will not be installed automatically on your device and repository. So you have to build/download testing application and put it in `applications` folder by using this path:
```shell
android/teladoc/applications/app_version.apk
```

And install it manually by dragging and dropping it into your emulator according to this record.

![apk-setup](https://user-images.githubusercontent.com/102244367/173511313-b4df7627-4b0c-444a-a243-2ca93d921019.gif)

