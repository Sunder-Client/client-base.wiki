By default, you can create scripts using ES6. This allows for the usage of const, let, and ES6 features. 

**Note**: Arrow functions did not work in my testing, but I'll end up fixing that in the future. 

This uses the nashorn engine bundled with your Java installation. If you receive an error upon trying to load the client and the exception is thrown from the ScriptManager, you have a few solutions:

1. Make sure your java installation supports nashorn. I personally use [Adoptium](https://adoptium.net/) for Java 8.
2. One of your scripts contains an error.

Let's get into some basics.

---

## Creating a script

You need to navigate to your user home directory/<Client Name>/scriptsOnce there, create a new JavaScript file. (ex: `script.js`)

**Note**: It is recommended to use a code editor / IDE. Good ones are [VSC](https://code.visualstudio.com/download) or [Webstorm](https://www.jetbrains.com/webstorm/download/). (Of course you could use notepad / notepad++ but lol)

1. Create a constant for your script. This will be how you can create modules/commands (soon)

Example:
```js
const script = createScript({ name: "Script", authors: ["your name", "another authors username (optional)"]});
```

This is enough for the ScriptManager to recognize that this is a valid script file, but there's no module registration. To do this, add this bit of code.

```js
const module = script.createModule("ModuleName", "MISCELLANEOUS"); // - the second parameter is the enum constant of ModuleCategory
```

Great! You can now start to do things as if you were coding a module.


## Events

You can receive events on the script object or a module object that you created. The available event listener names are: `tick`, `enable`, `disable`

To listen for one of these events, do the following:

```js
// the first parameter can be swapped out for any of the ones listed above
// it is important to note that `event` will be null if the event names are enable or disable
obj.onEvent("tick", function (event) {
  println("This was called in the minecraft tick event");
});
``` 

The name `obj` should be your script or module object.

## Custom methods

Currently, there is one custom method that will allow you to print to that java console named `println`. 

It is used as if you were calling `System.out.println("Hello, World!");`

## Full example

This is an example of a very simple old verus bhop (i dont know if this bypasses i just vaguely remember it)

```js
const script = createScript({
    name: "Funny old verus bhop",
    authors: ["aesthetical"],
    description: "a slow, but working old verus bhop"
});

const MotionUtil = Java.type("wtf.base.client.util.player.motion.MotionUtil");

const funnyShit = script.createModule("OldVerusSpeed", "Movement");
funnyShit.onEvent("tick", function (event) {
    if (MotionUtil.isMoving()) {
        let moveSpeed = 0.36;

        if (mc.thePlayer.onGround) {
            mc.thePlayer.motionY = 0.41999998688697815;
            moveSpeed *= 1.4;
        }

        MotionUtil.setMotion(moveSpeed);
    } else MotionUtil.resetMotion();
});
```