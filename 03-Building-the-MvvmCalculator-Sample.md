Building the MvvmCalculator example
-----------------------------------

Now you are all set to start with the actual design of your program, and
of course: We will develop two versions of it. First is Windows Forms.
We do that with CSharp for the Frontend. You will notice, that – besides
one little detail – there is nothing actually new to learn here. You
design the front-end with the controls you know. Only difference: We
place the Mvvm manager component in the component tray of the Form, and
we call the whole thing not simply form, but View. Fullstop.

And then, there is the ViewModel, and for now particular reason but for
Arbitrariness we choose VB as our language, here. This is, were we
implement the actual logic of the software. And then…marriage! We join
ViewModel and Model with the MvvmManager-Component, and voila: There is
our little Mvvm-driven calculator.

And to demonstrate, that our ViewModel is actually fully compatible to
XAML, we take this VB ViewModel, we create a View in a Windows 10
Universal App, and schwupps:[^1] We have the second version of our
calculator running on Windows 10 Desktops, Tablets and Phone. In less
than 15 minutes. So, let’s go!