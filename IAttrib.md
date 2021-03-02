# [IAttrib](https://github.com/typicalHuman/CyberConsole/blob/0311ac4822f2631ad3137b5fb7ae5115e460c438/Command/Scripts/Interfaces/IAttrib.cs)

**IAttrib** is the interface which extends from [IParameter](https://github.com/typicalHuman/CyberConsole/wiki/IParameter) interface for implementing elementary basis (like string value, comparison, offset). It has constant value, but the main difference between parameter and attribute is that attribute has its own **Action** logic (with the function and result message). Attribute is deficient command in that way.

[SaveAttribute](https://github.com/typicalHuman/CyberConsole/blob/0311ac4822f2631ad3137b5fb7ae5115e460c438/Command/Scripts/StandardAttributes/SaveAttribute.cs) example: 

```csharp
        /// <summary>
        /// Ctor for initializing saving filter.
        /// By default: text files and all files.
        /// </summary>
        public SaveAttribute(string filter = "Text files (*.txt)|*.txt|All files (*.*)|*.*")
        {
            Filter = filter;
        }

        public void Action(object[] args)
        {
            if (args == null || args.Length < 1)
            {
                Error = new NullValueError();
            }
            else
            {
                SaveFileDialog saveFileDialog = new SaveFileDialog();
                saveFileDialog.Filter = Filter;
                if (saveFileDialog.ShowDialog() == true)
                {
                    File.WriteAllText(saveFileDialog.FileName, args[0].ToString());
                }
                
            }
        }

 ```