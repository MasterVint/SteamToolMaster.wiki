
## Why you should read this
This guide is meant to provide a decent standard for how your custom functions and modifications should be written. This in part to help avoid multiple custom functions from conflicting but also to help you understand the general structure of the program.
## Function limitations
All functions (unless you really want to mess with the code) are stored as function pointers in ToolSettings and are limited to the following format, this format is defined in "Funktion.h"
```
void RandomFunctionName (ToolSettings&, int&, const char* []);
```
## Adding a function
Adding a function is suprisingly simple, first we create our function:
```
void TradePrice(ToolSettings &Settings, int &argc, const char* argv[]) {
// Your Code here
};
```
You can then add or "load" a function into ToolSettings like this:
```
int main(int argc, const char* argv[]) {
ToolSettings Settings;

//Add a function, with its "true name" as well as the function itself
Settings.AddFunktion(Funktion("tradeprice", TradePrice));

//Settings.cfg is dependant on the Functions already being loaded
Settings.ParseToolSettings();

// Check user input against function names and aliases and execute the matching function
Settings.ExecuteAliasMatch(_strdup(argv[1]), Settings, argc, argv);
}

```