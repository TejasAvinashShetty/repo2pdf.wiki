## Initial thoughts
Basically folder names don't end in a file extension.
So one can sort out folders from files.
After git cloning, the repository will be present locally.
It will consist of both files and folders in the first level.
After this level, one will have to recursively go through each folder,
and copy the paths.
'Makefile' is an exception to this line of thinking

***

## Thoughts 1
### Use the following to list out the contents of any folder

Takes a folder, lists the files and subfolders.
It takes a folder supplied by the user. Then it applies
listdir (from os module) to get a list of the contents of the folder. It then uses isfile and isdir (both from os.path) to sort the contents (as obtained above from listdir) to make 3 lists :
- one of the paths to the files
- one of the paths to the subfolders 
- another one containing all the members
 
### Makes a list of the path to each repository file
Use the above repeatedly. There would be subfolders and files.
Apply it recursively to each subfolder discovered at each level of the repository. 
Save the results at each level separately, level wise. when you run out of subfolders stop the process.
Now you are left with
- paths to all the files (sorted level-wise)
- paths to all the folders  (sorted level-wise)
- all the folder contents  (sorted level-wise)

Back to [Home](https://github.com/TejasAvinashShetty/repo2pdf/wiki)