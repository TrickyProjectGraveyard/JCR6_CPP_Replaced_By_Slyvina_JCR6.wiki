This class contains all the data which is tied to an entry. Normally this comes all in maps although a few functions are added. ;)

    
# std::string MainFile;

Due to the patchable nature of JCR6, it's very important JCR6 knows in which file the content can be found. The MainFile string points to that file.

# std::map <std::string,bool> dataBool;

Contains the boolean values of the data tied to an entry.

# std::map <std::string,int> dataInt;

Contains the integer values of the data tied to an entry. Common keys are:
- \_\_CSize = Compressed size of an entry
- \_\_Size = Real size of an entry without compression
- \_\_Offset = Tells JCR6 where in the file JCR6 file the content of the entry can be found

# std::map <std::string,std::string> dataString

Contains the integer values of the data tied to an entry. Common keys are:
- \_\_Entry = Name of the entry (which is here only used for show, as the map binding in the JT_Dir class is already set and won't change by modifying this value).
- \_\_Author = Some GUI based JCR viewers will use this field to tell you who authored a file. On multi-dev projects or on games using 3rd party assets this can be handy to properly credit people.
- \_\_Notes = Just some notes. Mostly used to contain the entry's license data, but other uses are possible.

As a rule a JCR6 entry can have any kind of data its creator desires and thus there can be fields in these maps that are not common at all for a JCR6 file, but please note, core features of JCR6 are always prefixed with "\_\_" and that prefix is therefore reserved for this use. If you add \_\_ prefixes yourself that are not standard yet, you risk backward compatibility issues with future versions of JCR6




# std::string Entry();

Returns current entry name.

# int CompressedSize();

Returns the compressed size.

# int RealSize();

Returns real size.

# int Offset();

Returns the offset.
