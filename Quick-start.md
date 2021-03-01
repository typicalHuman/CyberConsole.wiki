   1. Install NuGet package - https://www.nuget.org/packages/CyberpunkConsole
   2. Create the class by template: 
```csharp
    class MyCommand : ConsoleCommand
    {
        /// <param name="commandLineText">Line to process (for getting parameters, attributes and errors if any)</param>
        /// <param name="args">First argument is CyberConsole variable.</param>
        public override void Action(string commandLineText, params object[] args)
        {
            //do some stuff here
                       Message = "This message will display on the screen after action " +
                "(you can change display logic by overriding PrintInfo()";
        }

        /// <summary>
        /// The root of the command.
        /// </summary>
        public override string Spelling { get; protected set; } = "execute_my_cmnd";

        /// <summary>
        /// Array with standard attributes which are supported by command.
        /// </summary>
        public override IAttrib[] StandardAttributes { get; protected set; }
        public override IAttrib[] CurrentAttributes { get; set; }
        /// <summary>
        /// Array with standard parameters which are supported by command. 
        /// (the difference between parameter and attribute is that attribute is constant value 
        /// and parameter is dynamic value which you can parse with the regex functions).
        /// </summary>
        public override IParameter[] StandardParameters { get; protected set; }
        public override IParameter[] Parameters { get; set; }
    }
```
3. Enter the command to the CyberpunkConsole: ' **add_cmnd -f "*path_to_file*"** '

### **DONE!**