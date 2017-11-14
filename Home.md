## Installation

You have two options to get the Magick.NET binaries in your project.

**1. Use the zip files:**
* Download the latest [release](https://github.com/dlemstra/Magick.NET/releases) and unpack the files for your .NET version and platform into the bin directory of your project.
* Add a reference to Magick.NET-(Q8/Q16/Q16-HDRI).dll.

**2. Use NuGet:**
* Right click on the references of your project and choose `Manage NuGet packages`.
* Search for Magick.NET and choose the package that uses the platform of your choice: x86/x64 or AnyCPU.

If you want to convert an AI/EPS/PDF/PS file you need to install [Ghostscript](http://www.ghostscript.com/download/gsdnld.html).


## Q8, Q16 or Q16-HDRI?

Versions with Q8 in the name are 8 bits-per-pixel component (e.g. 8-bit red, 8-bit green, etc.), whereas, Q16 are 16 bits-per-pixel component. A Q16 version permits you to read or write 16-bit images without losing precision but requires twice as much resources as the Q8 version. The Q16-HDRI version uses twice the amount of memory as the Q16. It is more precise because it uses a floating point (32 bits-per-pixel component) and it allows out-of-bound pixels (less than 0 and more than 65535). The Q8 version is the recommended version. If you need to read/write images with a better quality you should use the Q16 version instead.

## AnyCPU

The AnyCPU version of Magick.NET is designed to allow your application to be used in a 32 bit or a 64 bit environment. When one of the classes in the library is used it will detect if the application pool is 32 or 64 bit. It will then read the x86 or the x64 version of the dll from an embedded resource. This resource is written to a temporary directory to improve the start up time the next it is used. You can change the directory that is used with the CacheDirectory property of the MagickAnyCPU class when the default directory is causing issues in your production environment. 

```csharp
MagickAnyCPU.CacheDirectory = @"C:\MyProgram\MyTempDir";
```

If you are planning to read RAW files you should configure the folder and copy the dcraw executable to that folder. If you don't want to do this you will need to add the folder that contains the executable to your %PATH%. More information about reading RAW files can be found here: [Read raw image from camera](http://magick.codeplex.com/wikipage?title=Read%20raw%20image%20from%20camera&referringTitle=Documentation).

## .NET Core

Starting with version 7.0.0.0102 support for .NET Core was added. This currently only works on Windows. If you want to use the library you should add a dependency to your project.json file. The .NET Core version can be found on NuGet with the name Magick.NET.Core-(Q8/Q16/Q16-HDRI). Below is an example for the Q8 version of Magick.NET.Core. When you search for this package on NuGet you will also find a Native version. This is used by this package to execute the ImageMagick code.

```json
"dependencies":
{
  "Magick.NET.Core-Q8": "7.0.0.0102"
}
````

## ImageMagick 7

Magick.NET is linked with ImageMagick 7. Most examples on the Internet use ImageMagick 6 so there could be some minor differences in syntax. The biggest difference between 6 and 7 is that the latter uses Alpha instead of Opacity. You can find some more information about ImageMagick 7 here: [https://www.imagemagick.org/script/porting.php](https://www.imagemagick.org/script/porting.php).


## Ghostscript

You only need to install Ghostscript if you want to convert EPS/PDF/PS files. Make sure you only install the version of GhostScript with the same platform. If you use the 64-bit version of Magick.NET you should also install the 64-bit version of Ghostscript. You can use the 32-bit version together with the 64-version but you will get a better performance if you keep the platforms the same. Ghostscript can be downloaded here: [http://www.ghostscript.com/download/gsdnld.html](http://www.ghostscript.com/download/gsdnld.html). If you don't want to install Ghostscript on your machine you can copy `gsdll32.dll/gsdl64.dll` and `gswin32c.exe/gswin64c.exe` to your server and tell Magick.NET where the file is located with the code below.

```csharp
MagickNET.SetGhostscriptDirectory(@"C:\MyProgram\Ghostscript");
```

_Be aware that you need a [license](http://www.ghostscript.com/doc/current/Commprod.htm) if you want to use Ghostscript commercially._


## Initialization

Because Magick.NET embeds all the ImageMagick files **you don't need to initialize the library**. You can however decide to use your own xml configuration files. See below for an example:

```csharp
using System;
using ImageMagick;
namespace MagickExample
{
   internal class Program
   {
      internal static void Main(string[] args)
      {
         MagickNET.Initialize(@"C:\MyProgram\MyImageMagickXmlFiles");
      }
   }
}
```


## Temporary directory

ImageMagick sometimes needs to write temporary files to the hard drive. The default folder for this is `%TEMP%` but the folder can be changed with the following code:

```csharp
MagickNET.SetTempDirectory(@"C:\MyProgram\MyTempFiles");
```


## Examples

Below here you can find some examples on how to use Magick.NET. Because Magick.NET comes with a xml documentation file IntelliSense will also provide you with some help on how to use Magick.NET.

<ul>
<li><a href="http://magick.codeplex.com/wikipage?title=Read%20image&amp;referringTitle=Documentation">Read image</a>
<ul>
<li>Read image </li><li>Read basic image information </li><li>Read image (with multiple layers/frames)</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Resize%20image&amp;referringTitle=Documentation">Resize image</a>
<ul>
<li>Resize animated gif </li><li>Resize to a fixed size</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Exception%20handling&amp;referringTitle=Documentation">Exception handling</a>
<ul>
<li>Exception handling </li><li>Obtain warning that occurred during read</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Convert%20image&amp;referringTitle=Documentation">Convert image</a>
<ul>
<li>Convert image from one format to another </li><li>Convert CMYK to RGB</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Combining%20images&amp;referringTitle=Documentation">Combining images</a>
<ul>
<li>Merge multiple images </li><li>Create animated gif</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Convert%20PDF&amp;referringTitle=Documentation">Convert PDF</a>
<ul>
<li>Convert PDF to multiple images </li><li>Convert PDF to one image </li><li>Create a PDF file from two images </li><li>Create a PDF file from a single image </li><li>Read a single page from a PDF file</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Read%20raw%20image%20from%20camera&amp;referringTitle=Documentation">Read raw image from camera</a>
<ul>
<li>Convert to CR2 to JPG</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Command%20line%20option%20-define&amp;referringTitle=Documentation">Command line option -define</a>
<ul>
<li>Command line option -define </li><li>Defines that need to be set before reading an image</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Using%20colors&amp;referringTitle=Documentation">Using colors</a>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Watermark&amp;referringTitle=Documentation">Watermark</a>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Exif%20data&amp;referringTitle=Documentation">Exif data</a>
<ul>
<li>Read exif data </li><li>Create thumbnail from exif data</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=MagickScript&amp;referringTitle=Documentation">MagickScript</a>
<ul>
<li>What is MagickScript? </li><li>Reuse the same script </li><li>Read/Write events </li><li>Write multiple output files</li></ul>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Lossless%20compression&amp;referringTitle=Documentation">Lossless compression</a>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Detailed%20debug%20information&amp;referringTitle=Documentation">Detailed debug information</a>
</li><li><a href="http://magick.codeplex.com/wikipage?title=Drawing&amp;referringTitle=Documentation">Drawing</a></li></ul>

## Magick.NET.Web

Magick.NET.Web is an extension to Magick.NET that can be used to script/optimize/compress image with an IHttpModule. The documentation for the library can be found here: [Magick.NET.Web](http://magick.codeplex.com/wikipage?title=Magick.NET.Web&referringTitle=Documentation).
More documentation

For some great ImageMagick examples please visit the following page: https://www.imagemagick.org/Usage. Create a new [issue](https://github.com/dlemstra/Magick.NET/issues) if you need help to change one of these examples into code.
