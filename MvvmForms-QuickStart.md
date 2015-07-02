MvvmForms Quickstart
====================

MvvmForms is a library collection consisting of Windows Forms controls
and components, and it provides a rich design time experience. But
MvvmForms is not just another control library – it provides two major
features:

-   **NullableControl Collection, to quickly build robust data
    entry forms.** MvvmForms provides a collection of controls which
    allow you to build Windows Forms front ends (forms, user controls)
    in a much quicker way resulting in a really convenient UI experience
    for the user of your Application – including controls to collect
    type-aware data like Numeric, Integer, Date, single-line and
    multi-line text. Type aware in this context means: Every control has
    a Value property of a certain Nullable Type. You have a direct
    counterpart to your business class (ViewModel class), and thus your
    data-centric forms become much more robust and easier to maintain.

-   **MvvmManager component, to turn your simple Windows Forms into a
    real Mvvm-View** which consume fully XAML-compatible ViewModels.
    Yes, that’s right. If you already have a Silverlight or a WPF or a
    Windows Universal App which uses the Mvvm paradigm, you can reuse
    the same code and the same converters in Windows Forms. If you
    already have a Windows Forms App, and you want to avoid to write the
    same App twice – use the Mvvm paradigm also in Windows Forms, and
    reuse the resulting ViewModels in Silverlight, WPF, Windows
    Universal Apps or even on Android or iOS-Devices in Xamarin.

IMPORTANT:

In contrast to some already existing approaches, MvvmForms does
***not*** require special controls to provide you with a rich designer
support. You can use ANY existing controls you would normally use to
create your View. The MvvmManager component provides the Designer
support at Design time and the binding-support at runtime.

So, you can use MvvmForm's additional controls to save development time
when designing your forms, but for the actual Mvvm experience, you just
need the MvvmManager Component.

This chapter is concentrating on only one Component in that controls
library – the MvvmManager - Component. But before we go into Medias res
– let’s do the necessary preparation first, the shopping before the
cooking, if you will.