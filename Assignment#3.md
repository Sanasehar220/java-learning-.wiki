## Q1:Java.util.scanner?
    A simple text scanner which can parse primitive type and string using regular expressions.
   1:Scanner break its input into tokens using a delimiter pattern,which by default matches whitespace.
   2:The resulting token may theb be converted into value of different type using the various next methods.
# Class declaration:

Public final class scanner

extends object

implements iterator<string>

There are many others classes used in java for consol input:

1:lang

2:math

3:applet

4:awt
 
5:sql

6:io
## java.io:
           It contain classes which provides facility for the system input and output through data streams,serialization and file system.
## java.awt:
           It contains all classes for creating user interfaces and for painting graphics and images.
## Method in scanner class:
     void close()
     string findInLine(String pattern)
     boolean hasNext()
     boolean hasNextLine()
     boolean hasNextFloat()
     boolean hasNextDouble()
## What is garbage collector?
       A garbage collector is a program which runs on java virtual machine which gets rids of objects which are not being used by java application anymore.It is the form of automatic memory management.