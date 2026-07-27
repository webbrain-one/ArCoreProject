ArCoreProject
==========

ARCore + Unity + MMD (MikuMikuDance) Practice  
**********

## Project Showcase ##  


<center>
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/part1.gif">
</center>  


<center>
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/part2.gif">
</center>


## Background ##

This year, Apple and Google successively released their augmented reality (AR) platforms, ARKit and ARCore, which have significantly lowered the barrier to mobile AR development. Mobile AR is also a key direction for future development. Coincidentally, the company held a Hackathon event, which I took as an opportunity to learn and practice with ARCore, documenting the process and the problems encountered.

> Note: Since the Android ARCore SDK was just released, Google has not implemented wide device compatibility. Currently, it only supports the following models: Google Pixel, Google Pixel XL, Samsung Galaxy S8 (SM-G950U, SM-G950N, SM-G950FD, SM-G950FD, SM-G950W, SM-G950U1), and requires Android SDK 7.0 or higher.  

<center>
    <img src="https://diycode.b0.upaiyun.com/photo/2017/2574accef8d283da1ce2139673219d20.png">
</center>  

## Implementation Process ##

- **Basic Services**: Debug the phone (must be one of the supported models above) and install [arcore-preview.apk](https://github.com/google-ar/arcore-android-sdk/releases/download/sdk-preview/arcore-preview.apk) as a basic service. After installation, a Tango Core service will appear in the applications. Enable Developer Options and turn on USB Debugging mode.

- **Environment Setup**: Download and install [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), [Android SDK (can be installed via Android Studio or a standalone SDK Manager)](https://developer.android.com/studio/index.html), and the latest [Unity Beta version](https://unity3d.com/cn/unity/beta?_ga=2.92421332.833162943.1512107097-1081327587.1507388747) (Version 2017.3.0b4 was used in this environment). Import the ARCore SDK project into Unity (```git clone https://github.com/google-ar/arcore-unity-sdk.git```) and modify relevant settings; refer to [Getting Started with Unity](https://developers.google.com/ar/develop/unity/getting-started).  
Pitfall: Ensure you are using the latest Beta version of Unity, not the official release.  
<center>
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/init-arcore-project.png">
</center>  

<center>
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/build-settings.png">
</center>

- **MMD4Mecanim Plugin**: Import the MMD4Mecanim plugin into Unity (MMD4Mecanim_Beta_20150508 was used in this environment); refer to [Breaking the Dimension Wall with Google ARCore](https://zhuanlan.zhihu.com/p/29026662).  
Pitfall: An older version of the MMD4Mecanim plugin is required; modify relevant code according to the error prompts.  

<center>
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/MMD4Mecanim.png">
</center>

- **MMD Models**: Import MMD models into Unity to generate fbx files; refer to [Step-by-Step Guide to Importing MMD Models into Unity](http://www.bilibili.com/video/av3687730/). Switch the model Rig mode to Legacy.  
Pitfall: When importing MMD models on Mac using Unity 2017.3.0b4 + MMD4Mecanim_Beta20150508, the colors appeared significantly incorrect. Later, importing on Windows using Unity 5.3.2f1 + MMD4Mecanim_Beta20150508 worked perfectly. Exporting as a unitypackage then allowed for a successful import into Mac Unity.

<center>
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/mmd.png">
</center>

- **Audio**: Drag the xxx.fbx file into the Scenes. In the right menu, select Add Component > Audio > Audio Source and drag the audio file into the AudioClip slot. In the left menu, rename the imported MMD model and drag it back to its original position; this will generate an xxx.prefab file. Drag the generated xxx.fbx file to replace the Andy Android Prefab in the ExampleController, then build & run.  

<center> 
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/mmd-audio.png">
</center>  

<center>
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/mmd-replace.png">
</center>

- **Shadows**: First, add a light source. Select Environmental Light in the Scenes left menu, then Add Component > Rendering > Light. Set Type to Directional, Shadow Type to Soft Shadows, lower the Strength slightly, set Resolution to Very High Resolution, and adjust the position of the light source. Add [ARCoreUtils](https://github.com/jonas-johansson/ARCoreUtils), place the Neustone folder in the project Assets directory, drag ARSurfaceManager.prefab from Neustone > ARCoreUtils into the Scenes, then build & run.  
Pitfall: If shadows still do not appear, adjust the brightness and direction of the light source. You can try modifying the Shader of the materials in the project's MMD > Materials folder. Select the material and in the right menu, choose Shader > ARCore > DiffusWithLightEstimateion. Some materials might display abnormally after modification; change only the materials that do not cause issues to DiffusWithLightEstimateion, then build & run.  

<center>
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/ARCoreUtil.png">
</center>  

<center>
    <img src="https://github.com/123lxw123/ArCoreProject/blob/master/source/materials-shader.png">
</center>

- **Motion Blur**: To make the model look more realistic during camera movement, motion blur effects need to be added; refer to [PostProcessing Quickstart](https://github.com/Unity-Technologies/PostProcessing/wiki/(v2)-Quickstart).
