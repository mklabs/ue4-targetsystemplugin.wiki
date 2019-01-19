Setting up the Target System plugin should be straightforward. This page intends to describe the installation process as well as the project setup to enable targeting in your scene / level.

Video of installation and setup: https://youtu.be/CCXxvzHVPIQ

## Installation

### From the Marketplace

Subscribe to [https://www.unrealengine.com/marketplace/target-system-component-plugin](https://www.unrealengine.com/marketplace/target-system-component-plugin), and Hit the button "Install in the Engine" button from the Vault. Then, ensure the plugin is enabled for your project.

### Manual Installation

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

To change the target lock on widget, simply define a new Widget for `TargetLockedOnWidgetClass` option.

![target_lockon_widget_select](https://user-images.githubusercontent.com/113832/50560793-7d04af00-0d04-11e9-895c-51d6afd07cf2.PNG)

The result should be a bit nicer on the screen:

![target_lockon_with_widget](https://user-images.githubusercontent.com/113832/50560841-fc927e00-0d04-11e9-8132-75ee015ff57a.PNG)

If the relative location of the widget needs to be changed, you can do so with `TargetLockedOnWidgetRelativeLocation` vector option, namely with the Z axis to make it lower or higher relative to the root component of the targeted actor.

If you decide to change the `TargetLockedOnWidgetClass` widget with a custom one, the `TargetLockedOnWidgetDrawSize` could be changed as well.

## 4. Switch Targets with Axis Input

Switching targets can be done with Axis input, either with mouse or gamepad input. To do so, you need to bind the "Turn" input action for both mouse / gamepad (or only the ones that you're interested in switching targets with) with `TargetActorWithAxisInput` method which takes `AxisInput` as a parameter:

![target_actor_with_axis_input](https://user-images.githubusercontent.com/113832/50560927-e3d69800-0d05-11e9-9aea-41cec36c47e9.PNG)

Doing this should allow you to switch targets, either to the right or left, based on Mouse or Gamepad stick axis inputs.

Note that the `StartRotatingThreshold` option (by default set to 1.5) is used to determine when the switching should happen. Lower this value is, easier it will be to switch to new target on right or left.

## 5. Setup TargetSystemTargetableInterface

This step is optional, but lets you further define when and how an Actor should be targetable. It can be handy to prevent the Actor from being targeted if it is dead or depending on another state.

First, you should add the interface to the `TargetableActors`:

![interface_add](https://user-images.githubusercontent.com/113832/50561122-0ec1eb80-0d08-11e9-9110-015492c462ef.PNG)

![interface_added](https://user-images.githubusercontent.com/113832/50561123-0f5a8200-0d08-11e9-886e-26634fb52d50.PNG)

In this setup, this is simply done on the same `ThirdPersonCharacter` blueprint, because that's the Actor we're targeting in this demo.

This interface lets you implement a single method: `IsTargetable`

By default, on the left, under the `My Blueprint` section, you should see: 

![interface_functions](https://user-images.githubusercontent.com/113832/50561124-0f5a8200-0d08-11e9-9d68-2bab9b0572ec.PNG)

with the `IsTargetable` method, which is a pure function that returns a boolean, defining whether or not this Actor should be targeted.

![interface_is_targetable](https://user-images.githubusercontent.com/113832/50561125-0f5a8200-0d08-11e9-8f3b-ad327371f88c.PNG)

By default, it returns false making this actor no longer targetable.

You can and you should implement this method with your custom logic. For the purpose of this guide, we're going to bind this return value with a simple boolean that represent the `IsAlive` state of this actor:

![inteface_is_targetable_with_alive_bool](https://user-images.githubusercontent.com/113832/50561121-0ec1eb80-0d08-11e9-9eb1-2cae5bab0499.PNG)

Then, setting this `IsAlive` boolean to true or false in your gameplay logic should determine if this actor is an actor that can be targeted. 