# I/O
### Path resolveSibling(Path other) | Path resolveSibling(String other)

* Resolves the given path against this path's parent path. This is useful where a file name needs to be replaced with another file name. 
<pre>
Path p1 = Paths.get("home/get4gopi/customer.dat");
System.out.println(p1.resolveSibling("clients.dat")); // Output: home/get4gopi/clients.dat
</pre>

* For example, suppose that the name separator is "/" and a path represents "dir1/dir2/foo", then invoking this method with the Path "bar" will result in the Path "dir1/dir2/bar". 

* If this path does not have a parent path, or other is absolute, then this method returns other. 
<pre>
Path p1 = Paths.get("home/get4gopi/customer.dat");
System.out.println(p1.resolveSibling("/clients.dat")); // Output: /clients.dat
</pre>

* If other is an empty path then this method returns this path's parent, or where this path doesn't have a parent, the empty path.
<pre>
Path p1 = Paths.get("home/get4gopi/customer.dat");
System.out.println(p1.resolveSibling("")); // Output: /home/get4gopi
</pre>

### Path resolve(Path other) | Path resolve(String other) 

* Converts a given path string to a Path and resolves it against this Path in exactly the manner specified by the resolve method. 
* For example, suppose that the name separator is "/" and a path represents "foo/bar", then invoking this method with the path string "gus" will result in the Path "foo/bar/gus".

### Path relativize(Path other)

* Constructs a relative path between this path and a given path.
* Relativization is the inverse of resolution. This method attempts to construct a relative path that when resolved against this path, yields a path that locates the same file as the given path. 
* For example, on UNIX, if this path is "/a/b" and the given path is "/a/b/c/d" then the resulting relative path would be "c/d". 
* Where this path and the given path do not have a root component, then a relative path can be constructed. 
<pre>
Path p1 = Paths.get("a/b/c");
Path p2 = Paths.get("a");
System.out.println(p1.relativize(p2)); // Output: ../..
</pre>
* A relative path cannot be constructed if only one of the paths have a root component. 
<pre>
Path p1 = Paths.get("/a/b/c");
Path p2 = Paths.get("a");
System.out.println(p1.relativize(p2)); // Exception in thread "main" java.lang.IllegalArgumentException: 'other' is different type of Path
</pre>
* Where both paths have a root component then it is implementation dependent if a relative path can be constructed.
<pre>
Path p1 = Paths.get("/a/b/c");
Path p2 = Paths.get("/a");
System.out.println(p1.relativize(p2)); // Output: ../..
</pre>
* If this path and the given path are equal then an empty path is returned.
<pre>
Path p1 = Paths.get("/a/b/c");
Path p2 = Paths.get("/a/b/c");
System.out.println(p1.relativize(p2)); // Output: empty
</pre>

For any two normalized paths p and q, where q does not have a root component,
`p.relativize(p.resolve(q)).equals(q)`
When symbolic links are supported, then whether the resulting path, when resolved against this path, yields a path that can be used to locate the same file as other is implementation dependent. 

* For example, if this path is "/a/b" and the given path is "/a/x" then the resulting relative path may be "../x". 
* If "b" is a symbolic link then is implementation dependent if "a/b/../x" would locate the same file as "/a/x".

`relativize: How to traverse from path1 to path2`

<pre>
Path p1 = Paths.get("/a/b");
Path p2 = Paths.get("/a");
System.out.println(p1.relativize(p2)); // Output: ..
System.out.println(p2.relativize(p1)); // Output: b
</pre>

###  Path normalize()
* Returns a path that is this path with redundant name elements eliminated.
* The precise definition of this method is implementation dependent but in general it derives from this path, a path that does not contain redundant name elements. 
* In many file systems, the "." and ".." are special names used to indicate the current directory and parent directory. In such file systems all occurrences of "." are considered redundant. 
* If a ".." is preceded by a non-".." name then both names are considered redundant (the process to identify such names is repeated until it is no longer applicable).
* This method does not access the file system; the path may not locate a file that exists. Eliminating ".." and a preceding name from a path may result in the path that locates a different file than the original path. This can arise when the preceding name is a symbolic link.

<pre>
Path p1 = Paths.get("/a/b/c/./d/../readme.txt");
System.out.println(p1.normalize()); // Output: /a/b/c/readme.txt
</pre>

## Files.newDirectoryStream 

`static java.nio.file.DirectoryStream<java.nio.file.Path> newDirectoryStream(@NotNull java.nio.file.Path dir, @NotNull String glob)
throws java.io.IOException`
* Opens a directory, returning a DirectoryStream to iterate over the entries in the directory. 
* The elements returned by the directory stream's iterator are of type Path, each one representing an entry in the directory. 

String representation of the path is matched using a limited pattern language that resembles regular expressions but with a simpler syntax. 

For example:

<pre>
DirectoryStream<Path> ds = Files.newDirectoryStream(dir, "*.{gif,jpeg}");
</pre>

* *.java : Matches a path that represents a file name ending in .java

* *.* : Matches file names containing a dot

* *.{java,class} : Matches file names ending with .java or .class

* foo.? : Matches file names starting with foo. and a single character extension



### Path.subpath(beginIndex, endIndex) 
* Returns a relative Path that is a subsequence of the name elements of this path.
* The beginIndex and endIndex parameters specify the subsequence of name elements. 
* The name that is closest to the root in the directory hierarchy has index 0. The name that is farthest from the root has index count-1. 
* The returned Path object has the name elements that begin at beginIndex and extend to the element at index endIndex-1.
* beginIndex – the index of the first element, inclusive 
* endIndex – the index of the last element, exclusive


<pre>
Path p1 = Paths.get("/home/get4gopi/1z0-819-1.ets");
System.out.println( p1.subpath(1,2).toString() );   // Output: get4gopi
</pre>

### Path getName(int index)
* Returns a name element of this path as a Path object.
* The index parameter is the index of the name element to return. The element that is closest to the root in the directory hierarchy has index 0. 
* The element that is farthest from the root has index count-1.

<pre>
Path p1 = Paths.get("/a/b/c/d");
System.out.println(p1.getName(2)); // Output: c
</pre>

# Files

## Read All Lines (Files.*)

* static Stream<String> lines(Path path) throws IOException
* static List<String> readAllLines(Path path) throws IOException

<pre>
Stream<String> lines = Files.lines(Paths.get("test.txt")); 
lines.forEach(System.out::println);

Stream<String> lines = Files.lines(Paths.get("test.txt"), Charset.defaultCharset()); 
lines.forEach(s -> System.out.println(s));
</pre>

## Move
* Files.move(p1, p2, copyOptions)

## new DataInputStream(new FileInputStream("c:\\temp\\data.bin"));

## new DataOutputStream(new FileOutputStream("c:\\temp\\data.bin"));

## BufferReader
* BufferedReader(Reader in)
* BufferedReader(Reader in, int sz)
* FileReader(String fileName)
* FileReader(File file)

## InputStreamReader

### long skip(long n)
* Skips characters. This method will block until some characters are available, an I/O error occurs, or the end of the stream is reached.

### boolean ready()
* Tells whether this stream is ready to be read. An InputStreamReader is ready if its input buffer is not empty, or if bytes are available to be read from the underlying byte stream.

## RandomAccessFile

* Construtor options - `var raf = new RandomAccessFile("c:\\temp\\test.txt", "rwd");`

* "r": Open for reading only. Invoking any of the write methods of the resulting object will cause an IOException to be thrown.
* "rw": Open for reading and writing. If the file does not already exist then an attempt will be made to create it.
* "rws": Open for reading and writing, as with "rw", and also require that every update to the file's content or metadata be written synchronously to the underlying storage device.
* "rwd": Open for reading and writing, as with "rw", and also require that every update to the file's content be written synchronously to the underlying storage device.

## Serialization
* transient - do not store info in file during serialization
* static variables - can be stored & retrieved as it is
* if the class doesn't implements serializable (marker interface) then it will throw runtime exception.

### De-Serialization
* During deserialization, **the constructor of the class (or any static or instance blocks) is not execute**.
* However, if the **super class does not implement Serializable, its constructor is called**. 

## Serialization - Customization
* readObject and writeObject can be used to customize. This will be private modifiers.

<pre>
    private void readObject(ObjectInputStream stream)
            throws IOException, ClassNotFoundException {
        System.out.println("Deserial");
    }

    private void writeObject(ObjectOutputStream stream)
            throws IOException, ClassNotFoundException {
        System.out.println("Serial");
    }
</pre>

1. When a file is deserialized into an object, the class's constructor and instance initializers are not called. So the fields for which no value is available in the serialized file, are initialized to their default values (i.e. number fields to 0, boolean to false, and references to null). Note that the fields of a non-serializable super class are initialized by the instance initializers and the no-args constructor of that super class.  

2. serialVersionUID denotes the version number of the class. If you don't specify serialVersionUID for a class that implements Serializable, Java compiler automatically adds this field. It computes a value based on the attributes of the class such as the fields and interfaces, and assigns that value to serialVersionUID.  It is used during deserialization to verify that the sender and receiver of a serialized object have loaded classes for that object that are compatible with respect to serialization. If the receiver has loaded a class for the object that has a different serialVersionUID than that of the corresponding sender's class, then deserialization will result in an InvalidClassException.  

3. If the serialVersionUID for the serialized object and the actual class is same then the deserialization completes successfully but any additional fields that are not present in the serialized file are initialized to their default value (as per point 1. above).  Any fields that are missing in the class but are present in the serialized file are ignored.