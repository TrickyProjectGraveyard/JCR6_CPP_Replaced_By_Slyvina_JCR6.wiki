How can you add new drivers to JCR6?
Well the process is as easy as can be. For JCR6 it's basically the rule that except for the default drivers that JCR6 needs to support its own format and non-compressed data, that all drivers live inside their own libraries.

# First of all:

'#include "jcr6_core.hpp"' will always be required prior to doing anything as the types you need are defined there, and besides, I guess it *is* rather pointless to make a driver for JCR6 without using JCR6 itself anyway, isn't it?

# void JamError(std::string ErrorMessage)

Before calling your driver, the 'latest error' is set to "Ok", meaning no error occurred. If your driver has an error, you can simply call "JamError" and based on the settings of the user, this either crashes the program with the error message, or registers the error in JCR_Error
Quite often you need to use a return statement immediately after JamError to prevent further conflicts when the crash feature has been turned off.

# Creating a compression driver

Now you can use this struct type to tell JCR6 how a compression method works. It has three fields:

### std::string Name;

Must contain the name of the driver. Now as a rule all driver names are to be set in "lower case" only, as uppercase is reserved for JCR6 key features (such as "Store" to denote no compression took place). This name is also attached to an entry (or even the file table as that can be packed too) to tell JCR6 which driver to use to uncompress the data.

  
### int ( * Compress ) (char *Uncompressed,char *Compressed, int size_uncompressed); 

This function will need to do the compression and return the size of the compressed data, or -1 if something went wrong. 
Please note that if you used -1 as return value, you should have used "JamError" first.


### bool ( * Expand )(char *Compressed, char *UnCompressed, int size_compressed, int size_uncompressed); 

This function will expand. The size_compressed parameter will check if the expanded data is indeed as long as we wanted. Will return 'true' if succesful, and 'false' if failed.
Please note that if you used 'false' as return value, you should have used "JamError" first.

## void RegisterCompressDriver(JC_CompressDriver Driver);

And lastly this function can be used to register the compression driver into the core of JCR6.



# Creating your own file driver

Now I must note, that except for JCR6's own native format, all other formats will be deemed "read-only", so JCR6 can only create its own native format.

## type JD_DirDriver

This type contains the next three fields you need to create a DirDriver

### std::string Name;

The name of the driver. Has less importance than in the case of compression drivers as it's only used for display usage, but still, it's handy to have. Also note, a name must be there, or conflicts can come, there are no other rules.

### bool (* Recognize)(std::string File);

Is the file being checked a file compatible with your driver or not. Most formats have some kind of signature in the form of a header or a kind of footer, or whatever. This function must tell JCR6 if something like that has been found.

### JT_Dir (*Dir)(std::string File);

And this file must create the actual directory info. Of course, I may more properly break this down in future versions of this wiki, or perhaps using JCR6 on a regular basis can already tell you what you need to know 😛 


## void RegisterDirDriver(JD_DirDriver Driver)

And this function registers your driver into the core of JCR6.


