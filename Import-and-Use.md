## Step 1: Import the local package

* Go to the page of the [latest release](https://github.com/Grisgram/gml-commandline/releases/latest).
* Download the `CommandLineArgs.yymps` file
* Open your _GameMaker Project_
* Select `Tools -> Import Local Package` and choose the downloaded file
* A Folder `CommandLineArgs` appears in your _Asset Browser_

## Step 2: How to use the code

There are two possible points in time, where you can use the code:

1. In a global scope during initialization
2. In a function or a _Create_ event of any object (like your global GameController, if you have one)

In global scope, if you write code outside of any function, in a script file, you have no control over the _initialization order_ of your scripts. You simply don't know, "who will run first".

As the _CommandLineArgs_ library offers a global variable through a macro (`ARGS`), you have no chance, to know, whether this variable is already initialized or not.

For this case, the library offers another macro, `ENSURE_ARGS` which you should call before accessing the `ARGS` macro.

A short example, for better understanding:
```gml
// global scope, outside of any function
// this will run before the first room, when everything is initalized

ENSURE_ARGS;
if (ARGS.has_option("fullscreen"))
   window_set_fullscreen(true);

```

> [!TIP]
> The `ENSURE_ARGS` macro only needs to be called, when running in _global scope_. If you analyze your commandline arguments in the _Create_ event of any controller object, it is guaranteed, that the `ARGS` global already has a value and the commandline has been analyzed.

---

Now find out, how to use the `ARGS` class in the [[Functions]] page.