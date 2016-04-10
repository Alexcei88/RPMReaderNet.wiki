# HOME

**RpmReaderNet** is . <br>
**Rpm** is program based on **RpmReaderNet** for executing queries to a rpm file for getting information about file.

## RpmReaderNet

The library allows you to read information, validate format and extract files from a rpm file. The class RpmReader 
supports this functionality. It has properies for getting information about package. The list all supporing properties  


Usage

    using (RpmReader reader = new RpmReader("<file>"))
    {
          string name = reader.Name; // read name package
          string version = reader.Version; // read version package
          string commonInfo = reader.ToString(); // ovveride method ToString() for getting common information about package
          .....           
    }

The 

## Rpm

A List all commands that support the program

* _info_ - print a common information about package
* _filelist_ - print a list all files in package
* _script_ - print the contents of scripts
* _extract_ - extract all files from package
* _help <namecommand>_ - help with one of the above commands

