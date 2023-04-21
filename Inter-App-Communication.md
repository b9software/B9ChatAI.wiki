<!-- Page title, main app and scheme playground link here -->

B9ChatAI supports the utilization of URLs with the `b9chatai://` or `b9software.chat-ai://` prefix. These URLs can be used to interact with B9ChatAI and carry out particular tasks in other applications.

## Work with Raycast

By using [Raycast Quicklinks](https://manual.raycast.com/quicklinks), you can invoke B9ChatAI in this powerful productivity application to quickly switch to a specific conversation and send content quickly.

![guide raycast-send](https://github.com/b9software/B9ChatAI/assets/513082/0769f0eb-38aa-4ba2-8820-711ecc9e3d88)

In the conversation menu, you can copy the link used for Quicklink:

![guide copy-intent-links](https://github.com/b9software/B9ChatAI/assets/513082/b487546a-43b5-47db-a64c-169c550db6c7)

Simply paste the copied link when creating a Quicklink:

![guide raycast-create-quicklink](https://github.com/b9software/B9ChatAI/assets/513082/01ee44d9-ee0b-4315-a06f-7d4ca812badc)

## Send Selected Text in Browsers

Currently, you can send text via JavaScript bookmarks. In the menu above the chat, you can find the option to copy the chat browser bookmark. Clicking on it will copy the bookmark URL to the clipboard:

[[https://user-images.githubusercontent.com/513082/232925299-164bf480-1d58-46fb-adb5-f7e6dab5ce68.png|width=551px]]

### Chrome

Video:

https://user-images.githubusercontent.com/513082/232926094-3170b3fe-6bd0-4911-a1d8-eaa7ea3af051.mp4

Reference steps:

1. Copy the bookmark link from the app menu
2. Add a bookmark in Chrome and modify the URL
3. Select text, click on the link in the bookmark bar; if everything works correctly, the selected text will be sent to the app

### Safari

Video:

https://user-images.githubusercontent.com/513082/232926040-fd8cc198-ffe4-4fa7-82b7-3604033ce510.mp4

Reference steps:

1. Copy the bookmark link from the app menu
2. Create a bookmark
3. Find the bookmark you just created and modify the address
4. Select text, click on the link in the bookmark bar; if everything works correctly, the selected text will be sent to the app

Tip: Safrai can always show the Favorites bar in the menu

[[https://user-images.githubusercontent.com/513082/232925653-2a449f2f-e9f0-4b0a-923e-c45e6d61a82d.png|width=500px]]

## Send Text from Terminal or Shell Scripts

You can control B9ChatAI through the `open` command

```sh
# Send "say hello from Terminal" to the default chat
open "b9chatai://send?text=say%20hello%20from%20Terminal"

# Send content to a chat with conversation ID 'demo'
open "b9chatai://send?id=demo&text=say%20hello%20from%20Terminal"
```

## App Scheme Details

An app invocation link generally consists of the following three parts:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/513082/232926280-f3a54181-d85d-41ed-ab97-d62720db02ee.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/513082/232926270-20bd7379-7380-4008-881e-cfca8071404c.svg">
  <img alt="URL parts" src="https://user-images.githubusercontent.com/513082/232926270-20bd7379-7380-4008-881e-cfca8071404c.svg">
</picture>

* Scheme, which can be `b9chatai://` or `b9software.chat-ai://`
* Command: Tells the app which action to perform
* Parameters: Contains several parameters

All fields are case-sensitive.

### send command

Supported from v0.2, currently supports two parameters

* id, optional, chat ID, you can copy and set them in the chat settings.
  
  - If not specified, it first looks for a chat with an ID of 'default'; if none is found, it uses the first chat in the list
  - If the specified ID does not exist, no action is performed

* text, optional, the text content to be sent. Not sending text is equivalent to activating the specified chat, which can be used to switch between chats

## Use SchemePlayground for debugging

You can download this helper program to debug link invocation

[Download SchemePlayground.zip](https://github.com/b9software/B9ChatAI/files/11266371/SchemePlayground.zip)
