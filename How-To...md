**Setup MfPack**
1. Unpack "MfPack Xxxx.zip" to an empty source code map (for example ..\Sources\MfPackxxx).
2. Open the "MfPackXxxx.dsk", within your Delphi IDE.
3. Add the appropiate maps to the Project/Searchpath:
 
* \Sources\MfPackXxxx\Shared;
* \Sources\MfPackXxxx\MediaFoundation;
* \Sources\MfPackXxxx\CoreAudio;
* \Sources\MfPackXxxx\DirectX;
* \Sources\MfPackXxxx\DirectX\XAudio;
* \Sources\MfPackXxxx\DirectX\Other API's


4. Compile (for debug or release and windows 32 or 64 bit.)


**Setup MfComponents Xxxx**
1.  Unpack "MfComponents Xxxx.zip" to the source code map (for example ..\Sources\MfPackxxx\MfComponents).
2.  Open "MfComponents .dsk", within your Delphi IDE.
3.  Add the appropiate maps to the Project/Searchpath: As in step 3 of "Setup MfPack".
4.  Compile (for debug or release and windows 32 or 64 bit.)
5.  Choose Install, to install the components (MfPeakmeter, MfPeakMeterEx etc.).


**MfPack Samples**
1. Unpack <mfsample xxx>".zip" to a Project code map (for example ..\Projects\MfPackxxx\Samples\<mfsample xxx>).
2. Open <mfsample xxx>".dpr", within your Delphi IDE.
3. Add the appropiate maps to the Project/Searchpath: As in step 3 of "Setup MfPack".
  \Sources\MfPackXxxx\Additional;
4. Compile (for debug or release and windows 32 or 64 bit.)
