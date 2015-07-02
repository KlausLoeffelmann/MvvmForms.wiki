Creating a New WinForms Project, Adding the NuGet Packages, and populating the Toolbox
--------------------------------------------------------------------------------------

In Contrast to more expensive Control libraries, which often come with a
VSIX-Installer or even with a big Installation package, we at
ActiveDevelop decided to choose another approach – and we had good
reason for that because of the experience with those libraries we made
ourselves:

-   When working on customer projects, we always had trouble with the
    typical WinForms control library license files, especially when
    working in a team and checking Windows Forms Form files in and out
    from NuGet or Team Foundation Server. So – there is no license file,
    there is no restriction. You can use the MvvmManager-Component and
    the MvvmForms Controls where ever you want. Install them on as many
    machines you as a developer is working on. Just and please care
    about your license, when you use MvvmForms in commercial projects.

-   We love NuGet, because it’s the easiest way to keep component
    libraries up to date. Thus, MvvmForms is a pure NuGet package, but
    this has one little drawback: There is no automatic population of
    the Visual Studio toolbox on setup, because there is no
    typical setup. Instead, you have to do some tiny additional steps
    before you start your project, and you have to that on every
    computer you or a colleague of yours need to add new MvvmForms
    controls to that project. And that goes like this:

1.  Create your new Windows Forms Project. In this sample, we go with
    the name ***MvvmCalculator***, because that’s exactly what
    we’ll building. We don’t care really, if that is in CSharp or Visual
    Basic, even if we love Visual Basic! That’s, btw, the reason why big
    chunks of MvvmForms have been written in Visual Basic. But:
    MvvmForms works with VB and CSharp. Probably even with FSharp, but
    who knows that!

2.  **IMPORTANT:** MvvmForms needs at least the Framework 4.5.1 to
    work properly. So, make sure you change the Framework version for
    your project accordingly. To this end, right-click on the project in
    Solution-Explorer, pick Properties and wait until you see this
    dialog:

![](https://github.com/ActiveDevException/MvvmForms/blob/master/Media/2015-06-08%2010_30_47-SwitchToNET451.png)

**Fig. 1:** Changing the Framework Version of your Windows Forms App to
at least 4.5.1 is essential for MvvmForms to work

1.  Open the NuGet package manager for the just created Windows Forms
    project of your solution. Since we’re still BETA at present, make
    sure the ***Prerelease*** checkbox is checked, and then search
    for MvvmForms. You should see about the same what you can see in the
    screenshot below.

![](https://github.com/ActiveDevException/MvvmForms/blob/master/Media/2015-06-08%2010_15_30-MvvmCalculator%20-%20NuGetPackAdd.png)

**Fig. 2:** Finding the MvvmForms NuGet Package

1.  Click on ***Install***. In the Package Manager Console Window, you
    should see the corresponding installation log, and that the adding
    of the reference from the project to the MvvmForms DLLs
    *ActiveDevelop.EntitiesFormsLib.dll* and *MvvmBaseLib.dll* really
    worked:

![](https://github.com/ActiveDevException/MvvmForms/blob/master/Media/2015-06-08%2018_09_32-MvvmCalculatorAddedReferences.png)

**Fig. 3:** Check, if the references have been added

1.  And now: Build the solution. I know – actually there is nothing the
    build at this stage, but was starting the build does is copying the
    MvvmForms libraries to your project’s bin folder – and that is
    exactly where we need them, because:

IMPORTANT

Populating the toolbox of Visual Studio by simply dragging MvvmForms’
main assembly to it only works, if both MvvmForms Dlls are together in
the same folder. So, starting the build causes all the necessary Dlls
come together exactly in the place where we need them.

1.  So, to make the Toolbox later look really professional (and as
    installed in a DevExpress-ish style :-), open the context menu by
    right-clicking over the VS toolbox, and add a new tab first, which
    you preferably call MvvmForms:

![](https://github.com/ActiveDevException/MvvmForms/blob/master/Media/2015-06-08%2010_20_23-MvvmCalculator%20-%20NameToolboxTab.png)

**Fig. 4:** Adding a new tab to the toolbox.

1.  And now comes the magic moment: Show all files of your project by
    clicking on the corresponding icon in the Solution Explorer’s
    toolbar, find your project’s bin folder, and from the Solution
    Explorer’s context menu, pick ***Open Folder in File Explorer***.

2.  Find the assembly-dll named ***ActiveDevelop.EntitiesFormsLib,***
    and drag it into that free space below the toolbar register’s name.
    Depending on which Visual Studio version you’re using, you should
    see something like this:

![](https://github.com/ActiveDevException/MvvmForms/blob/master/Media/2015-06-03%2018_31_48%20-%20Toolbox_in_VS2013.png)

**Fig. 5:** MvvmForms controls in the toolbox after dragging the DLL to the toolbox tab

Do you see the same toolbox configuration? Great! You can start using
the toolbox know, and we’ll start by seeing the MvvmManager component in
action with our first little MvvmCalculator example: