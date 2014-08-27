## Installation

To install the latest version of the plugin, start Eclipse (Tutorial written for Eclipse Luna) and click on:

Help -> Install New Software

Enter the following URL in _Work with_ and select the _Soot Eclipse Plugin_

[http://www.sable.mcgill.ca/soot/eclipse/updates/](http://www.sable.mcgill.ca/soot/eclipse/updates/)

If eclipse complains that it cannot find Draw2D or GEF, search for them under the _Eclipse Luna Update Site_.

Click _Ok_ and restart Eclipse.

## Setting up a project so that Soot can work with it

![Eclipse Project Structure](http://www.bodden.de/wordpress/wp-content/uploads/wlw-images/UsingtheSootEclipseplugin_B7D7/image_thumb.png)

So that Soot can work with it, an eclipse project should have a structure as shown in the image, where source files reside in source folders like “src” and class files go into a dedicated “bin” folder. Soot will automatically regard the project’s source path and classpaths. 

## Transforming files between different (intermediate) representations

![](http://www.bodden.de/wordpress/wp-content/uploads/wlw-images/UsingtheSootEclipseplugin_B7D7/image_thumb_3.png)

The eclipse plugin makes it easy to convert Java source files or bytecode files into the Jimple or Grimp intermediate representations, and even to convert back from those representations into source code or bytecode. Simply right-click on the file and select the appropriate option.

You can also process an entire project. Select _Project->Soot_ …

Soot places the generated files into a folder “sootOutput” in the current directory. It also shows its progress in a console view.