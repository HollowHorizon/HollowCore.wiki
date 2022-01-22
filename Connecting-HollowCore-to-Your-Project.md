To connect HollowCore to your project first of all download the jar version of the mod (try to find it yet :D) and create in your project folder a folder "libs" or any other folder where different dependencies will be located.

Now find the build.gradle file and create a local repository with the newly created folder in it:

Code: `repositories { flatDir { dirs 'libs' } }`

Now go to the dependencies section and add the mod itself there:

Code: `implementation fg.deobf('ru.hollowhorizon:hc:<version>')`
Latest Version: 1.0

Save your changes and reload your project.

Now that you've connected HollowCore to your mod, you need to connect your mod to HollowCore :D 
To do that, implement the HollowMod interface in your main class to tell the library that you plan to use it.

![](https://media.discordapp.net/attachments/783027086042464299/934523855429587005/unknown.png)

Done, now you can use all the API provided by the mod!