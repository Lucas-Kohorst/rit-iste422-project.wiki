# Welcome to the rit-iste422-project Wiki
## Milestone exercise 4 "Help system"
### Feature 1: Read EDG File

Steps to read in an EDG File
_You can use the Courses.edg file already in the repository or use your own _
1. Navigate to File > Open Edge File
2. Navigate from your Home directory to the project and select Courses.edg

You should now be able to see the Tables (and corresponding fields list) for the database defined in the .edg file. 

You can explore all the tables and fields in your database and even edit the attributes of a field (these changes can be written out to a DDL later). 

#### Desription of Functions used to read a .edg file

In ```EdgeConvertGUI.java:1157``` there is a EdgeMenuListener that is listening for when a file is opened. After the file is opened a new ```EdgeConvertFileParser``` object is created with the file. Below is the constructor method for ```EdgeConvertFileParser.java```

```
   public EdgeConvertFileParser(File constructorFile) {
      numFigure = 0;
      numConnector = 0;
      alTables = new ArrayList();
      alFields = new ArrayList();
      alConnectors = new ArrayList();
      isEntity = false;
      isAttribute = false;
      parseFile = constructorFile;
      numLine = 0;
      this.openFile(parseFile);
   }
```

You can see at the end of the constructor ```this.openFile(parseFile)``` is called. ```openFile()``` reads in the input file with a ```FileReader``` and ```BufferedReader``` object. If the .edg file is in the correct format than ```openFile()``` calls three methods ```parseSaveFile```, ```makeArrays()```, ```resolveConnectors()```. Otherwise the file parsing exits with an exception. Below is a description of the three mentioned functions. 

#### ```parseSaveFile()```
This function will parse a .edg file and make ```EdgeTable``` and ```EdgeField``` objects with the data for easy use in the rest of the application. 

In order to create the ```EdgeTable``` while the function starts with "Table: " the lines are read in and create a new ```EdgeTable``` object then using a ```StringTokenizer``` object the number of fields for the given ```EdgeTable``` object are determined. A for loop iterates over these and adds a field to the ```EdgeTable```. 

A ```StringTokenizer`` object is used again to determine if there is a relationship between tables. If there is then ```setRelatedField()``` is called. After determining the table the function ```makeArrays()``` is invoked. 

If there is a problem like the current line being read is ```null``` then the errors are handled by skipping the token. 

#### ```makeArrays()```
Simple helper function takes in the tables, fields, or connectors and if they are not null converts and casts them to an Array from an Arraylist. 

#### ```resolveConnectors()```



### Feature 2: Write DDL File

