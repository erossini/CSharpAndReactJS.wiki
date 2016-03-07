To start to understand ReactJs my way is:
* open Visual Studio
* create a new project
* select in the sidebar Online and then search "react"
* use find a "React.js Starter Kit"

With it you can understand a common structure of a React project, create some new pages, components and so on.

For your first project follow the instruction on readme.txt

> Microsoft added native support in all version of Visual Studio 2015 for ReactJS 

## Visual Studio editing of JSX
You can make Visual Studio display a .jsx file with javascript formatting. In Visual Studio open **Tools** > **Options** > **Text Editor** > **File Extensions**. Set extension to "**jsx**" and select the javascript editor and click "**Add**". You may need to close and reopen VS to see the changes. If you keep your render() method at the bottom of your .jsx file, it works pretty well. 

### Breakpoint
When you run your web app in Visual Studio, a new folder opens up in your Solution Explorer window named "Script Documents." The code from your transformed .jsx files are joined together into this "script block" file. You can add breakpoints here after starting the web app in Visual Studio, once the web page has loaded. 

Admittedly, these breakpoints are lost as soon as your stop the debugger. The next time you run your program, you have to set them again. But at least you can get your foot in the door. 

If you want to break into the code that has already run before the web page is full loaded, add an _alert("here");_ command in the jsx just before the line you want to break into. Run the code, and when the popup appears, don't press OK. Switch to the VS debugger, add your breakpoint in the script block file, and then press the OK button. The code should stop immediately on your breakpoint.

## ReactJS.net
[ReactJS.net](http://reactjs.net/) makes it easier to use Facebook's React and JSX from C# and other .NET languages, focusing specifically on ASP.NET MVC (although it also works in other environments). It assumes you already have some basic knowledge about React.

Happy coding!
