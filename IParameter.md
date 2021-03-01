# [IParameter](https://github.com/typicalHuman/CyberConsole/blob/master/Command/Scripts/Interfaces/IParameter.cs)
Parameter is the base of conditional input. IAttribute is signed from the IParameter interface. IParameter contains 2 properties:
1. **Value** - string value of the parameter;
2. **Error** - property for defining syntax errors in the input.

**IParameter**, in turn, is signed from 2 another interfaces:

1. [**IOffset**](https://github.com/typicalHuman/CyberConsole/blob/master/Command/Scripts/Interfaces/IOffset.cs) - interface for defining value position;
2. [**IDescription**](https://github.com/typicalHuman/CyberConsole/blob/master/Command/Scripts/Interfaces/IDescription.cs) - interface for adding description to the parameter;