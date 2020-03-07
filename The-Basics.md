# The Basics
##
First thing first is what ide do you use? Me personally uses Visual Studio 2019, and that is what I will do this tutorial in. But you can use any ide, such as Visual Studio Code.
##
Next things you need to do is make the project. we will be using the Console App (.NET Framework).
##
Ok now, lets add the discord.net dependencies to the project. 
1. Go to Tools -> NuGet Package Manager -> Manage NuGet Packages for Solution...
2. Then go to the Browse Tab, then type in the search bar discord.net
3. Click on the first result, and click the check box, then Install
 - If a pop-up appears called Preview Changes, just click ok
4. A pop-up will appear called License Acceptance, click "I Accept", then wait.
##
Now we can start programming. First thing first is what we need. Go to the Program.cs file. and add to your file under the `using System.Threading.Task;`
```
using Discord;
using Discord.Command;
using Discord.WebSocket;
```
Next, we are going to define 2 Variables.
```
private DiscordSocketClient client = new DiscordSocketClient(new DiscordSocketConfig{
  LogLevel = LogSeverity.Debug
});
private CommandService command = new CommandService(new CommandServiceConfig{
  LogLevel = LogSeverity.Debug,
  CaseSensitiveCommands = true,
  DefaultRunMode = RunMode.Async
});
```
DiscordSocketClient is the bot, aka the client. This will allows us to connect to the bot, and do things to it. DiscordSocketConfig is will allow us to customize things, usually its used for logs. LogLevel will set how descriptive we want it to be, we are going to set it to be Debug for now, so it will be really descriptive. CommandService allows us to use the Command Tags in the code, you will see this later on. CommandServiceConfig is just like DiscordSocketConfig, But its for the commands. LogLevel is the same thing, CaseSensitiveCommands will make the commands to be case sensitive. and we want this to run in Asynchronous so we are going to make DefaultRunMode to be RunMode.Async.

Next we are going to define the prefix and the token.
```
private string prefix = "<PREFIX>";
private string token = "<YOUR_TOKEN>";
```
replace <PREFIX> with the desired prefix you want to use. and replace <YOUR_TOKEN> with your bot token.

Next We are going to make a method. we will call it MainAsync. then we will link it to the Main Method. should look like this 

```
static void Main(string[] args)
  => new Program().MainAsync().GetAwaiter().GetResult();

public async Task MainAsync(){

}
```
