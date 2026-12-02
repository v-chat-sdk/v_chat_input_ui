# V Chat Input UI

[![pub package](https://img.shields.io/pub/v/v_chat_input_ui.svg)](https://pub.dev/packages/v_chat_input_ui)
[![likes](https://img.shields.io/pub/likes/v_chat_input_ui)](https://pub.dev/packages/v_chat_input_ui/score)
[![license](https://img.shields.io/github/license/v-chat-sdk/v_chat_input_ui)](LICENSE)

A production-ready Flutter chat composer for text, emoji, mentions, media, files, locations, typing state, and voice messages. It is part of the V Chat SDK ecosystem, but works as a standalone package with any messaging backend.

## Preview

| Chat composer | Inline attachment tray |
| --- | --- |
| ![Dark chat composer with emoji, attachment, and voice actions](images/1.png) | ![Inline attachment tray with Media, Camera, Files, and Poll actions](images/2.png) |
| Custom recording UI | Emoji picker and light theme |
| ![Custom voice recording UI with progress, cancel, and send controls](images/3.png) | ![Responsive emoji picker in the light composer theme](images/4.png) |

## Features

- Text input with automatic RTL/LTR direction and multiline support
- Emoji picker and asynchronous `@mention` suggestions
- Media, document, camera, and optional Google Maps location actions
- Adaptive action-sheet, modal bottom-sheet, and animated inline attachment presentations
- Typed built-in and consumer-defined attachment actions with grid, horizontal, and wrap layouts
- Voice recording with a configurable maximum duration
- Typed callbacks for every submitted payload and typing-state transition
- Light/dark theming through `VInputTheme`
- Custom labels, tooltips, attachment flow, reply UI, and closed-chat UI
- Independently configurable emoji, attachment, camera, and recorder actions

## Installation

```sh
flutter pub add v_chat_input_ui
```

Version 5.0.0 requires Flutter 3.50 or newer and Dart `>=3.14.0 <4.0.0`. Use `material_ui` for Material widgets and themes, and `cupertino_ui` for Cupertino widgets. In particular, attach `VInputTheme` and `VAttachmentThemeData` to `ThemeData` from `material_ui`. See [Flutter's Material and Cupertino migration guide](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui).

## Quick start

```dart
import 'package:flutter/foundation.dart';
import 'package:v_chat_input_ui/v_chat_input_ui.dart';

VMessageInputWidget(
  onSubmitText: (message) => debugPrint('Text: $message'),
  onSubmitMedia: (files) => debugPrint('Media: ${files.length}'),
  onSubmitFiles: (files) => debugPrint('Files: ${files.length}'),
  onSubmitLocation: (_) => debugPrint('Location selected'),
  onSubmitVoice: (voice) =>
      debugPrint('Voice duration: ${voice.durationObj}'),
  onTypingChange: (state) => debugPrint('Composer state: $state'),
);
```

All callbacks are local; this package does not upload files or send network requests on your behalf.

## Customize the composer

Register `VInputTheme` as a Material UI theme extension.

```dart
import 'package:material_ui/material_ui.dart';
import 'package:v_chat_input_ui/v_chat_input_ui.dart';

MaterialApp(
  theme: ThemeData(
    extensions: [
      VInputTheme.light(
        composerActionExtent: 52,
        containerDecoration: BoxDecoration(
          color: Colors.white,
          borderRadius: BorderRadius.circular(24),
        ),
        sendBtn: const CircleAvatar(
          backgroundColor: Colors.teal,
          child: Icon(Icons.send, color: Colors.white),
        ),
        attachmentTheme: VAttachmentThemeData.light(
          panelDecoration: BoxDecoration(color: Color(0xFFF7FAF9)),
          actionExtent: 88,
          spacing: 12,
        ),
      ),
    ],
  ),
);
```

`composerActionExtent` keeps the Send and Record controls square and applies
the same minimum height to the one-line input container. The default is 48.

Disable actions that your product does not need:

```dart
VMessageInputWidget(
  enableEmojiPicker: true,
  enableAttachments: true,
  enableCamera: false,
  enableVoiceRecording: false,
  // Required submission callbacks...
);
```

Localize visible text and accessibility labels with `VInputLanguage`:

```dart
const VInputLanguage(
  textFieldHint: 'Write a message',
  media: 'Photos and videos',
  files: 'Documents',
  camera: 'Camera',
  attachmentPanelLabel: 'Choose an attachment',
  openAttachmentsButtonLabel: 'Open attachments',
  returnToKeyboardButtonLabel: 'Return to keyboard',
  sendButtonLabel: 'Send message',
  recordButtonLabel: 'Record voice message',
);
```

For a long hint, set `singleLineHint: true` on `VMessageInputWidget`. The hint
then stays on one line and truncates with an ellipsis, while typed messages
still grow to five lines. The default keeps the existing wrapping behavior.

## Attachment presentations

`adaptiveActionSheet` remains the backward-compatible default. Choose a modal panel or a tray mounted directly beneath the composer when your product needs a richer action menu:

```dart
final composerController = VMessageInputController();

VMessageInputWidget(
  controller: composerController,
  attachmentPresentation: VAttachmentPresentation.inlineTray,
  attachmentLauncherPlacement:
      VAttachmentLauncherPlacement.leadingOutside,
  attachmentPanelLayout: VAttachmentPanelLayout.grid,
  attachmentActions: [
    const VAttachmentAction.media(label: 'Photos'),
    const VAttachmentAction.camera(),
    const VAttachmentAction.files(label: 'Document'),
    VAttachmentAction.custom(
      id: 'poll',
      label: 'Poll',
      icon: const Icon(Icons.poll_outlined),
      onPressed: (context) async {
        await openPollComposer(context);
      },
    ),
  ],
  // Required submission callbacks...
);
```

The same ordered actions feed all three presentations:

- `VAttachmentPresentation.adaptiveActionSheet` uses the platform-compatible action sheet.
- `VAttachmentPresentation.modalBottomSheet` renders a safe-area modal panel.
- `VAttachmentPresentation.inlineTray` animates beneath the input without unmounting the text field, draft, cursor, mentions, or reply UI.

Omit `attachmentActions` to use the package defaults. Media and Files are always included; Camera is included in modal/inline defaults when enabled, and Location appears only when `googleMapsApiKey` is supplied. Explicit Camera and Location actions are filtered by the same availability rules. `showCameraLauncher` controls only the standalone camera shortcut, so Camera can remain available inside the panel.

The legacy `onAttachIconPress` callback still has precedence when supplied. Set `enableAttachments: false` to hide the attachment launcher and disable every presentation.

Use the controller for external composer controls:

```dart
composerController.showAttachments();
composerController.showEmoji();
composerController.showKeyboard();
composerController.closePanel();
```

The package owns a controller when you omit one. A controller passed by the application remains application-owned and must be disposed by the application.

## Voice recording UI

Customize the idle microphone control with `VInputTheme.recordBtn`. The package
uses its built-in active-recording UI by default; supply a
`recordingWidgetBuilder` to replace only the visuals while the package keeps
ownership of the recorder, timer, maximum duration, submission, and cleanup:

```dart
VMessageInputWidget(
  maxRecordTime: const Duration(minutes: 2),
  recordingWidgetBuilder: (context, state, onCancel) {
    return Row(
      children: [
        Expanded(child: LinearProgressIndicator(value: state.progress)),
        const SizedBox(width: 12),
        Text(state.elapsedLabel),
        IconButton(
          tooltip: state.cancelLabel,
          onPressed: onCancel,
          icon: const Icon(Icons.delete_outline),
        ),
      ],
    );
  },
  // Required submission callbacks...
);
```

The composer's Send button remains the recording-submit control, including
when a custom recording widget is active.

## Emoji picker

The built-in emoji picker automatically follows the active `ThemeData`
brightness and locale. It also adapts its height and column count to the
available space, starts on Smileys instead of an empty Recents page, preserves
the selected skin tone, and applies the recommended larger emoji size on iOS.

Customize its appearance through the input theme:

```dart
ThemeData(
  brightness: Brightness.dark,
  extensions: [
    VInputTheme.dark(
      emojiPickerTheme: const VEmojiPickerThemeData.dark(
        backgroundColor: Color(0xFF111816),
        barColor: Color(0xFF202A27),
        accentColor: Color(0xFF5EE0B6),
      ),
    ),
  ],
)
```

`VEmojiPickerThemeData.height` and `columns` are optional fixed overrides; when
omitted, the package computes responsive values. To replace the whole panel,
provide `emojiPickerBuilder` on `VMessageInputWidget`. The builder receives the
same text controller, so inserting an emoji updates the active draft without
unmounting the composer.

## Mentions, attachments, and location

Return mention candidates when the user types `@`:

```dart
onMentionSearch: (query) => users.search(query),
mentionItemBuilder: (user) => ListTile(
  title: Text(user.name),
),
```

By default, the attachment button opens the built-in media/file action sheet. Supply `onAttachIconPress` to retain a legacy custom picker that returns an `AttachEnumRes` value, or use `attachmentActions` for the typed presentation-independent API.

Location sharing appears only when `googleMapsApiKey` is set. Follow the `google_maps_flutter` platform setup for every target and never commit production API keys to source control.

## Platform setup

Enable only the native permissions used by your app:

- Android voice/camera: `RECORD_AUDIO` and `CAMERA` in `AndroidManifest.xml`.
- iOS voice/camera/media: `NSMicrophoneUsageDescription`, `NSCameraUsageDescription`, and `NSPhotoLibraryUsageDescription` in `Info.plist`.
- Web voice recording requires browser microphone permission and a secure context.

Text, emoji, and file selection work on Android, iOS, web, macOS, and Windows. The built-in recorder is available on Android, iOS, and web; the camera action is shown on supported mobile platforms.

### Camera and location picker integration

`wechat_camera_picker` 4.6.0 reads legacy Material localizations from its capture and preview routes. The optional location action also opens a legacy Material route using `place_picker_v2`. If your app uses these actions, wrap the root navigator in the temporary compatibility bridge from `material_ui`, as the example does.

```dart
import 'package:material_ui/material_ui.dart';

MaterialApp(
  builder: (context, child) {
    // The camera picker and preview still use legacy Material localizations.
    // ignore: deprecated_member_use
    return MaterialUiCompatibilityBridge(child: child!);
  },
  home: const ChatScreen(),
);
```

## Run the example

The bundled example is an interactive conversation screen using the real package widget:

```sh
cd example
flutter pub get --no-example
flutter run -d web-server --web-hostname 127.0.0.1 --web-port 8080
```

Open the reported URL. Send text and emoji, type `@` to search sample users, and open the attachment panel. Use a supported mobile device for camera capture.

## Support

Open bugs and feature requests in the [package issue tracker](https://github.com/v-chat-sdk/v_chat_input_ui/issues). Broader V Chat SDK documentation is available at [v-chat-sdk.github.io](https://v-chat-sdk.github.io/vchat-v2-docs/docs/intro/).

## License

This package is available under the [MIT License](LICENSE).

## Dependency compatibility

Version 4.1 requires `v_chat_mention_controller: ^2.0.1`, which cancels pending searches and clears its callback on disposal. Applications using version 4 can remove the local override used solely for that mention-controller lifecycle patch.

`file_picker` 13.4.1 requires `cross_file` 0.3.x, so this package uses `^0.3.5+5`. The Cupertino font constraint accepts 1.x and 2.x for use alongside Chewie, which requires 1.x. The Android example uses API 37 with AGP 9.1.1 and Gradle 9.3.1. Apple examples target iOS 15 and macOS 12. Native permissions and platform services require device validation.

## Application-owned drafts and accepted sends

`VMessageInputWidget` can borrow a `TextEditingController` through
`textController`. The package keeps its internal mention-aware editor and
synchronizes the complete `TextEditingValue` in both directions, including
selection and IME composing ranges. The caller owns and disposes the borrowed
controller. Replacing it detaches the previous controller; removing the
composer does not dispose either controller. Values are preserved exactly, so
set the initial caret explicitly when restoring a draft that should be focused.

The optional `onSubmitTextAccepted` callback receives visible, plain text and
returns whether the application's send handler accepted it. Returning `false`
preserves the complete draft; returning `true` clears it. This is application
acceptance, not confirmation of server delivery. When the callback is omitted,
`onSubmitText` continues to receive mention markup and the composer retains its
existing clear-after-callback behavior. Only one of these submission callbacks
runs for a send.

```dart
textController: draftController,
onSubmitTextAccepted: (plainText) => sendHandler(plainText),
mentionListMaxHeight: availableSuggestionHeight,
```

`mentionListMaxHeight` defaults to 200 and accepts any finite, non-negative
height. A value of zero hides the suggestions while preserving the draft and
its query. Restored mention queries are searched when the search callback is
attached, when the draft controller is replaced, and when messaging becomes
available again. Results from superseded callbacks and drafts are ignored.
Mention emphasis follows the consumer's `ColorScheme.primary` and composer
text style.

Supplying `stopChatWidget` closes composer panels, stops recording activity,
and suppresses mention searches. An externally owned unsent draft is retained
and remains available when messaging resumes. The default internally owned
draft keeps its previous reset behavior. Recording shutdown waits for an
in-flight native start before stopping and disposing the recorder; sending
also waits for startup and shares the stop operation with cleanup. A cancelled
or replaced session's late completion is ignored, leaving a newer recording
unchanged.

## Picker access outside the composer

`VAppPick` is exported from `package:v_chat_input_ui/v_chat_input_ui.dart`.
Consumers can reuse its existing image, media, file, crop, and camera helpers
for profile photos, group photos, and publishing. Helpers return the existing
`VPlatformFile` contract. Native permissions and platform setup remain the
consuming application's responsibility.
