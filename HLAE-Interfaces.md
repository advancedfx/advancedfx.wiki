# Command Line Parameters

Attention: Command line parameters are totally **case sensitive**!

## Examples

### CS:GO Launcher

```
hlae.exe -csgoLauncher -noGui -autoStart -csgoExe "C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\csgo.exe" -mmcfgEnabled true -mmcfg "C:\Users\Username\Desktop\mmcfg" -gfxEnabled true -gfxWidth 1280 -gfxHeight 720 -gfxFull false -customLaunchOptions "-console +echo \"Hello World\""
```


### AfxHookGoldSrc (Half-Life 1 / Counter-Strike 1.6 / ...)

```
hlae.exe -afxHookGoldSrc -noGui -autoStart -gamePath "C:\Program Files\Steam\steamapps\common\Half-Life\hl.exe" -modification cstrike -gfxWidth 640 -gfxHeight 480 -customCmdLine "+toggleconsole +echo \"Hello World\""
```

### CustomLoader

```
hlae.exe -customLoader -noGui -autoStart -hookDllPath "C:\path-to-hlae-folder\AfxHookSource.dll" -programPath "C:\Program Files\Steam\SteamApps\common\Counter-Strike Global Offensive\csgo.exe" -cmdLine "-steam -insecure +sv_lan 1 -window -console -game csgo +echo \"Hello World\""
```

## <tt>-csgoLauncher</tt>

This command line parameter enables the following command line parameters, which are _optional_, meaning if not set the default value is used (which is either the user's saved setting or if the user made no changes the factory setting).
Specifying a parameter will overwrite the user's own settings in her/his config file.

The parameters pretty much reflect the available options in the Launch CS:GO dialog.

* **<tt>-autoStart</tt>** : If set HLAE will automatically launch CS:GO with the specified settings.
* **<tt>-noGui</tt>**: If set HLAE will only carry out the requested operation(s) and exit without showing the HLAE GUI. The process exit code 0 indicates no failure so far, any other exit code means a failure happened.
* **<tt>-csgoExe &lt;String&gt;</tt>** : Sets the following string as path to use for the csgo.exe to be launched.
* **<tt>-mmcfgEnabled &lt;Boolean&gt;</tt>** : Whether to enable usage of <tt>mmmCfg</tt> or not.
* **<tt>-mmcfg &lt;String&gt;</tt>** : location of the movie making config parent folder
* **<tt>-gfxEnabled &lt;Boolean&gt;</tt>** : Whether to enable usage of <tt>-gfxWidth</tt>, <tt>-gfxHeight</tt>, <tt>-gfxFull</tt> or not.
* **<tt>-gfxWidth &lt;UInt16&gt;</tt>** : Width of the resolution.
* **<tt>-gfxHeight &lt;UInt16&gt;</tt>** : Height of the resolution.
* **<tt>-gfxFull &lt;Boolean&gt;</tt>** : Whether to use fullscreen (true) or windowed mode (false).
* **<tt>-avoidVac &lt;Boolean&gt;</tt>** : Whether to add launch options that help avoding VAC bans (true) or not (false). **You should not specifiy this option at all** or if you really want to then set it to true, otherwise you might risk VAC bans.
* **<tt>-customLaunchOptions &lt;String&gt;</tt>** : the following string is added to the custom launch options which are passed to the game executable (csgo.exe).

## <tt>-afxHookGoldSrc</tt>

This command line parameter enables the following command line parameters, which are _optional_, meaning if not set the default value is used (which is either the user's saved setting or if the user made no changes the factory setting).
Specifying a parameter will overwrite the user's own settings in her/his config file.

The meaning of these parameters is covered in [[GoldSrc:Render Settings]] and [[GoldSrc:First Steps]]

* **<tt>-autoStart</tt>** : If set HLAE will automatically launch AfxHookGoldSrc with the specified settings.
* **<tt>-noGui</tt>**: If set HLAE will only carry out the requested operation(s) and exit without showing the HLAE GUI. The process exit code 0 indicates no failure so far, any other exit code means a failure happened.
* **<tt>-gamePath &lt;String&gt;</tt>** : Sets the following string as path to use for the hl.exe to be launched.
* **<tt>-modification &lt;String&gt;</tt>** : modification to use, i.e. cstrike
* **<tt>-customCmdLine &lt;String&gt;</tt>** : the following string is added to the custom launch options which are passed to the game executable (hl.exe).
* **<tt>-gfxForce &lt;Boolean&gt;</tt>** : Whether to force resoultion or not (can be true/false).
* **<tt>-gfxWidth &lt;UInt16&gt;</tt>** : Width of the resolution.
* **<tt>-gfxHeight &lt;UInt16&gt;</tt>** : Height of the resolution.
* **<tt>-gfxBpp &lt;Byte&gt;</tt>** : Bit depth, can be 16/24/32.
* **<tt>-forceAlpha &lt;Boolean&gt;</tt>** : Whether to force support of 8-bit alpha channel or not.
* **<tt>-optimizeDesktopRes &lt;Boolean&gt;</tt>** : This doesn't have any effect atm.
* **<tt>-optimizeVisibilty &lt;Boolean&gt;</tt>** : Whether the game window visibility shall be optimized or not during recording (TOPMOST window if true and stuff like that), can be true/false).
* **<tt>-fullScreen &lt;Boolean&gt;</tt>** : Whether to launch the game in fullscreen or not.
* **<tt>-renderMode &lt;Byte&gt;</tt>** : 0 - Standard, 1 - FrameBuffer Object, 2 - Memory DC

## <tt>-customLoader</tt>

This command line parameter enables the following command line parameters, which are _optional_, meaning if not set the default value is used (which is either the user's saved setting or if the user made no changes the factory setting).
Specifying a parameter will overwrite the user's own settings in her/his config file.

* **<tt>-autoStart</tt>** : If set HLAE will automatically launch the CustomLoader with the specified settings.
* **<tt>-noGui</tt>**: If set HLAE will only carry out the requested operation(s) and exit without showing the HLAE GUI. The process exit code 0 indicates no failure so far, any other exit code means a failure happened.
* **<tt>-hookDllPath &lt;String&gt;</tt>** : Sets the following string as path to use for the DLL to be injected into the process. Since HLAE 2.26.3 it is possible to use this switch multiple times, injection will happen in left to right (reading direction) order.
* **<tt>-programPath &lt;String&gt;</tt>** : Sets the following string as path to use for the program (i.e. csgo.exe) to be launched.
* **<tt>-cmdLine &lt;String&gt;</tt>** : the following string is added to the launch options which are passed to the program executable (i.e. csgo.exe).

# IHlaeRemote_1

IHlaeRemote_1 is a .NET remoting interface exposed by the hlae.exe in order to allow i.e. DemoPlayers to control HLAE a bit.

For security reasons this interface
* is only exposed when HLAE is launched as follows: <tt>hlae.exe -ipcremote</tt>
* is exposed through the IPC (Inter Process Communication) channel only, limiting the availability to the localhost (for security reasons).

Example code for the client can be found below.

## .NET 4.0 Microsoft Visual C# example code

```
// Program.cs - Half-Life Advanced Effects remoting example

// Last changes:
// 2010-06-29 by dominik.matrixstorm.com
//
// First changes:
// 2008-11-02 by dominik.matrixstorm.com

// Compiling:
//
// This example is meant to be built as C# console appication.
// In order for it to compile you need to add a 
// System.Runtime.Remoting framework reference.


// Description:
//
// This example is made from various MSDN Library samples, for more
// information about .NET remoting see here:
// .NET Remoting
// http://msdn.microsoft.com/en-us/library/72x4h507.aspx


using System;
using System.Runtime.Remoting;
using System.Runtime.Remoting.Channels;
using System.Runtime.Remoting.Channels.Ipc;


namespace hlae {
namespace remoting {


// IHlaeRemote_1 ///////////////////////////////////////////////////////////////

/// <summary>
/// Old HLAE remoting interface, i.e used by COL DemoPlayer.
/// </summary>
/// <remarks>Make sure this is defined in the correct namespaces
/// so that it will resolve to hlae.remoting.IHlaeRemote_1.</remarks>
public interface IHlaeRemote_1
{
    /// <summary>
    /// Indicates if the interface is deprecated (meaning if it will
    /// go away in the future.
    /// </summary>
    /// <returns>True if deprecated, false otherwise.</returns>
	bool IsDeprecated();

    /// <summary>
    /// Retrieves user's custom launch arguments from the launcher options.
    /// </summary>
    /// <returns>Null on error, otherwise customargs set by user.</returns>
	String GetCustomArgs();

    /// <summary>
    /// Launches the engine.
    /// </summary>
    /// <returns>False on error, otherwise true.</returns>
	bool Launch();

    /// <summary>
    /// Launches the engine.
    /// </summary>
    /// <param name="OverrideCustomArgs">
    /// Replaces the user's default CustomArgs, also see GetCustomArgs.
    /// </param>
    /// <returns>False on error, otherwise true.</returns>
	bool LaunchEx(String OverrideCustomArgs);
}


} // namespace remoting {
} // namespace hlae {


namespace HlaeRemote {

// Program /////////////////////////////////////////////////////////////////////

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine(
            "Note: This example assumes the user has made his or her default HLAE Launcher"
            +" settings already (path to game etc.) and that the game has not been launched yet."
        );
        Console.WriteLine( "Launch \"hlae.exe -ipcremote\" and press [ENTER] to continue" );
	    Console.ReadLine();

	    IpcChannel channel = new IpcChannel();
	    ChannelServices.RegisterChannel(channel, false);

	    // Instead of creating a new object, this obtains a reference
	    // to the server's single instance of the ServiceClass object:
	    hlae.remoting.IHlaeRemote_1 myremote = (hlae.remoting.IHlaeRemote_1)Activator.GetObject(
		    typeof(hlae.remoting.IHlaeRemote_1),
		    "ipc://localhost:31337/Hlae.Remote.1"
	    );

	    try
	    {
		    // check if the interface is current or if it is deprecated (will be removed or replaced soon):
		    if(myremote.IsDeprecated())
		    {
			    Console.WriteLine("WARNING: This program uses a deprecated interface, please tell the author to update to the new interface version.");
		    }

		    // get the users customargs:
		    String customArgs = myremote.GetCustomArgs();

		    Console.WriteLine("Users current CustomArgs are: {0}", customArgs); 

		    // Let's append s.th. to the user's custormargs:
		    // For this example we will append s.th. that we'll be able to read in the console later.
		    // Please note: some HLAE hooks might not yet be in place when those commands get executed!
		    customArgs += " +echo HelloWorldFromRemoting";

		    Console.WriteLine( "Launching with overriden new CustomArgs: {0}", customArgs); 

		    // Launche the game:
		    if(!myremote.LaunchEx(customArgs))
		    {
			    Console.WriteLine("ERROR: HLAE Failed launching.");
		    } else {
			    Console.WriteLine("HLAE didn't report any problem when launching.");
		    }

		
	    }
	    catch (Exception ex)
	    {
		    Console.WriteLine( String.Format("Exception of type: {0} occurred.", ex.ToString()) );
		    Console.WriteLine( "Details: {0}", ex.Message );
	    }
    }
}

} // namespace HlaeRemote {
```
