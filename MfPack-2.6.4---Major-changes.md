MfPack 2.6.4 - Major changes
-----------------------------------------


**With version 2.6.4 some important changes are introduced.**


   The directory layout is as follows:
   - Root (MfPack)     - Package.
   - CoreAudio           - DeviceTopology Api, EndpointVolume Api, MMDeviceAPI, WASAPI and Utilities.
   - MediaFoundation  - All MS Mediafoundation files.
   - Shared                 - Files shared by Core Audio and Media Foundation.   
   - DirectX               - MfPack DirectX translations.
  
        
For details of the included files and their location see [here](https://github.com/FactoryXCode/MfPack/wiki/MfPack-Files)


Wtypes.h, GuidDef.h and WTypesBase.h are merged into MfPack.MfpTypes.pas,
to make control over various datatypes easier.

MfAdditional (components and helper units) is renamed to MfComponents. This package contains the components only. The helper units (MfpMediaTypeDebug.pas and MfpMetLib.pas) are now part of MfPack and located in /Shared.

XAudio2 is not longer included as part of the MfPack package. 

**Included packages of the MfPack zipfile are:**

- D2D1
- DirectComposition
- DirectWrite
- DXGI
- XAudio2


**ActiveX**
Embarcadero's ActiveX has been avoided, because the latest version (Delphi 10.3.3) still contains the old ActiveX API from pre- Windows 8 and is missing
a lot of implementations which leads to issues concerning the Media Foundation platform.
If you still need/want to use the delphi included ActiveX, you should consider the following:
1  Comment out all ActiveX related headerfiles (// ActiveX)
2 Uncomment Delphi's ActiveX ( // WinApi.ActiveX {opt} )
3 Check for naming clashes when you mix WinApi.ActiveX with MfPack ActiveX translated headers.

**WinError.pas**
A brand new WinError.pas header is included.  SDK 10.0.19569.0 (20H1). The new WinError unit now also contains a lot of MfError codes which Microsoft migrated.

**MfPack 2.6.3**
From MfPack version 2.6.3 (Underworld), all translations are made closer to the official header translation standard including directives for C++ Builder.
We renamed the unit MfMethods.pas to MfpMetLib.pas and added more helpers.  This file covers most of the standard implementation methods for Media Foundation solutions.

**Install notes**

1 - Check if all needed MfPack maps are included in your project search path.
2 - You don't have to Install the package, just compiling will do.
       If you do want to Install the package (there are no benefits though), 
       you have to configure your Delphi version correctly!
    
 3 -  Recommended project settings

   **Project output**
     .\$(Platform)\$(Config)


   ** Project Searchpaths for MfPack**

    ..\CoreAudio;
    ..\MediaFoundation;
    ..\Shared;
    ..\DirectX;
    
    

