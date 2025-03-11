# Comment Documentation 

## How to add a command:
1. Create a class and make it inherit from the `Command` interface.

    1. The `Command` interface has the following methods. Ensure your command uses them correctly.

        * `String getName();` - Returns the text needed to run the command E.G. "/help".

        * `String getDescription();` - Returns a string describing the purpose and input method of your command E.G. "/userinfo @[username]".

        * `void execute(List<String> parameter);` - execute the purpose of the command, allowing for parameters to be passed in. E.G. "/userinfo @Andy"

2. Instantiate the `CommandHandler` class.
    1. This class parses the user input, determining if it is a command then executing the command if so. This is done by passing an ArrayList of `Command` objects into the `CommandHandler`.

    * What not to do with `CommandHandler`

        * Do not pass an empty ArrayList into `CommandHandler`, this will result in a `IllegalArgumentException`.

        * Do not include duplicate commands in the command list. this will also result in a `IllegalArgumentException`. This is by design as we don't want developers to accidentally include multiple commands with the same name.

        * Do not include the `Help` command in the command list. As this will also result in a `IllegalArgumentException`. This has been done as due to `Help`'s unique property to need to access every other `Command` type. it is instantiated and handled entirely within `CommandHandler`. Therefor including it in the command list would result in duplicate values.

3. Use the `CommandHandler`'s `String runCommand(String userInput)` method on the user input, this will automatically parse the command type and parameters, and run your commands `execute` method.