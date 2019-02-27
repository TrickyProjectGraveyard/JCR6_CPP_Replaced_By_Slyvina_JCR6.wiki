This class provides you the tools you need to actually create a JCR6 file.

What you need to know is this:
A JCR6 file basically contains three components.
- A global config table.
  There are hardly any JCR6 files using this at the present time, however there are very great possibilities, future versions of JCR6 may rely heavily on this on context of backward compatibility. This table can also help to set some data right for your own purposes.
- The data itself
  Just thrown into one big bulk of data in a JCR6 file
- The File Table
  And there all the references and stuff are written telling JCR6 where to find its data. Calls to dependency JCR6 files are also stored here, as well as comments inside a JCR6 file.

In order to write JCR6 as much in one pass as possible, the global config table can only be modified as long as nothing else has been written into a JCR6 file yet. I mean to the data component, as the data belonging in the File Table will linger in the RAM until a JCR6 file is being "finalized" so comments are safe, but adding an actual entry is not, and JCR6 will throw an error if you try (which may crash your program depending on your error handling settings). So if you have any global config variables to set, set those first before you do anything else.


# Starting to work

~~~c++
void MakeMyJCRFile(){
   jcr6::JT_Create j{"MyJCRFile.jcr","Store"}
   // code
   j.Close()
}
~~~

You can either do {"MyJCRFile.jcr"} file or {"MyJCRFile.jcr","Store"}, both will have the same effect. If you prefer to have a compressed file table you can set "zlib" or something in stead of "Store", assuming the zlib driver has been loaded.

When your JCR6 file is done you can call the "Close" method and JCR6 will finalize the JCR6 file making it ready to use. Now when a JT_Create class variable is disposed the Close() method is called automatically, but still it is really recommendable to do it yourself, as only then you can be 100% of the moment when it happens. A JCR6 file which has not been closed is useless until the moment it is, so it's kinda vital you take good care of this.

## void Close();

Closes the JCR6 file, and prepares it for usage.
Like I said before, it's vital this method is called, if not your JCR6 file is useless. Now when the class variable holding your JCR6 file in creation is disposed, the class destructor should call this function automatically, but I still recommend to call this manually to make sure everything goes right!


# void AddConfig(std::string key,std::string/int/bool value);

Will add a global config variable into the JCR6 file.
Please note, you can only do this PRIOR to adding the first entry!!


# JT_Entry AddBuff(std::string entryname,std::string storage,char * buffer,int size, bool dataclearnext=true);

Adds a char* buffer as a JCR6 entry.This is the "purest form" in which you can write a buffer into a JCR6 file. (Technobabble: All other methods creating entries will just call this function to do this, but use those can still be easier, though) :P

The entry added should normally be ignored, but if you are really needed to read out data like compressed size and stuff like that (like when you write your own JCR6 creation utility and you want to to show the compression ratio, for example) the returned value provides it.

# JT_Entry AddFile(std::string filename, std::string entryname, std::string storage="Store",bool dataclearnext=true);

Reads an entire file and adds it to a JCR6 file as an entry.

# JT_Entry AddString(std::string entryname,std::string str,std::string storage="Store",bool dataclearnext=true);

Adds a string as a JCR6 entry.

# void Import(std::string dependency);

Adds an optional dependency call to a JCR6 file. 
This will cause JCR6 to ignore the dependency call request when the dependency JCR6 file does not exist. 

_Now you may deem this worthless, but my "Secrets of Dyrt" (although using JCR5), "Star Story" and "The Fairy Tale REVAMPED" lean very heavily on this functionality. Since they are RPG games and thus rather big, there are tons of audio and music files, and not everybody has the machines or internet connections to download that much. That's why I stored all music (and in TFTR also the voice acting) in separate dependency files and JCR6 detects if they exist or not, and the games are able to work without the music/voice files when not found. This way I didn't have to rebuild the game twice for with and without audio. I just had to create zip files without the audio files and whoopsadaisy, everything works_

# void Require(std::string dependency);

Technically the same as import, but in the case of 'Require' JCR6 will 'error-out' when the dependency file does not exist.

# void AddComment(std::string namecomment,std::string contentcomment);

Adds a comment to a JCR6 file. There is no official limit to the number of comments. It's all dependent on how much memory and diskspace can be taken up, but I guess you must be really crazy to overflow that.

# void Alias(std::string original,std::string target);

Will copy the reference and entryconfigdata from one entry and copies that into an other. 
This routine does not copy the data itself, only the configdata of an entry. Technically you fooled JCR6 into thinking it's got two entries while there's really just one. Aliasing is a neat feature in JCR6, and can in some way be compared to symlinking in Unix systems, however one trapdoor is that Unix will still be able to tell which is the symlink and which is not. JCR6 cannot tell. It is something to keep in mind.

WARNING! Extraction utilities extracting all content of a JCR6 file will therefore as a result extract all files to your filesystem, meaning that alias entries will result into the same file being extracted twice, meaning twice the data on your file system where it was only stored once in the JCR6 file. Since JCR6 files were only meant for data storage in games and not to be used as actual backups (like zip files) this can work.

(Note the CPP version will add an \_\_Alias boolean to the entry reference, but will for now ignore it as the other versions have no support for this yet, and are also written in languages that cause a bit of trouble on this department (where CPP to being lower level than them allows some sneaky ways around that problem).


# Final note (and warning)

JCR6 will not check if you created any entries before. So duplicate names will just lead to loss of data. The data is still written in the JCR6 file, but won't be accessible. So make sure all names are unique. Also JCR6 is case INSENSITIVE, so it does not distinguish upper case from lower case. It's all the same to JCR6.
