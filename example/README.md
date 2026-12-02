# V Chat Input UI Example

The example uses the local package in a conversation. It includes a text composer with mentions and emoji, a theme switch, attachment presentation options, and a custom Poll action.

```sh
flutter pub get --no-example
flutter run -d web-server --web-hostname 127.0.0.1 --web-port 8080
```

Open the reported URL and try these flows:

- Type and send a message, then confirm it appears in the conversation.
- Type `@` to see the sample users and select one to insert a mention.
- Open the emoji picker and add an emoji to the draft.
- Change the attachment presentation and select Poll to see the example's callback.
- Switch between light and dark themes.

Browser recording needs microphone permission. For the camera, use a supported mobile device with camera permission. The app's root navigator has a temporary compatibility bridge for the third-party camera capture and preview routes.
