This is a kind of a stream class (well it's fake, but who cares?) in order to read a JCR6 entry in detail.

~~~c++
void LetsFake(){
    using namespace jcr6;
    using namespace std;
    JT_Dir jd = Dir("myJCR.jcr");
    JT_EntryReader er 
    jd.B("MyEntry.txt",er);
    while (!er.eof()){
         cout << er.ReadLine() << '\n';
    }
}
~~~

Above is a kind of a dirty way to show how this class works. Technically it will just prevent the entry to be a file and provide some methods to read it accordingly.
A few notes:
- By default JCR6 deems everything LittleEndian even when you are using a BigEndian CPU (converting LittleEndian to BigEndian automatically when using ReadInt/ReadLong on a BigEndian CPU).
- This routine does not distinguish binary from text files. It's all the same to JCR6 in this class.
- Please note, JCR6 has to store the entire content of the file into the RAM for as long as you are using the variable you assigned the entry to. It's therefore recommendable not to use this feature with large files unless you know what you are doing. The memory is of course freed automatically as soon as the variable is disposed.
- All methods prefixed with "Read" will automatically increase the "Position" variable accordingly depending on how much space was taken up.



## int Position;

This variable contains the position in the entry where you are. You can use this as well to find out where in the file you are, as to 'seek' inside the file. Use with care though, as you can get rather strange behavior when you set this to either a negative number or a number higher than the size of the file.

## char *pointme();

Only for advanced users. This provides the pointer to the true buffer being accessed. Please note that when the class is disposed, the memory allocated to this pointer is automatically being freed.

## int getsize();

Returns the size of the file in bytes.

## unsigned char ReadByte();

Reads a byte (0-255) as an unsigned char and returns it. (Goes without saying but JCR6 has been designed to only operate properly on systems where a byte is considered 8 bits).

## char ReadChar();

Reads a char and returns it.


## int ReadInt();

Reads an integer (32 bit. If your system has another bit setting JCR6 won't work, sorry) and returns it.

## long ReadLong();
Reads a long integer (64 bit. If your system has another bit setting JCR6 won't work, sorry) and returns it.

## bool ReadBool();

Reads one byte and returns true if it contains any other value than 0.

## std::string ReadLine();

Reads a line from a text file. This method has been coded to support both the Unix line termination '\\n' and the Windows line termination '\\r\\n', and detect them being used automatically.

## std::string ReadString(int l=0);

Reads a string of a given length and returns it. When "l" (the length argument) is not set (and thus bearing the value 0), it will read a 32 integer and consider its value the length of the string.

## bool eof();

True is the end of the file has been reached.
  