### Creating the ViewModel in a special PCL Project

Up to now, we’ve been completely in CSharp. But MvvmForms works in and
for CSharp as good as for Visual Basic. So let’s say for balance’s sake
– let’s create the ViewModel in Visual Basic.

Before we create our class, let’s think about the next step. Does it
make sense to put the ViewModel class into the same assembly as the
View? Think about it: The separation of the code which is controlling
the View is necessary to avoid dependencies with the selected UI
paradigm. Does it then really make sense to put the ViewModel in the
same assembly as the View? Of course not! We want to reuse the ViewModel
in as many places as possible.

![](https://github.com/ActiveDevException/MvvmForms/blob/master/Media/2015-06-25%2016_15_18-MvvmCalculator%20-%20AddPCLToSolution.png)

**Fig. 7:** Adding the Portable Class Library Project…

So, we should not only place the ViewModel in a separate assembly – this
assembly should have some special properties: It should be able to be
referenced from totally different platforms: Windows Forms, Windows
Phone, Windows Store Apps, it should be working on the Windows 10 UAP,
ideally, it should also work under Android and iOS. In other words, it
should be as portable as possible. Good news: There is a special project
type, available to CSharp and Visual Basic, which provides exactly that,
and that also is the reason why it’s call *Portable* Class Library, or
PCL for short.

![](https://github.com/ActiveDevException/MvvmForms/blob/master/Media/2015-06-25%2016_15_55-PCLTarget.png)

**Fig. 8:** …and selecting the target platforms.

After you selected the desired target platforms, you’re good to go – so,
let’s start coding!

The first thing we want to do is preventing us to write too much code.
You saw, what kind of effort it was, just to hook up one single property
so it would be able to communicate whenever it got change. A typical LOB
Application has tens or hundreds of ViewModels, each of which holds
again the same amount of properties. Now, that would be too much of
typing alone to get some actual work done. Out of that reason, we
created a bunch of helper classes to speed up the coding, and as with
the main MvvmForms library, you can add that helper classes to the
project – again via NuGet.

To this end, in the solution explorer, find the new Portable Class
Library project, open the context menu, and select *Manage NuGet
Packages*.

![](https://github.com/ActiveDevException/MvvmForms/blob/master/Media/2015-06-26%2015_34_40-AddMvvmFormsBaseNuGet.png)

**Fig. 9:** Adding MvvmFormsBase library to your project

The classes in this library help you in various scenarios. For our
simple sample, we need a class which is called *MvvmBase*. This class
allows for properties to be implemented in a rather easy way, and to see
how this works, add a new class to the project and call this class
*MainViewModel.vb*.

So, let’s start simple. Before we implement all the requirements of our
App, we should for now concentrate on a rather simple task. Let’s say,
we first want to implement a property which receives the entered
formula, math expression (or however you would call it), calculates it,
and displays the result of that formula in the View’s label.

For that, we need at first three properties, two of which we call
*EnteredFormula* and *Result*, reflect the *TextBox* and the *Label*
control, and are really easy to implement:

    ''' <summary>
    ''' Represents the math term as it is currently in the editable field.
    ''' </summary>
    ''' <returns></returns>
    Public Property EnteredFormula As String
        Get
            Return myFormular
        End Get
        Set(value As String)
            SetProperty(myFormular, value)
        End Set
    End Property

    ''' <summary>
    ''' Represents the result displayed on top of the entry field after the calculation of the math term.
    ''' </summary>
    ''' <returns></returns>
    Public Property Result As String
        Get
            Return myResult
        End Get
        Set(value As String)
            SetProperty(myResult, value)
        End Set
    End Property

Here you see the nice thing about *MvvmBase*. It implicitly implements
the interface *INotifyPropertyChanged*, so the *NotifyPropertyChanged*
Event, which we learned about, is present in the base class already.

*SetProperty* in those two properties takes care about raising the event
AND it uses a neat trick to pass the property’s name to a new Instance
of *NotifyPropertyChangedEventArgs* so that if you ever were to rename
the property, you would not have to adjust the string with the
property’s name which gets passed to the *EventArgs*, and finally to the
connected listeners.[^2]

The third property is a little bit tricky to understand at first, so
let’s take a look, how it is constructed and used. Here is the code:

    Private myCalcCommand As RelayCommand

    ''' <summary>
    ''' Initializes a new instance of this ViewModel.
    ''' </summary>
    Sub New()
        myCalcCommand = New RelayCommand(AddressOf CalcCommandProc,
                                         AddressOf CanExecuteCalcCommand)
    End Sub


    ''' <summary>
    ''' Method, which is executed, when the related command is invoked.
    ''' </summary>
    ''' <param name="param"></param>
    Private Sub CalcCommandProc(param As Object)
            myFormulaEval = New FormulaEvaluator(EnteredFormula)
            Result = myFormulaEval.Result.ToString
    End Sub

    ''' <summary>
    ''' Method, which finds out, if the command can be executed at the moment.
    ''' </summary>
    ''' <returns></returns>
    Private Function CanExecuteCalcCommand() As Boolean
        Return True
    End Function

So, let’s keep in mind, what we want to achieve: We need a property,
which gives access to a method, which then again should be executed when
something happens in the View – in our case, when the *CommandButton* is
clicked. The *CommandButton* control has a similar property, which is
kind of the equivalent to our ViewModel-Delegate-Property, as a Form’s
Label’s *Text* property in a View would be the equivalent to a property
of type *string* in a ViewModel. The *CommandButton* (not only in
MvvmForms, but also in WPF, Silverlight, Windows Phone, Windows Store
and Universal Windows 10 Apps) has a property of type *ICommand*.
*ICommand* is an interface which expects a class that is implementing it
to provide an *Execute* method as well as a *CanExecute* method. And
here comes the workflow:

When the ViewModel provides a property of a type which implements
*ICommand*, then the View gets notified about it, since the ViewModel
implements this property via the *INotifyPropertyChanged* pattern. Since
both properties are from the same Interface type (*ICommand*), the
Button – when pressed – can now indirectly call the *Execute* method.
But it is also able to check via *CanExecute*, if the command is at all
available in the current context.

So, what we have to do now is to firstly have a type, which implements
*ICommand* – and again good news! The *MvvmFormsBase* class library
provides such a type: It’s called *RelayCommand*. So, the property’s
backing field (first line of the code snippet) is defined as
*RelayCommand* (and so will the Property be). The constructor of
*RelayCommand* expects the pointers to two methods: The first method is
the one being executed on command invoking, and the second is the one
which retrieves the availability state.