Setting up the Target System plugin should be straightforward. This page intends to describe the installation process as well as the project setup to enable targeting in your scene / level.

## Installation

Download the latest `TargetSystem.zip` pre-built plugin zip from the [Release page](https://github.com/mklabs/ue4-targetsystemplugin/releases), and drop the content in your project's `Plugins` folder. Then, load up Unreal Editor, check the Plugins page and see if `TargetSystem` plugin is enabled.

## Setup

To make things easier, you should start your project with a Third Person Blueprint template. That being said, setting up this plugin to work on an existing project should be the same process and as easy to setup.

The plugin comes with 3 Classes:

- `TargetSystemComponent`: This is the main class, which is an Actor Component and should be attached to your PlayerCharacter blueprint.
- `TargetSystemLockOnWidget`: This is a UUserWidget which is used by default to attach a widget component on an Actor when targeting is enabled. You can and should override this component with the `TargetLockedOnWidgetClass` option. Note that the plugin includes a Widget Blueprint (`WBP_LockOn`) with a simple Target Lock On image which should be a little nicer on the screen.
- `TargetSystemTargetableInterface`: A simple interface you can use on your targetable actors to enable or prevent the targeting on this specific Actor. It has a single method `IsTargetable` which return false by default, and can be overridden to plug-in your custom logic to prevent the targeting for this Actor (like an `IsAlive` state, or if the health of this character is > 0).

### 1. Attach the TargetSystemComponent

The first step is to attach the `TargetSystemComponent` UActorComponent to your Player Character. In the Third Person Blueprint template, you can do so with `ThirdPersonCharacter` Blueprint.

**Add the component to your Blueprint**

![add_component](https://user-images.githubusercontent.com/113832/50560534-429a1280-0d02-11e9-88bc-070aa75fa446.png)

![added_component](https://user-images.githubusercontent.com/113832/50560535-429a1280-0d02-11e9-901c-912ed6d57cc0.png)

**Options**

![options](https://user-images.githubusercontent.com/113832/50560589-b3412f00-0d02-11e9-9603-84ce70a98bdb.png)

- `float MinimumDistanceToEnable`: The minimum distance to enable target locked on.
- `TSubclassOf<AActor> TargetableActors`: The AActor Subclass to search for targetable Actors.
- `TSubclassOf<UUserWidget> TargetLockedOnWidgetClass`: The Widget Class to use when locked on Target. If not defined, will fallback to a Text-rendered widget with a single O character.
- `float TargetLockedOnWidgetDrawSize`: The Widget Draw Size for the Widget class to use when locked on Target.
- `float BreakLineOfSightDelay`: The amount of time to break line of sight when actor gets behind an Object.
- `float StartRotatingThreshold`: Lower this value is, easier it will be to switch new target on right or left.
- `bool ShouldControlRotationWhenLockedOn`: Whether or not the character rotation should be controlled when Target is locked on. If true, it'll set the value of bUseControllerRotationYaw and bOrientationToMovement variables on Target locked on / off. Set it to true if you want the character to rotate around the locked on target to enable you to setup strafe animations.
- `FVector TargetLockedOnWidgetRelativeLocation`: The Relative Location to apply on Target LockedOn Widget when attached to a target.

## 2. Setup a bind to Target a new Actor

Once the `TargetSystemComponent` is attached, you can setup a new bind to call the `TargetActor` function. This is the main function to call to target the nearest targetable actor (as defined by `TargetableActors` option) from your main character.

![tab_to_target_actor](https://user-images.githubusercontent.com/113832/50560662-5003cc80-0d03-11e9-83b4-2777dd182e14.PNG)

Once done, you can hit the Play button and see if it works.

![target_lockon_default](https://user-images.githubusercontent.com/113832/50560754-357e2300-0d04-11e9-8cb1-02c616ba9f82.PNG)

## 3. Setup the TargetLockedOnWidgetClass option

By default, when the `TargetLockedOnWidgetClass` is not defined, the system will fallback to a custom and basic `UUserWidget` with a single capital "O" letter, which is pretty ugly. Included in this plugin, there is a `WBP_LockOn` widget blueprint you can use instead of the default widget. It is a simple UMG widget with a basic Target LockOn icon.
