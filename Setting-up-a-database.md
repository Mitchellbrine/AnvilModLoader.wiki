ModDatabases are what hold together same mods and allow multiple versions of a mod and lower the size of a pack, by it being made within a simple .txt file! How cool is that? So, let's get started!

## Structure of a ModDatabase (in code)

Databases comprise of a list (or ArrayList) of ModVersions. Mod databases and versions are structured like so:  

> \- ModDatabase  
> -- Name of Database (return String)  
> -- Mod Versions (return ArrayList<ModVersion>)  
>  --- Mod Version (return String)  
>  --- Link of file to download (return URL)  
>  --- Link to config file to download (return URL)  
>  --- Version's Directory (return File)  
> -- Current/Recommended Version (return ModVersion)  
> -- Database directory (return File)

## Creating a ModDatabase

And so, as you can see, there are a lot of factors that play into mod databases. Luckily for you, I just made that sound a lot more complicated than it really is. A LOT more complicated. Most of the work is on AML's end. All you need to do is make a .txt file with the name you want for the database and put the following in it:

> \<Version Number/Name\>: \<URL to the version of the mod\>

You can have multiple lines that specify versions. And that's it. No, I'm serious. That's really all you need. But *wait*, there's more!

## Special Characters

There are a few special characters that can help aid you in creating a pack. The following characters need to be placed in front of the version line of text:

> \* = Bump to recommended (This will make AML choose that version over any other version. Great for using a specific version of mod if a later or earlier version is buggy  

> \+ = Config file (This will make AML recognize this file as a config file. Config files must be paired up with versions, though, so it would take a few extra lines to create separate configs for the same version.)

These special characters allow preference and customization into the pack's experience. You can have multiple configs for a single version (I'll explain how to do that in a tutorial on the wiki later) and change a version of a mod to the one you like, instead of the latest.

## You're done!

Once you do this for every mod in your pack: Congratulations, you've just successfully created an AML pack that let's modders host their mods and you the trouble of packaging and distributing a huge pack! Look forward to more tutorials on the wiki about AML!