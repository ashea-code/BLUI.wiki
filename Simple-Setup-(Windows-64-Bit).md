Welcome! Thanks for trying out BLUI! 

This will show you how to prepare your project for BLUI and your editor.

Let's get started! 


## Create a new project

Create a new C++ project to get started, you can also use an existing C++ based project or project that has had code added to it.

***

![](https://cloud.githubusercontent.com/assets/1334174/6082852/40f57c6c-adf2-11e4-94b4-70424a4d031c.PNG)

Then open the directory that contains your project. Using the "Show in Folder" context option.

Ensure you have a `Plugins` folder! If not, just make one.

***

![](https://cloud.githubusercontent.com/assets/1334174/6082879/73d9dbfa-adf2-11e4-8574-a0d354ad4596.PNG)

Now you need to grab the latest release of BLUI form the [Releases Page](https://github.com/AaronShea/BLUI/releases)!

And copy the `BLUI` folder in the zip archive into your project's `Plugins` Directory

**IMPORTANT!**
**Copy** the files located inside the `shipping` folder to your Unreal Engine binaries folder (such as `C:\Program Files\Unreal Engine\4.6\Engine\Binaries\Win64`) 

This allows the BLUI process to run with the Editor

**You must now REGENERATE your Visual Studio project file either form within the editor or from the windows context menu**


***

## C++ Requirements

We have to make some modifications to your project's C++ source code. Firstly, open up your Visual Studio project and locate your Build.cs file.

Add the line

```c#
PublicDependencyModuleNames.Add("Blu");
```

![](https://cloud.githubusercontent.com/assets/1334174/6082969/53e152dc-adf3-11e4-8577-e03c59ab1193.PNG)

The file should look like the image above. 

Build your solution.

***

Next, we need to override the game mode's default tick function, to tick the CEF runtime loop.

Locate the header and cpp files of your game mode:

![](https://cloud.githubusercontent.com/assets/1334174/6083009/9bcad0aa-adf3-11e4-822d-74e565c8b4b6.PNG)

### Header

Add the following function declaration to your game mode class header:

```C++
void Tick(float DeltaTime) override;
```

It should now look like:

![](https://cloud.githubusercontent.com/assets/1334174/6083020/ba903692-adf3-11e4-9a9b-e13f4c1587a3.PNG)

### CPP file

Now we need to add the actual function to the cpp file. **NOTE** we also must add a new header include:

```C++
#include "Blu/Public/BluManager.h"
```

Then add the function:

```C++
void ATestProjectGameMode::Tick(float DeltaTime)
{

	BluManager::doBluMessageLoop();
	Super::Tick(DeltaTime);

}
```

![](https://cloud.githubusercontent.com/assets/1334174/6083025/bbf3ceae-adf3-11e4-8e02-960eee0c6248.PNG)


And that's it! Build your solution and we can move on!


***


## Example HUD

The BLUI 1.0 release comes with an ExampleHUD blueprint file. Go ahead and copy that over into your content directory:

![](https://cloud.githubusercontent.com/assets/1334174/6083126/6352709c-adf4-11e4-9234-8de743c18f6b.PNG)


BLUI requires you have at least once ONE material that it can work with. So go ahead and create a new **material** in your content browser.

You have do add a `Param2D` node, and set it as the base color. The name of the parameter has to be `BluTexture`

See below:

![](https://cloud.githubusercontent.com/assets/1334174/6083165/aa8d9234-adf4-11e4-9a05-adb5162f5e10.PNG)
![](https://cloud.githubusercontent.com/assets/1334174/6083173/b3891d86-adf4-11e4-9a8c-08497fe4e4a7.PNG)

### Using ExampleHUD

Open up the ExampleHUD blueprint in editor, and take a look at the event graph. Example HUD is already wired up to work with mouse and keyboard input from the UMG widget. It's recommended you start out using Example HUD until you get more familiar with BLUI.

We have to tell ExampleHUD which material to use, so select it under the `Set Base Material` node:

![](https://cloud.githubusercontent.com/assets/1334174/6083229/0dc76186-adf5-11e4-9dff-585677aa9236.PNG)

Next, set the `default URL` to something of your choice!

![](https://cloud.githubusercontent.com/assets/1334174/6083252/364b3aec-adf5-11e4-9c8e-025d43700a29.PNG)

Save and compile the ExampleHUD blueprint.

***

Let's open up the **level blueprint** and add a new instance of ExampleHUD to the viewport...

![](https://cloud.githubusercontent.com/assets/1334174/6083295/73056fac-adf5-11e4-8ada-64a8716264fa.PNG)

Now, run the game in editor, and see the magic happen!

***

### Power to stand out!

![](https://cloud.githubusercontent.com/assets/1334174/6083273/50abfcaa-adf5-11e4-8261-b4aa2e567e41.PNG)