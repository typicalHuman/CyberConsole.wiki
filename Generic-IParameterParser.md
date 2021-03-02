# [IParameterParser \<T\>](https://github.com/typicalHuman/CyberConsole/blob/master/Command/Scripts/Interfaces/IParameterParser.cs)

It's interface designed to ensure parameters parsing. It consists of:

1. **Generic type \<T\>** - parameter value type (look [prev.](https://github.com/typicalHuman/CyberConsole/wiki/Generic-Parameter)) ;
2. **T Parse(string input, out Error error)** - method for parsing input (it returns T type value);

Parsers are the main tools for excluding dynamic data and you need to implement them if you want to process console commands. There're 2 types of parsers:

1. **Parameter parser**;
2. **Command parser** - is more global parser for dividing commands into 3 parts (identifier, parameters, attributes);