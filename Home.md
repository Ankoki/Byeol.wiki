# 별 - Wiki  

Welcome to the Byeol wiki! You can keep scrolling, or select from the sidebar to find where you want to be.  

## Getting Started  
Implementing Byeol is very easy. You just need to import it from our repository.  
**MAVEN EXAMPLE**  
```xml
	<repositories>
		<repository>
		    <id>Ankoki-releases/id>
		    <url>https://hat.lordoftherin.gs/releases</url>
		</repository>
	</repositories>

	<dependency>
		<groupId>com.ankoki</groupId>
		<artifactId>Byeol</artifactId>
		<version>TAG</version>
	</dependency>
```  
**GRADLE EXAMPLE**  
```gradle
	repositories {
		maven { url 'https://hat.lordoftherin.gs/releases' }
	}

	dependencies {
	        implementation 'com.ankoki:Byeol:Tag'
	}
```  
Make sure to replace `Tag` with the version you would like, more information about builds and such can be found [here](https://hat.lordoftherin.gs/releases/com/ankoki/Byeol).  
  
One final step you will need to take is initiating Byeol. This is super simple, simply add `Byeol.get().setup(this);` into your `JavaPlugin#onEnable()`! You are all set to use all Byeol features.  
  
## Commands  
Commands are a pain to implement. They require multiple classes and converting all your arguments. With Byeol, you no longer have to deal with these issues.  
You can create multiple commands from one class, and there are a bunch of default converters to make sure you can implement arguments easily.  
To do this, you will need to follow these 2 simple steps.  
### Step 1: Creating your method with the `@CommandHook(String)` annotation.  
```java
import org.bukkit.Bukkit;

public class Commands {

    @CommandHook("aespa")
    public void aespaCommand() {
        Bukkit.broadcastMessage("§7Hey! You've executed the §eaespa §7command!");
    }

}
```  
Just like that, we've created the base for a command with no arguments. There are a few tricks you can do with this though.  
If you want to get the Player/CommandSender which executed the command, simply make this your first parameter! Any arguments on top will be added.  
Please note if a player does not input an argument, each parameter will be filled with `null`. Because of this, for now I do not recommend you use primitives in your parameters as it may break a few things.  
Another thing to note is that if you want the `Player` argument first that is **not** the sender, you will always need to add a `Player` or `CommandSender` argument beforehand.  
The reason this is needed is because we cannot tell if you want a custom argument or the sender here!  
And finally, another feature you should be aware of is that if you have a String parameter as your final parameter and the sender inputs multiple arguments for it, they will be joined and given as one String.  
### Step 2: Register your command.  
Now all the 'hard' stuff is out the way, we can now register our class. You can do this through `CommandHandler#registerCommand(Class<?>)`. This method returns true if the registration of all the commands in the class was successful.  
  
And... thats about it. You are free to do as you please with the command!  
However, if there are custom types you wish to be able to convert from a string, keep reading.  
### Argument Converters  
You can also register your own argument converters through our handy class `ArgumentConverter<To>`. You can find a few examples in `com.ankoki.byeol.commands.converters`, it is super simple.  
The `ArgumentConverter<To>#convert(String)` method should convert the given string into your wanted type (defined by To).  
The `ArgumentConverter<To>#getReturnType()` method should return the class of the type, as I cannot get that at compile time.