### When first use Visual Studio to build a project, its easy to get lost because of the complex interface such as tool bars, bugging mode and etc.

### This page will list all the problems and details I found when using Visual Studio as my IDE to build my Scanner project.

* [Back Home](https://github.com/hellcy/Scanner/wiki)

* [Install and Use Nuget package](https://github.com/hellcy/Scanner/wiki/Install-and-use-Nuget-packages)

* [Can't See Class Level Variables When Debugging in Visual Studio 2017](https://github.com/hellcy/Scanner/wiki/Can't-See-Class-Level-Variables-When-Debugging-in-Visual-Studio-2017)

* [Customize Toolbars](https://github.com/hellcy/Scanner/wiki/Customize-Tool-Bars)

## “The breakpoint will not currently be hit. The source code is different from the original version.” when debugging

* Right click on the project folder inside the solution explorer and choose to Clean. Build a new version of the project and the breakpoint will work again.

## intellisense not working for javascript

* This is because of the new javascript language service http://aka.ms/JavaScriptExperimental

* To disable and bring back JS, go to: Tools - Options - text editor - Javascript/Typescript - Language service - General and disable the very first option.