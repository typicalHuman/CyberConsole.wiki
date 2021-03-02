# [ConsoleCommand](https://github.com/typicalHuman/CyberConsole/blob/0311ac4822f2631ad3137b5fb7ae5115e460c438/Command/Scripts/ConsoleCommand.cs)

ConsoleCommand is abstract class which extends from [**ICommand**](https://github.com/typicalHuman/CyberConsole/blob/0311ac4822f2631ad3137b5fb7ae5115e460c438/Command/Scripts/Interfaces/ICommand.cs) interface. ConsoleCommand has many protected methods to help you define errors and parse parameters. 

Helpful methods: 

1. **IsCorrectParameters(bool isRequiredParameters = false)** - bool method for defining is there any errors in parameters (or mb there's no parameters, but you require some of them);
2. **SetParameters<T, U>(string commandLineText)** - method for finding, parsing and setting parameters with *T* type and *U* value type.
3. **GetErrorMessage(string commandLineText)** - if you were found any errors you can call that method to summarize all of them (errors messages takes from **IParameter.Error.Message** property);
4. **IsCorrectSyntax(bool isRequiredParameters = false)** - bool method which checks parameters on the availability of any errors (like null value or unclosed quotes);
5. **ExtractAttributes(IParameter[] parameters)** - because all attributes are signed from [IParameter](https://github.com/typicalHuman/CyberConsole/wiki/IParameter) that means some attributes can be defined as parameters, this method exclude all attributes from parameters array;