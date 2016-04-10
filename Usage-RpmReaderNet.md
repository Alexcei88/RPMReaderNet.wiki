### Examples

+ Read information from package via properties of the class 
    
        using (RpmReader reader = new RpmReader("<file>"))
        {
              string name = reader.Name; // read name package
              string version = reader.Version; // read version package
              string commonInfo = reader.ToString(); // override method ToString() for getting a common information about package
        }
All supporting properties  


+ Checking a file that it has a rpm format. 

        using (RpmReader reader = new RpmReader("<file>"))
        {
            bool isRpm = reader.Validate();
        }
The method `Validate` returns true if file has a rpm format else false.

+ Extracting files from package

        using (RpmReader reader = new RpmReader("<file>"))
        {
            reader.ExtractPackage("<destfolder>");
        }
The method `ExtractPackage` takes one argument - root destinition folder where to extract files.
