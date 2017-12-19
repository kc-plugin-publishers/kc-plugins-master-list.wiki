This wiki includes documentation and other information about the proposed plugin management ecosystem for KiCad.

Plugins or scripts are declared in files which describe the general information, source urls, installed files etc. ATM the files are in XML format and have the ending .plugininfo. Some field are self-explanatory. Some fields require some understanding about the management system.

A plugin can be installed from a zip file which is downloaded from internet. In that case the element 'zipFileSource' is used. It has the url of the zip file.

Each installable version of a plugin has certain files which will be installed to the user's file system. Each such file has an element named 'file'. A file has 'source' and 'destination'. Source is either a url (usually an http(s) address) or a path inside a zip file. In the latter case it's the path which can be found when the zip is opened. Normally, when zip files are extracted, the files are extracted with their paths so that the directory structure is created and corresponds the structure in the original source. In our system each file destination is given separately. It is relative to the plugin path which comes from outside and which isn't known in the plugininfo file. Absolute paths can't be given.

So, if we want to download a zip file and install one file from it we should have three pieces of information:
* The zip file url, e.g. http://mypages.org/myplugin.zip
* The source file path inside the zip file, e.g. my_plugin/MyPlugin.py
* The destination file path, e.g. MyPlugin.py or your_plugin/YourPlugin.py

Notice how the destination path and file name can differ from the original. In the first case the file will be installed directly into the plugins directory, e.g. /home/me/great_plugins/MyPlugin.py. In the second case it would be /home/me/great_plugins/your_plugin/YourPlugin.py.