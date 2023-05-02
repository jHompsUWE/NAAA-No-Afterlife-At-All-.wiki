# File Manager

* [GDD](FileManager#gdd)

# TDD

## Inherited Funtions

The File Manager is responsible for loading in JSON files. The files then can be used to retrieve data or write data, such as load and save the game.

![Example](https://github.com/jHompsUWE/NAAA-No-Afterlife-At-All-/wiki/Images/SaveFile.png)

### How to add files:
The function `void AddFile(const std::string &fileName, ifstream *file);` adds the file to a map of files.

**Usage Example:** `AddFile("option_buttons", new ifstream(filepath_ + "option_buttons.json"));`

### Accessing the files:
**Function to access the file:** `json *GetJson(const std::string &fileName) const;`

The `fileName` is the key to access the file, it must match the name used in the "AddFile" function.

### Usage example:

Assign the json file to a variable: `auto saveFile = GetJson("SaveFile");`

Check if the file is not empty: `if (!saveFile->empty())`

Then access the values by de-referencing the file. Values under key-value pair can be accessed by adding `[]` after the variable name.

Example: `auto money = (*saveFile)["economy_manager"]["money"];`

# GDD
Using a file manager makes the game more scalable and can significantly increase performance. The use of JSON loader is useful for systems such: key bindings, building types and position, and the world data.

# UML Diagram
![](https://i.imgur.com/i8oDA8s.png)