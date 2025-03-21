# How To Add A Command:
1. Create a class and make it inherit from the `Command` interface.

    1. The `Command` interface has the following methods. Ensure your command uses them correctly.

        * `String getName();` - Returns the text needed to run the command E.G. "/help".

        * `String getDescription();` - Returns a string describing the purpose and input method of your command E.G. "/userinfo @[username]".

        * `void execute(List<String> parameter);` - Execute the purpose of the command, allowing for parameters to be passed in. E.G. "/userinfo @Andy"

2. Instantiate the `CommandHandler` class in the Client.
    1. This class parses the user input, determining if it is a command then executing the command if so. This is done by passing an ArrayList of `Command` objects into the `CommandHandler`.

    * What not to do with `CommandHandler`

        * Do not pass an empty ArrayList into `CommandHandler`, this will result in a `IllegalArgumentException`.

        * Do not include duplicate commands in the command list. this will also result in a `IllegalArgumentException`. This is by design as we don't want developers to accidentally include multiple commands with the same name.

        * Do not include the `Help` command in the command list. As this will also result in a `IllegalArgumentException`. This has been done as due to `Help`'s unique property to need to access every other `Command` type. it is instantiated and handled entirely within `CommandHandler`. Therefore including it in the command list would result in duplicate values.

3. Use the `CommandHandler`'s `String runCommand(String userInput)` method on the user input, this will automatically parse the command type and parameters, and run your commands `execute` method.

# Current Commands:

## Help:
**Called With:** "/help"

**Usage:** Returns a log, containing the list of valid commands, and how to use them.

**Notes:** `Help` is unique command type, as due to its functionality it must be able to access the command list passed into `CommandHandler`. so it is handled entirely within `CommandHandler` and therefore should not be included in `CommandHandler`'s command list.

## Friend:
**Called with: ** "/friend [username]" e.g. /friend bob

**Usage:** Adds the passed username to the locally saved friends list e.g. "/friend bob" adds 'bob' to the friends list. Befriended users can then be identified as those with their username highlighted in bold, green text.

## Exit:
**Called With:** "/exit"

**Usage:** Closes the programs.

**Notes:** Automated testing for this method is impossible due to the nature of the command. As the program would be halted before automated tests can run.