This class represents a collection of mathematical functions  
which can be presented on a GUI window and can be saved (and load) to file. 
The class is represented by an arraylist and implements functions.

# functions
***
### initFromFile(String file)
The function gets a string that represent a name of a file with a collection of functions.The function init the function_GUI with this file, if the file does not exist or unreadable the function throws IOException. 

### saveToFile(String file)
The function gets a string that represents the name of the file that is going to be saved,the function saves the collection of the functions in a file at the project.if the file is not writable the function throws IOException. 

### drawFunctions(int width, int height, Range rx, Range ry, int resolution)
Draws all the functions in the collection in a GUI window using the given parameters for the GUI window and the range & resolution. Width and height are the window - in pixels, rx and ry are the range of the horizontal and the vertical axis.
Resolution is the number of samples with in rx.

### drawFunctions(String json_file)
Draws all the functions in the collection in a GUI window using the given JSON file.The function gets a string that
represnts the name of file, the json file is the file with all the parameters for the GUI window.The parmeters must 
be include : int width, int height, Range rx, Range ry, int resolution.This function uses the class graph that includes these parameters. 
Note : that if the file id not readable or in wrong format אhe function uses default values.

## in addition, this class has all the functions that a collection in java has.

![example for draw: (draws the functions, and prints the functions he drew)](![WhatsApp Image 2019-12-11 at 18 48 02](https://user-images.githubusercontent.com/46937549/70642623-345db180-1c48-11ea-9973-973aa1abedce.jpeg))