B9ChatAI supports Shortcuts, which allows you to access its powerful features by simple combinations. For example, you can ask AI a question by selecting text in any application, or use AI to process and automatically replace text. The following video shows how to use this feature, which requires B9ChatAI Build 51+ and macOS 13+:

https://github.com/b9software/B9ChatAI/assets/513082/75533367-35a1-438e-ae9e-ad0a25fbef09

## Setting up "Quick Action"

In above video, Quick Action are triggered via the Touch Bar, which is not set to display Quick Actions by default. To add the "Quick Actions" option to the Touch Bar, go to System Settings, search Touch Bar then change "Touch Bar shows" to "Quick Actions".

<img width="414" alt="Config Touch Bar" src="https://github.com/b9software/B9ChatAI/assets/513082/3bdc6bd2-191f-4617-bd70-5f0ee833bc1b">

In the details of the Shortcuts, you can set how to trigger the Quick Action. In addition to triggering it via the Touch Bar, you can also trigger it via a global hotkey or by adding it to the Services menu. For most applications, you can find the "Services" menu in the application menu:

![guide shortcuts-in-services-menu](https://github.com/b9software/B9ChatAI/assets/513082/b0955057-3eae-4275-bc1a-eefc2eb9f62a)

The Services menu may also be found in the right-click menu, and its appearance may vary by application. If some applications do not have the Services menu, you can submit a bug report to that app developer.

![guide service-menu-in-context-menu](https://github.com/b9software/B9ChatAI/assets/513082/62d2ffa9-16fb-423f-be24-00ab3c9dc492)

## Defining your Shortcuts

You can download these two templates to start customizing your own Shortcuts:

* [Shortcuts Template - ShowResult](https://www.icloud.com/shortcuts/f098d5f2c70644dba38ea2e944d51028)
* [Shortcuts Template - Replace Selection](https://www.icloud.com/shortcuts/31bf7d953a9149769d7bcc6e8f7bed46)

![guide shortcuts-composition](https://github.com/b9software/B9ChatAI/assets/513082/8c7e1f8e-0dde-430e-b685-6bce72d4a762)

Each Shortcuts can consist of three parts: input, processing, and output. We accept text input from "Quick Actions", and if there is no input, several options are available:

- Stop and Respond: Terminate execution and display a popup message.
- Ask For: Display a popup for text input.
- Get Clipboard: Send the clipboard contents to AI.
- Continue: Same as the "Ask For", a popup will ask for input.

Then, it is set which conversation the output should be sent to. Finally, the output may take the form of several commonly used options:

![Stop and Output](https://github.com/b9software/B9ChatAI/assets/513082/cfa74211-b6be-415c-8e76-3d2cec3dbac4) | ![Show Result](https://github.com/b9software/B9ChatAI/assets/513082/d0c6f5f6-1a8b-4c2f-ab66-3a9f46b87159) | ![Quick Look](https://github.com/b9software/B9ChatAI/assets/513082/f15e6fb5-9760-4d6d-9405-9f883cfa1d7c) | ![Speak Text](https://github.com/b9software/B9ChatAI/assets/513082/2b09adec-62e6-466b-b2b4-7b574497777b)
:-:|:-:|:-:|:-:
Generally used for replacement | Show result in a popup window | Suitable for displaying large amounts of content | Speak result
