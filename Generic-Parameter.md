# Abstract [Parameter\<T\>](https://github.com/typicalHuman/CyberConsole/blob/master/Command/Scripts/Parameter.cs) class

Class has some new functions to provide several facilities. Additions:

1. **Generic type T** is needed for defining parameter value type, if you want to include some strong typing rules (by default it's string).
2. **IParameterParser\<T\>** - parser to exclude data by regex rules.
3. **GetParameter(string parameterText)** method - is needed to convert string input line into [IParameter](https://github.com/typicalHuman/CyberConsole/wiki/IParameter).