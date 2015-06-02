# Your first Mvvm-WinForms App

MvvmForms provides two major features:

* A series of controls which allow you to build Windows Forms front ends (forms, user controls) in a much quicker, and for the user of your application in a much more convenient way than with the controls which are included in Windows Forms by default.
* A MvvmManager component which allows you to bind your ViewModels against a Windows Forms View (form, usercontrol).

In contrast to approaches which already exist, MvvmForms does not require special controls to provide you with a rich designer support. You can use ANY existing controls you would normally use to create your View. The MvvmManager provides the Designer support at Design time and the binding-support at runtime.

So, you can use MvvmForm's additional controls to save development time, but for the actual Mvvm experience, you just need the MvvmComponent.

Before you start, it is important to know, that there is no setup you need to run in ordner to see and actually use the controls at design time. Everything comes in NuGet packages. That also means, there is a little more effort than usual to get the MvvmForms controls showing up in the toolbox at the beginning of each WinForms Mvvm project - but on the other hand you don't have the hazzel of breaking compeltations due to missing or mismatched licence files, updates via setups, registrtations issues and such.

To get started, just...

1. Create a new Windows Forms Project. Call the project MvvmCalculator.

