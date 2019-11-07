Welcome to the HelloVulkanSDL wiki!

Hi this is Tadd (temporarily writing this very informally) and I realize that my Build Instructions on the front page are terrible.

The intermixed Mac and Windows steps need to be separated into separate pages.  This has been done with the Mac Build Instructions, now appearing in `Xcode/README.md`.  The same will be done for `VisualStudio/README.md` soon and the front page cleaned-up.

The Mac steps used to be confusing (but should be fixed now), because while SDL provides `.dmg` downloads containing `.framework` files, they only support MacOS.  This project supports iOS too.  Therefore, you really need to download the Source for both SDL and SDL_image, then build iOS Frameworks using the Xcode projects in `Xcode/iOSFrameworks` (those built products then found by HelloVulkanSDL.xcodeproj).

I will clean up README.md in other ways too... soon.  Thanks for following, and for your patience.