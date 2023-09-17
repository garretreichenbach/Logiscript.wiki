# LuaMade Documentation

# Info

## Description:

LuaMade is a StarMade mod that adds scriptable consoles to the game using the Lua language.

## Contributing:

This wiki is very WIP and I ask that people help make suggestions and contributions to this wiki.

There is an in-game glossary which is far more complete than this page. Therefore I need help to take entries from [here](https://github.com/garretreichenbach/Logiscript/blob/987c73501a8c1d28b9c150951b0dc617b48154e4/src/main/java/luamade/LuaMade.java#L150) and help post them here as well as to explain some of the concepts here.

# Concepts

## Channels:

## Saved Variables:

## Entity vs RemoteEntity:

## Shield vs ShieldSystem:

# API Functions

## Console:

- `getTime()` - Returns the current system time.
    - **Example:**
        
        ```lua
        print(getTime())
        ```
        
        Prints the current time to the screen.
        
- `getBlock()` - Returns the block object this script is running on.
    - **Returns:** A `Block` object
    - **Example:**
        
        ```lua
        print(getBlock():getId())
        ```
        
        Prints the id of the block the script is running on.
        
- `setName(name<String>)` - Sets the name of this console.
    - **********************Arguments:**********************
        - `name<String>` - The name to set
    - ************Example:************
        
        ```lua
        setName("BruhConsole 3000")
        ```
        
        Sets the console’s name to “BruhConsole 3000”.
        
- `getName()` - Gets the name of this console.
    - ******************Returns:****************** The name of this console
    - ****************Example:****************
        
        ```lua
        print(getName())
        ```
        
        Prints the name of the console to the output.
        
- `print(message<String>)` - Prints a message to the output.
    - **Arguments:**
        - `message<String>` - The message to output
    - **Example:**
        
        ```lua
        print("Amogus")
        ```
        
        Prints “Amogus” to the output.
        
- `printColor(color<Double[4]> , message<String>)` - Prints a colored message to the output.
    - **Arguments:**
        - `color<Double[4]>` - The RGBA color of the message
        - `message<String>` - The message to output
    - **Example:**
        
        ```lua
        local color = {1.0, 0.0, 0.0}
        printColor(color, "Amogus")
        ```
        
        Prints “Amogus” to the output in red.
        
- `printError(message<String>)` - Prints an error message to the output.
    - **Arguments:**
        - `message<String>` - The error message to output
    - **Example:**
        
        ```lua
        printError("oopsie woopsie")
        ```
        
        Prints an error “oopsie woopsie” to the output.
        
- `getChannel(name<String>)` - Returns a channel by it’s name.
    - **Arguments:**
        - `name` - The name of the channel
    - ****************Returns:**************** A `Channel` object
    - **Example:**
        
        ```lua
        local channel = getChannel("My Channel")
        ```
        
        Fetches a channel by the name of “My Channel”.
        
- `createChannel(name<String>, password<String>)` - Creates a new channel with the specified name and password.
    - ********************Arguments:********************
        - `name` - The name of the channel
        - `password` - The password used to access the channel
    - ****************Returns:**************** A `Channel` object
    - ****************Example:****************
        
        ```lua
        local channel = createChannel("bruh", "sus")
        ```
        
        Creates a new channel called “bruh” with the password of “sus”.
        
- `sendMail(playerName<String>, subject<String>, message<String>)` - Sends mail to the specified player from this console.
    - ********************Arguments:********************
        - `playerName<String>` - The name of the player to send mail to
        - `subject<String>` - The subject of the mail
        - `message<String>` - The message of the mail
    - **Example:**
        
        ```lua
        sendMail("ur mom", "about last night", "trollface\n- from epictroller69")
        ```
        
        Sends the following message to the player “ur mom”
        
        > ********************Recipient:******************** ur mom
        **Subject:** about last night
        **Message:**
        trollface
        - from epictroller69
        > 
- `setVar(name<String>, value<Object>)` - Sets the value of a variable saved in this console.
    - ******************Arguments:******************
        - `name<String>` - The name of the variable
        - `value<Object>` - The value to set
    - ****************Example:****************
        
        ```lua
        setVar("is red sus", true)
        ```
        
        Sets the variable “is red sus” to *true*.
        
- `getVar(name<String>)` -  Returns the value of a named variable or `nil` if it wasn’t found.
    - **************Arguments:**************
        - `name<String>` - The name of the variable
    - **Returns:** The value of a named variable or `nil` if it wasn’t found.
    - ****************Example:****************
        
        ```lua
        setVar("bruh moment", true)
        print("Bruh Moment Detector: " .. getVar("bruh moment"))
        ```
        

## Block:

## BlockInfo:

## Inventory:

## ItemStack:

## Entity:

## RemoteEntity:

## EntityAI:

## Fleet:

## FleetCommand:

## Reactor:

## Chamber:

## UsableChamber:

## ShieldSystem:

## Shield:

## Thrust:

## Shipyard:

## Thrust:

## Shipyard:

## Faction:

## Channel:

## Vector3: