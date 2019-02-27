The JT_Dir class is used to store the file table, comments and global configuration of a JCR6 file.

I chose to load all that stuff into this class first in order to only having to read that stuff once, and the library will always know where to go and where to look for the actual entries, containing the data.

# std::map <std::string,std::string> Config_string;

This contains all the config fields with a string value

# std::map \<std::string,int\> Config_int;

This map contains all the config fields with a integer (32bit) value (should future programming styles change on this point, the data inside the JCR6 file may remain the same, however it has not yet been decided what will happen then).

# std::map \<std::string,bool\> Config_bool;

This map contains all the config fields with a boolean value.

*) note: All they keynames are strings, and they are case sensitive. Although JCR6 will likely not bother, the prefix "\_\_" is reserved for JCR6's internal functionality. Using that prefix can therefore risk future versions of JCR6 not being fully backward compatible. As long as you do not use that prefix, JCR6 files can contain loads of data there, the creator of that JCR6 could desire. The base libraries and utilities will for sure everything not prefixed with "\_\_".

# std::map \<std::string,std::string\> Comments;

This map contains all comments added to a JCR file.


# std::map \<std::string,JT_Entry\> &Entries();

Will return the reference to the map of all the entries. The reference on JT_Entry breaks the contents of an entry down further. In games, for which this function is primarily meant, this may not really be that useful, but for writing utilities (most of all listouts programs) this can be useful.

# void PatchFile(std::string file);

Loads another JCR6 file and merges the content with the class. Please note the patch will then overrule the original. If the original JCR6 file has a file named "hero.png" and the patch has it too, then the one in the patch will be loaded whenever requested. This function is most of all intended to allow customization of your game without changing the original. People using level editors could be a nice deal in this. If you want to spread your data over multiple JCR files (like "MUSIC.JCR", "ART.JCR", "SCRIPT.JCR, etc) this feature can also be nice.

# void PatchDir(JT_Dir &dir);

If you already loaded a JCR6 file table with jcr6::Dir(), it can be merged with another with this function.

# JT_Entry &Entry(std::string entry);

If you really need it you can get the data of an entry.

# void B(std::string entry,mybankstream &data); 

Loads a kind of 'bankstream' to store an entry. Please note, this function automatically allocates just enough memory to store all contents of the entry as a whole, however when the variable you used to create the stream gets destroyed, that memory will be freed. Especially when you use this routine with non-pointer locals this can be an issue if the data is used over multiple functions, which I therefore recommend against. Either use a global a pointer, or keep all the actions you need to do with that bankstream class variable in one function. Or maybe even better, don't use it unless you know what you are doing.

# std::vector\<std::string\> Lines(std::string entry);

Creates a vector containing all the lines of an entry, assuming that it's a text file. Although this function will work on binary data, it's not recommended to use it there. This function has been setup to be compatible with both Unix and Windows EOLN settings.

# std::string String(std::string entry);

Loads the entire content of an entry as a string. If you are not sure about how to use B() properly, maybe this is the safer ride. ;)

# void B(std::string entry,JT_EntryReader &data);

Reads an entire entry and stores it into a JT_EntryReader variable.

(The name of this method has a bit to do with the history of JCR where JCR_B() in the BlitzMax language was used to store the contents of a JCR file into a 'Bank' variable (which is what the B stood for), and the name remained ever since).