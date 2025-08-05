# Introduction
Working with non-Latin scripts, especially scripts that run right-to-left (Syriac, Arabic, Hebrew, etc.) presents a real challenge in XML files. Since the XML code runs left-to-right, a script like Syriac often gets garbled in the main program we use for editing XML, [oXygen XML Editor](https://www.oxygenxml.com/xml_editor.html). 

The MAC version of oXygen makes addressing these issues easier than the Windows version does. The instructions that follow are for configuring a PC to use Syriac fonts in oXygen XML Editor.

After following these instructions you should be able to view XML files with Arabic, Greek, Syriac, and many other fonts displaying correctly.

(N.b., if you would like to use Syriac fonts in your preferred word processor, I recommend you follow the instructions at Beth Mardutho. This tutorial only covers using Syriac fonts in oXygen.)

# Downloading the Serto Antioch Bible Font
[Beth Mardutho: The Syriac Institute](https://bethmardutho.org/) publishes a collection of excellent Syriac fonts in a range of different scripts. You can find information on all of these fonts at [https://bethmardutho.org/resources/syriacpc/](https://bethmardutho.org/resources/syriacpc/).

For working with Syriac texts in oXygen XML Editor for Windows, you really only need to download the Serto Antioch Bible font. You can download that font to your hard drive by selecting it at the previous link. You will need to open the zip file that you download. That is where you will find the font file called "SertoAntochBible_2020_Release.ttf".

# Declaring a Fallback Font in oXygen
The default installation of oXygen should accommodate the display of Greek and Arabic fonts but does not work with Syriac. In theory, a font that has characters in all of these languages is possible but does not exist at the time I am writing these instructions.

The alternative is to use a feature in oXygen called a fallback font. You can read more about that on the [oXygen website](https://www.oxygenxml.com/doc/versions/27.1/ug-editor/topics/unicode-font-support.html) but I had to modify these instructions slightly in order to get the fallback feature to work. Below are the installation instructions that I used.

## Identifying the location of your oXygen install
The first challenge is to identify where you have installed oXygen. If you are working on your personal machine, that might be easy. If you are working on a machine supplied by your employer or university, it might have many different users declared and your software might be installed in an obscure location. 

If you do not know the location you can do a search of your hard drive in Windows Explorer or ask your IT support for help. 

Below we will refer to the file path location of the folder containing the oXygen program as "OXYGEN_INSTALL_DIR". This simply stands in for the full file path location on your individual hard drive.

## Adding the font
You will need to drill down in the file path where you have located the oXygen folder on your hard drive. Navigate to `[OXYGEN_INSTALL_DIR]/jre`. If you see a folder called `lib`, great, open it. If not create a folder inside `jre` called "lib", then a folder inside `lib` called "fallback". 

If you navigate to `[OXYGEN_INSTALL_DIR]/jre` and find one or both of the other two folders there already, great, you are done. The goal is to find or create the folders you need to get to the file path `[OXYGEN_INSTALL_DIR]/jre/lib/fallback`.

Next, you will need to copy and paste the Serto font file you downloaded above into this location. 

# Running this Solution in oXygen
Once you have successfully added this file to the fallback folder, you still need to do a couple of things in oXygen.
- Open oXygen, look at the tabs toward the top of the window, and navigate to `Options > Preferences > Editor > Open`. Under the heading **Support for Special Characters**, select "Enable support for special characters". 
- Then navigate to `Options > Preferences > Appearance > Fonts`. For the "Editor" and "Author default font" sections, any font that includes a character set for Greek and Arabic is fine. You should feel free to choose whichever font you prefer. If uncertain which font to select, I recommend simply clicking the "Reset" buttons as the default fonts loaded with oXygen contain those character sets. [You may want to adjust the font size.]
- Next, select "OK" to apply these fonts and close the Preferences window. 
- Finally, to make sure these changes are fully implemented, shut down and restart oXygen. 

You should now be up and running, able to view Arabic, Greek, and Syriac fonts while working in oXygen XML Editor.
