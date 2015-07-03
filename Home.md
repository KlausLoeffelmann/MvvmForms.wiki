# Welcome to the ActiveDevelop MvvmForms Wiki!

Windows Forms is still the most frequently used paradigm for creating fast, responsive SmartClient Applications for the Windows Desktop. Unfortunately, it's not compatible with the MVVM/XAML-Standard of the modern "Cloud first/Mobile First" world, so reusing the codebase for certain parts of your monolithic WinForms App is almost impossible. Or is it? What, if you could apply the popular MVVM Pattern to your WinForms App in a really feasible, developer-friendly way? Well - take your time, read this Wiki, and find out yourself!  

![](https://github.com/ActiveDevException/MvvmForms/blob/master/Media/2015-06-26%2015_34_40-TitlePlaceholder.png)

Before you start with MvvmForms, you should familiarize yourself with the basic knowledge of the Mvvm-Pattern, first = and this Wiki helps you with that. Most of all, you should know about how to implement a ViewModel, what the INotifyPropertyChanged interface is for, how you could use classes like BindableBase or MvvmBase in the MvvmFormsBase NuGet to simplify the effort of creating ViewModel classes, and - for that to end - how to deal with NuGet-Packages and Portable Class Libraries. 

If your familiar with all that - you're all set! You could then also jump to the chapter [MvvmForm's MvvmManager Component in Action](https://github.com/ActiveDevException/MvvmForms/wiki/03.4-MvvmForm's-MvvmManager-Component-in-action), to concentrate on how to apply Mvvm with Windows Forms and ActiveDevelop's MvvmForms library.

**Important:** ActiveDevelop developed MvvmForms to help customers with their existing migrations from Windows Forms (often VB, sometimes CSharp) into the modern, Mvvm-driven world. We understand that you put years of work and experience into your current WinForms solutions, and in many cases there is simply no way to throw all that away and start completely over with a solution based on XAML-based UI-technology. You probably know that for having a perfect architechture you might exactly do that and start from scratch with WPF or Windows Runtime or Silverli....oh, sorry, that probably not. But, that's not gonna happen, right? You probably have a team working to fullfill your customers wishes, and they surely do that brilliantly. But can they stop doing their daily tasks for two years or even for longer to come up with the redesign of your software? Probably not. So, if you have the luxery to start from scratch, then MvvmForms is most likely _not_ for you. But if you need a **feasable** way from the old Code-Behind paradigm into the new Mvvm-driven world, where you can use your ViewModels you're going to create not only for the new features of your old software, but also for the new Mobile First/Cloud First-based product which can emerge from that, _**MvvmForms is definitely for you.**_ But: Be aware! There is so much to consider if you have a big solution to migrate, you should probably get help. And once your at it: Give _us_ a chance to help you do the transition: email us at MvvmForms@activedevelop.de!

## Sample code of this wiki documentation

Note: The documentation is not complete, yet. The documentation in this wiki builds a sample, which you find in the sample folder in this repository, named MvvmCalculater. This sample consists of three projects:

- The Windows Forms, with the WinForms View
- A portable class library with the ViewModel
- A Windows 10 UWA, which uses the exact same ViewModel

So, if you curious how all the parts come together, just load that sample with Visual Studio 2015. If you want to deploy the Windows 10 App locally, please note, that you have to enable the Developer Mode of Windows 10, otherwise the deployment fails. To this end, go to Settings, Updates and Security, and For Developers. There you can enable the Developer Mode.

