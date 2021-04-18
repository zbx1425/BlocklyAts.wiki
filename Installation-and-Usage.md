## Target Audience
This tool is helpful when you need to create a plugin for a minor but special function.

This tool is not optimized for creating plugins on large scale, and one may find it difficult to use when implementing complex functionality. In that circumstance, programming in C++/C#, or using a general plugin will still be the best way to achieve the goal.

## Prerequisite
- **Mandatory:** Microsoft .NET Framework 4.6.2 or above ([Click to download](https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net48-web-installer))
- *Strongly Recommended:* Microsoft Edge WebView2 Runtime ([Click to download](https://go.microsoft.com/fwlink/p/?LinkId=2124703))
- Microsoft Visual Studio is **not required**. BlocklyAts does not rely on it to compile DLLs.

## Installation
Download [BlocklyAts.zip](https://hub.fastgit.org/zbx1425/BlocklyAts/releases/latest/download/BlocklyAts.zip), and extract its contents to a place of your convenience. No installation is required.  

## Tips
- You can find an example project inside the "example" folder.
- Press Shift to see some of the hotkeys.
- Always assign a value to all your variables in the "when plugin loads" or "initialization" event.
- **Please read [this article](https://github.com/zbx1425/BlocklyAts/wiki/Important-Tips)** for more important tips about the internal implementations and frequent problems in BlocklyAts and the BVE ATS plugin interface.

## Troubleshooting
If you encountered "is not modern enough for BlocklyATS to run" error message, or experienced some lag, please try downloading Microsoft Edge WebView2 Runtime listed above.

This project is currently in beta, so please expect glitches.  
Please report any bug you encountered via [Github Issue](https://github.com/zbx1425/BlocklyAts/issues) or [to my email](mailto: support@zbx1425.cn).

## Distributing Compiled Results
- Windows x86/x64 DLL  
Please prompt your players that they must install [Microsoft Visual C++ Redistributable for Visual Studio 2015, 2017 and 2019](https://support.microsoft.com/en-in/help/2977003/the-latest-supported-visual-c-downloads) before using the plugin. For example, [Instructions about VC++ at bve-autopilot](https://github.com/magicant/bve-autopilot/releases/tag/v1.13)
- .Net Assembly  
No special requirements.

## Bug Report
This project is currently in beta, so please expect glitches.  
Please report any bug you encountered via [Github Issue](https://github.com/zbx1425/BlocklyAts/issues) or [to my email](mailto: support@zbx1425.cn).