# Main components

All commands can contain 3 types of data: 
1. **Command spelling/identifier** (required);
2. **Parameters** (optional);
3. **Attributes** (optional);

The class inherited from **ICommand** should contain info about optional components (parameters and attributes). You can set the range of the possible optional components to parse. *Attributes* are *constant*, *parameters* are *dynamic*. In the next sections we will describe each of that components. 
