
# Windows 11 Smoke Effect
Along with new materials, Windows 11 also provides a new type of effect called the Smoke Effect.

Traditionally the dialog boxes appearing on top of an existing Window cause no visual changes to the parent Window or Form that triggered the newly created dialog. Because often the same colors, themes, and styles are used across widgets, this causes a slight challenge in being able to distinguish the parent window and the newly created dialog. The problem is more apparent in the case of the application Windows/Forms hosting a huge number of UI controls.

Microsoft however starting from Windows 11 provides a new effect to help distinguish the dialog on top versus the application windows underneath. This effect is called the Smoke effect.

As quoted from Microsoft Windows 11 design guidelines,

> “Smoke emphasizes an important UI surface by dimming the surfaces beneath so that they recede into the background. Smoke is used to signal blocking interaction below a modal UI such as a dialog.
> Smoke is not mode aware; it is always translucent black in both light and dark mode.”

Source: [Windows 11 smoke effect](https://docs.microsoft.com/en-us/windows/apps/design/signature-experiences/materials)

![Windows 11 smoke effect](https://github.com/Leghari-K/SmokeEffect/blob/main/images/smoke_example.png)
(Image: Smoke effect example) Source: [Microsoft](https://docs.microsoft.com/en-us/windows/apps/design/signature-experiences/images/materials_smoke_hero_1880.png)

Worth noting is that the same color scheme, a gray color, applies to both light and theme variants of smoke effect, because the gray color is about 50% offset to both light and dark dialog boxes and makes parent windows equally distinguishable.

# Smoke Effect support in RAD Studio

Dialogs in Windows VCL applications appear without changing the parent Window colors, as shown in the screenshot below.

![Default VCL Dialog](https://github.com/Leghari-K/SmokeEffect/blob/main/images/default_VCL_dialog.png)

(Image, VCL Windows applications, Default dialog, and parent window colors)

Windows 11 Smoke Effect support is currently limited to Windows 11 specific UWP applications only. Microsoft may eventually extend Smoke effect support for traditional Win32 and .NET (WinForms, WPF) applications.

Since VCL is Windows-based and its implementations of common controls are wrappers of the Windows API, thus it is close to the ground and fully native. 
The behavior & looks of VCL applications is expected to be the same as that of Win32 and .Net applications on Windows 11. This applies to both Delphi and C++ applications.

Fortunately, VCL is very flexible and supports manually adjusting forms to modify background colors, translucency, and other attributes to replicate almost similar results as the Windows 11 default Smoke effect. 


## Creating Smoke Effect in Windows VCL Application (C++ Builder)

In the following sections, we’ll create two different projects in RAD Studio 11 to cover both C++ and Delphi versions of the smoke effect. Since the same smoke effect applies to both dark and light themes, no separate projects are required to be created for light and dark versions.


As seen in the screenshot above, the default VCL Form background color best resembles the traditional Windows look and feel, and rightly so. As evident from the screenshot, dialog appearing on top of the main form does not impact its colors, transparency, or other attributes.

The smoke effect however suggests using slightly dimmed colors to highlight the dialogs as demonstrated using the Windows Terminal application.

![Windows Terminal Without Smoke Effect](https://github.com/Leghari-K/SmokeEffect/blob/main/images/terminal_nosmoke.png)


The appearance of Windows terminal application based on Windows 11 design guidelines is as shown below,

![Windows Terminal with SmokeEffect](https://github.com/Leghari-K/SmokeEffect/blob/main/images/terminal_smoke_effect.png)


To achieve similar outcomes and in order to make the overlaid Windows resemble like Windows 11 smoke effect, we need to make a few adjustments as follows,

    • Dim the color of the form underneath as well as the form contents, to grey when a dialog appears is on top of it.
    • Change the color, transparency, and appearance of the form to default when a dialog is on top of it is closed.

**The most optimal approach to replicate this effect is by creating a new Form on top of parent windows, with a black background and some transparency**

The form is implemented in and displayed using the **enableSmokeEffect()** function.
The **disableSmokeEffect()** hides the temporarily created form and thus the window appears back to normal.

As noticed above we need to determine the form being shadowed by a dialog and when it becomes a top window itself active. This can be achieved by setting the **OnActivate()** and **OnDeactivate()** events for the Form.

* We call a method **disableSmokeEffect()** when OnActivate event occurs.
* We call a method **enableSmokeEffect()** when OnDeactivate() event occurs.

The events should be set as shown in the RAD Studio as shown in the following screenshot.

![Activate_Deactivate_Events](https://github.com/Leghari-K/SmokeEffect/blob/main/images/Activate_Deactivate_eventsCPP.png)


Upon entering the **disableSmokeEffect** and **enableSmokeEffect** the corresponding callback functions will be generated by RAD Studio.

To test the smoke effect a TButton is created that simply calls the enableSmokeEffect() and disableSmokeEffect() functions.

If the activate/deactivate approach is used to test this functionality, we can still make the TButton to fire the **Deactivate()** event of the main TForm on the button’s **OnClick()** event. The Deactivate() event as shown above calls the **enableSmokeEffect()** callback function and sets actual smoke effect.

https://gist.github.com/Leghari-K/9ea0bbc75ddbeb1be276cfc6d689b6ec

[sdfdf](https://gist.github.com/Leghari-K/9ea0bbc75ddbeb1be276cfc6d689b6ec)

<script src="https://gist.github.com/Leghari-K/9ea0bbc75ddbeb1be276cfc6d689b6ec.js"></script>

[sdf](<script src="https://gist.github.com/Leghari-K/9ea0bbc75ddbeb1be276cfc6d689b6ec.js"></script>)

(Image, Callback functions for activate/deactivate events. source: [SmokeCPPMain.cpp](https://github.com/Leghari-K/SmokeEffect/blob/main/Smoke/SmokeCPP/SmokeCPPMain.cpp) on GitHub)

The code in **enableSmokeEffect** above sets the form color to desired smoke effect grey color displays a dialog and activates the form once the dialog is closed.

The code in **disableSmokeEffect** sets the form color back to default.



![Smoke effect button](https://github.com/Leghari-K/SmokeEffect/blob/main/images/smoke_effect_cpp_button.png)

(Image, Button’s OnClick event to Deactivate() form. source: [SmokeCppMain.cpp](https://github.com/Leghari-K/SmokeEffect/blob/main/Smoke/SmokeCPP/SmokeCPPMain.cpp). Hosted on GitHub) 


The steps above create the smoke effect in VCL forms, as shown below,

![Smoke effect demo](https://github.com/Leghari-K/SmokeEffect/blob/main/images/smoke_effect_cpp.png)

(Image: Smoke effect in RAD Studio, Windows VCL applications, Delphi / C++ Builder)



## Creating Smoke Effect in Windows VCL Application (Delphi)

To achieve the smoke effect in Delphi, the same steps apply as above in the C++ Builder example,

    • Change the background color of the form underneath to grey when a dialog is on top of it.
    • Change the background color of the form to default when a dialog is on top of it is closed.

* We call a method **disableSmokeEffect()** when **OnActivate** event occurs.
* We call a method **enableSmokeEffect()** when **OnDeactivate()** event occurs.

The Delphi/ObjectPascal code for these steps is as below.

![Smoke effect Delphi](https://github.com/Leghari-K/SmokeEffect/blob/main/images/smoke_effect_Delphi_callbacks.png)

(Image, Callback functions for activate/deactivate events. source: [SmokeDelphi.pas](https://github.com/Leghari-K/SmokeEffect/blob/main/Smoke/SmokeDelphi.pas) Hosted on GitHub)

To test the smoke effect a **TButton **is created that simply fires the **Deactivate()** event of the main TForm on the button’s **OnClick()** event. The Deactivate() event as shown above calls the  **enableSmokeEffect()** callback function and sets actual smoke effect colors.

![Smoke effect delphi button](https://github.com/Leghari-K/SmokeEffect/blob/main/images/smoke_effect_delphi_button.png)

(Image, Button’s OnClick event to Deactivate() form. source: [SmokeDelphi.pas](https://github.com/Leghari-K/SmokeEffect/blob/main/Smoke/SmokeDelphi.pas) Hosted on GitHub)


# Summary

To sum up, even though Microsoft currently offers no official solution for smoke effect for Win32, WPF, and WinForms applications which means no solution exists for Delphi/ObjectPascal & C++ Builder solutions also. As shown in various sections with screenshots above, it is however possible to get desired Smoke effects by applying close approximate styles to your VCL forms when a dialog box appears on top of these forms.
