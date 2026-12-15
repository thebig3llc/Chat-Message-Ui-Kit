# Chat-Message-UI-Kit — Project Plan
## Hotfix, core adoption, bug fixes, performance, UI roadmap, release

> **Status:** 0.0.4 is published (2026-11-12). Phase 0 is done and Phase 1 is partly done. Phases 2 to 5 are open, except B7.
> **Next:** 0.0.5 (hotfix, no breaking changes), then 0.1.0 (breaking).
> **Revised:** 2026-12-15, against `main` at `ce95254` (identical to the published 0.0.4), `chat_message_core` 0.0.4 and Flutter 3.50.0.
> **Paths** are relative to `chat_message_ui_kit/` unless they start at the repo root. Core paths are relative to `Chat-Message-Core/chat_message_core/`.

**How to read the tables**
- **Release:** the version an open item is planned for.
- **Checked:** "Test" means a throwaway widget test showed the problem on 2026-12-15. "Code" means it was found by reading the code and hasn't been run.

---

## Revision log

**2026-12-15**
- **Status brought up to date with 0.0.4.** Section 1 has the overview; each section marks what is done.
- **New release order:** a 0.0.5 hotfix first, then 0.1.0. B22 is the reason: in 0.0.4, status changes, edits and link previews don't reach the screen.
- **`material_ui` migration added** (M1 to M3). Flutter 3.50 deprecated `package:flutter/material.dart`. CI will fail on its next run, and `Chat` throws inside apps that already use `material_ui`.
- **The UI kit does not re-export core.** The earlier plan said it would. 0.0.4 shipped without it, so apps import `chat_message_core` themselves.
- **Three planned fixes corrected**, because they would have caused new bugs:
  - Fix 1 would have hidden new messages in apps that change their list in place.
  - Fix 5 would have sent a link-preview request on every rebuild.
  - B17(b) would have stopped pagination when the first page is shorter than the screen.
- **B9 narrowed.** Emoji enlargement already works; only hiding the background is broken.
- **New bugs** B22 to B30, **new performance items** Fix 9 to Fix 14, **new roadmap items** U31 to U42. The flat/channel layout (U31) comes first on the roadmap.
- **`CLAUDE.md` steps removed.** The file doesn't exist in this repo and is gitignored.

**2026-11-04**
- **The package split is replaced by adopting the existing `chat_message_core`.** That package (repo `thebig3llc/Chat-Message-Core`, 0.0.4 on pub.dev) already holds the models, enums, `calculateChatMessages`, link-preview fetching and regexes. The old Phase 3 (create a core package, pub workspace, file map, barrels) is gone.
- **Several bugs are already fixed in core 0.0.4** and get fixed in the UI kit by adopting it: B1, B13 (most of it), B15, B20.
- **Work that now belongs in the core repo:** B5, B13c, the O(n²) list build (P1) and the day comparison (C6). See section 4.
- **Fix 3 dropped.** Core deliberately keeps `Room` equality deep over `lastMessages`.
- **Fix 7 removed.** Its premise was false. `ImageStreamListener` overrides `==`, and two tear-offs of the same method compare equal, so the existing `removeListener` works.
- **Fix 6 corrected.** The old code removed characters from the controller's text, which breaks cursor and selection. It also used Python's `(?P<name>…)` syntax.
- **Fix 4 replaced** by the `ParsedText` fixes.
- **Release workflows added** at `.github/workflows/`, matching the core repo.
- **Doc moved** from `chat_message_ui_kit/docs/` to the repo-root `docs/` so it isn't published to pub.dev.

---

## Contents
1. [Summary](#summary)
2. [Phase 0 — CI and platform support](#phase-0)
3. [Phase 1 — Adopt chat_message_core](#phase-1)
4. [Work in the chat_message_core repo](#core-work)
5. [Phase 2 — UI kit bugs](#phase-2)
6. [Phase 3 — Performance](#phase-3)
7. [Phase 4 — Cleanup and lints](#phase-4)
8. [Phase 5 — UI roadmap](#phase-5)
9. [Docs, example app and tests](#docs-tests)
10. [Release process](#release)
11. [Migration guide](#migration)
12. [Rollout checklist](#rollout)
13. [Open decisions and edge cases](#open)

---

<a name="summary"></a>
## 1. Summary

| Phase | Done in 0.0.4 | Still open |
|---|---|---|
| 0: CI and platform | Formatting, 11 failing tests, pub.dev publishing | M1, M2, M3, B23 |
| 1: Adopt core | Dependency, models, enums, regexes, link-preview fetching | 5 duplicate helpers, unused dependencies, duplicate tests, dead CI step |
| Core repo | Nothing new since core 0.0.4 | B5, B13c, B26, P1, C6, U42 |
| 2: Bugs | B7. Through core: B1, B13 a/b/d/f, B15, B20 | B2–B4, B6, B8–B12, B13e, B14, B16–B19, B21, B22, B24–B30 |
| 3: Performance | None | Fixes 1, 2, 5, 6, 8–14 |
| 4: Cleanup | None | C3–C5, C7–C9 |
| 5: UI roadmap | None | U1–U42 |

### Releases

| Release | Content | Breaking |
|---|---|---|
| **0.0.5** | Stale messages, message list rewrite, web support, crashes, `material_ui` apps, README | No |
| **0.1.0** | `material_ui` migration, rest of Phase 1, remaining bugs, performance, cleanup | **Yes** |
| 0.1.x and later | UI roadmap, starting with the flat layout | Mostly additive |

**`^0.0.4` does not pick up 0.0.5.** In the 0.0.x range, `^0.0.4` means `>=0.0.4 <0.0.5`. Apps get the hotfix only after they bump the constraint, so say that in the CHANGELOG. The same applies to the UI kit's own constraint on `chat_message_core`.

---

<a name="phase-0"></a>
## 2. Phase 0 — CI and platform support

### Done
- `dart format` is clean.
- The 11 failing tests are fixed (`3ed94a3`). All 56 tests pass on Flutter 3.50.0.
- CI was green on 2026-11-10, and `publish.yml` published v0.0.4.

### Open

| ID | Location | Problem | What to do | Release | Checked |
|---|---|---|---|---|---|
| M1 | `analysis_options.yaml`, `example/analysis_options.yaml` | Flutter 3.50 deprecated `package:flutter/material.dart`. The analyzer reports 40 issues and CI runs `flutter analyze --fatal-infos`, so **the next CI run fails**, including the check before publishing. | Set `analyzer: errors: deprecated_member_use: ignore` in both files, and remove it in M3. It hides every other deprecation until then. | 0.0.5 | Analyzer |
| M2 | `lib/src/widgets/chat/chat.dart:593` | In an app built on `material_ui` (the `flutter create` default in Flutter 3.50), `Chat` throws "No MaterialLocalizations found" from the `Input` text field. The two libraries have separate `MaterialLocalizations` types. | When `Localizations.of<MaterialLocalizations>` is null, wrap the tree in `Localizations.override` with `DefaultMaterialLocalizations.delegate`. A test confirmed this works. | 0.0.5 | Test |
| B23 | `lib/src/widgets/chat/optimized_chat_list.dart:2`, `lib/src/utils/conditional.dart:1-3` | pub.dev lists the package as not supporting Web, because of the `dart:isolate` import. README claims web support. Separately, `dart.library.html` is false in Wasm builds, so `Conditional()` would throw there. | Fix 8 removes the isolate. Use `dart.library.js_interop` for the browser import. | 0.0.5 | pub.dev report; Wasm part from code |
| M3 | 32 files in `lib/`, 8 in `test/` and `example/` | The package still uses the deprecated library, which costs 10 pub points. | See below. | 0.1.0 | Analyzer |

**M3, migrating to `material_ui`:**
1. Run `dart fix --apply --code=migrate_design_widgets`. It adds the dependency and rewrites the imports.
2. This is breaking: `ChatTheme.inputTextDecoration` is an `InputDecoration`, which becomes a different type.
3. Keep the M2 wrapper, but pointed the other way, so `Chat` also works in apps still on `flutter/material.dart`. Test both kinds of app.
4. `photo_view` 0.15.0 still uses the old library. It only uses `Colors` and `CircularProgressIndicator`, so it should keep working. Check it in the gallery.
5. Remove the M1 setting.

**Pin the Flutter version in CI.** `verify.yml` uses `channel: stable`, so a Flutter release can break CI without any change in this repo, as M1 shows. Set `flutter-version` and raise it on purpose.

---

<a name="phase-1"></a>
## 3. Phase 1 — Adopt chat_message_core

Core holds the models, enums and shared logic. 0.0.4 removed most of the UI kit's duplicate copies.

| Step | Status |
|---|---|
| 1. Add `chat_message_core: ^0.0.4` | Done |
| 2. Delete duplicate models, enums, regexes and `.g.dart` files | Done |
| 3. Delete duplicate helpers in `lib/src/utils/functions.dart` | **Open, 0.1.0.** Remaining: `formatBytes`, `getUserInitials`, `getUserName`, `formattedDateTimeRep`, `calculateChatMessages` |
| 4. Image size resolver for link previews | Done (`link_preview.dart:457`), but without a timeout (B13e) and it leaks (B27) |
| 5. Barrel file | Models are no longer exported, and core is **not** re-exported. `Conditional` is exported. **Open:** export `MatchText` (B21, 0.0.5), drop `formatBytes` (0.1.0) |
| 6. Remove unused dependencies | **Open, 0.0.5.** See below |
| 7. Tests | `Chat` tests use core's models. **Open, 0.1.0:** delete `test/models/`, which duplicates core's suite |
| 8. Remove the codegen step from `verify.yml` | **Open, 0.0.5.** No `.g.dart` files are left. Remove it together with `build_runner` |
| 9. Docs | CHANGELOG done. **Open, 0.0.5:** README |

**Step 3 matters for the core fixes.** The list still comes from the UI kit's own `calculateChatMessages`, so core's fixes for P1 and C6 have no effect here until `chat.dart` calls `ChatCoreFunctions().calculateChatMessages(..., isWeb: kIsWeb)`. Keep `getUserAvatarNameColor` (uses `Color`), `consistsOfEmojis` and `isMobile`.

**Step 6, dependencies that nothing in `lib/` or `test/` imports:**
- Runtime: `json_annotation`, `http`, `html`, `diffutil_dart`, `cached_network_image` (see D6). `equatable` is also unused today, but Fix 2 needs it, so keep it.
- Dev: `build_runner`, `json_serializable`, `freezed`.

`cached_network_image` is the expensive one: it brings in `sqflite`, `path_provider` and their native code for every app.

---

<a name="core-work"></a>
## 4. Work in the chat_message_core repo

These get fixed in core and released as **core** 0.0.5. Then the UI kit raises its constraint to `^0.0.5`. Core 0.0.4 is still the latest version, and all of these are still in it.

| ID | Core location | Issue | Fix |
|---|---|---|---|
| B5 | `lib/src/models/message.dart:80` | `MessageType.values.firstWhere(...)` has no `orElse`, so an unknown or missing `type` throws `StateError`. An unknown `status` throws `ArgumentError`. A backend that adds a message type crashes older apps. | See D1. Use `@JsonKey(unknownEnumValue: …)` for `status`. |
| B13c | `lib/src/utils/functions.dart:552-570` (`_getActualImageUrl`) | Relative image paths are appended to the full page URL: `/a.png` on `https://x.com/blog/p.html` becomes `https://x.com/blog/p.html/a.png`. | `Uri.parse(pageUrl).resolve(imageUrl)` |
| B26 | `lib/src/utils/functions.dart:40`, `:45` | `getUserInitials` takes the first UTF-16 unit, so a name that starts with an emoji gives half a character. Reproduced: "😀 Bob" gives the single unit `D83D`. | Use `characters.first` (add the `characters` package) |
| P1 | `lib/src/utils/functions.dart:196`, `:204` | `calculateChatMessages` calls `insert(0, …)` for every message, which is O(n²). | Append, then reverse once. Core's `test/utils/calculate_chat_messages_test.dart` guards the output. |
| C6 | `lib/src/utils/functions.dart:155` | The "different day" check compares only `.day`. | Compare year, month and day. |
| U31 | `lib/src/utils/functions.dart:196` | The flat layout needs to know which message starts a group. The map has only `nextMessageInGroup`. | Add a `previousMessageInGroup` key (additive) |
| U42 | `lib/src/utils/functions.dart:60` (`formattedDateTimeRep`) | Date headers never show the year. | Add the year when it isn't the current one |

---

<a name="phase-2"></a>
## 5. Phase 2 — UI kit bugs

### Fixed in 0.0.4
- **B7:** the default status icons are Material icons. Sent and delivered still look the same (U32).
- **Through core:** B1 (`copyWith` cleared `roomId`), B13 a/b/d/f (link preview errors, charset, proxy, timeout), B15 (JSON round trip), B20 (dead parameters).

### P0 — crash, data loss or wrong content

| ID | Location | What goes wrong | Fix | Release | Checked |
|---|---|---|---|---|---|
| **B22** | `lib/src/widgets/chat/optimized_chat_list.dart:184-210` | **Messages don't update.** The list caches the 50 most recently used message widgets by id and never refreshes them. Status changes, edited text and saved link previews don't appear. The cached rows also keep their old scroll index: after 12 new messages, `scrollToMessage` on a recently shown message keeps scrolling and never finishes. | Fix 5, Fix 9 and B14 together | 0.0.5 | Test |
| B2 | `chat.dart:26`, read at `:376`, `:382`, `:391` | `_chatMessageAutoScrollIndexById` is a top-level map shared by every `Chat`. A second `Chat` overwrites its entries. `scrollToMessage` and `highlightMessage` read it with `!`, so an unknown id throws. | Make it a field on `ChatState`. For an unknown id, see D4. | 0.0.5 | Test (unknown id) |
| B3 | `chat.dart:346`, `:588` | `dispose()` disposes `_scrollController` even when it came from `widget.scrollController`. A parent that reuses it gets "used after being disposed". A swapped controller is ignored. | Dispose only what `Chat` created, and handle a swap in `didUpdateWidget`. | 0.0.5 | Test |
| B4 | `lib/src/widgets/input/input.dart:302` | Same problem with `options.textEditingController`. | Same as B3. | 0.0.5 | Test |
| B6 | `chat.dart:527-530`, `lib/src/widgets/optimized_image_gallery.dart:73` | `indexWhere` returns `-1` when the tapped image isn't in the gallery (on web, only `http`/`blob` URIs are added). An empty gallery then throws in `clamp(0, -1)`. | When the index is `-1`, don't open the gallery. | 0.0.5 | Test |
| B8 | `lib/src/widgets/parsed_text.dart:172`, `:184`, `:162` | `mapping.onTap!(matchText)` crashes on tap for a `MatchText` without an `onTap`. Bold, italic, strikethrough and code text always get a tap recognizer that does nothing, so tapping them never calls `onMessageTap`. | Attach a recognizer only when `onTap` is set. | 0.0.5 | Test (bold), code (crash) |

### P1 — wrong behaviour

| ID | Location | What goes wrong | Fix | Release | Checked |
|---|---|---|---|---|---|
| B9 | `lib/src/widgets/message/message.dart:283` | `message is TextMessage` compares a model with the *widget* class, so `hideBackgroundOnEmojiMessages` does nothing. Enlargement works, because `TextMessage` does its own check. | `message is TextMessageModel`, and pass the result down so the check runs once | 0.1.0 | Test |
| B10 | `lib/src/widgets/message/image_message.dart:50` | There's no `didUpdateWidget`, so a changed `uri` or headers keep the old image. There's no `onError`: if the size is unknown and the load fails, the bubble stays 0×0. | Re-resolve in `didUpdateWidget`; add `onError` and an error placeholder (U30). | 0.1.0 | Code |
| B11 | `optimized_image_gallery.dart:243`, `lib/src/widgets/image_gallery.dart:61-62` | `ResizeImage(width: 2048, height: 2048)` uses `ResizeImagePolicy.exact`, so a 4032×3024 photo is decoded at 2048×2048 and looks distorted. | `policy: ResizeImagePolicy.fit` | 0.0.5 | Code |
| B12 | `optimized_image_gallery.dart:312` | `PopScope` allows the pop. The gallery is an overlay inside `Chat`, so Android back leaves the chat. | `canPop: false`, and close the gallery in `onPopInvokedWithResult`. U34 replaces this later. | 0.0.5 | Code |
| B13e | `lib/src/widgets/linking/link_preview.dart:457` | The image size lookup has no timeout, so a preview can wait forever. | Add a timeout, and remove the listener when it fires. | 0.0.5 | Code |
| B14 | `link_preview.dart:402`, `lib/src/widgets/message/text_message.dart:184` | A fetch starts on any rebuild while `previewData` is null. `Chat` always passes a callback, so it fetches even when the app has no `onPreviewDataFetched`, and then shows nothing. Each fetch reveals the user's IP address to the linked site. Today the B22 cache hides most of this: a message rebuilt 5 times sends 1 request with the cache and 6 without it. | Keep results in a small LRU keyed by URL and show the preview from there, so it works without app code. Never fetch the same URL twice. **Ship with B22.** | 0.0.5 | Test |
| B16 | `optimized_chat_list.dart:213` | New messages are wrapped in an animation widget and later unwrapped. The widget type changes, so the row loses its state. With more than 100 items the isolate answers after the row is already on screen, so the animation plays late. Older messages loaded by pagination are animated too. | Always use the same wrapper. Animate only messages added at the newest end. | 0.0.5 | Code |
| B17 | `optimized_chat_list.dart:252-275` | (a) `notification.depth` isn't checked. (b) When the list is shorter than the screen, every scroll notification calls `onEndReached`: one small drag on a one-message list called it 3 times. (c) Errors from `onEndReached` are lost. | Check `depth == 0` and `maxScrollExtent > 0`. **Also** check after layout: if the list doesn't fill the screen and `isLastPage` isn't true, load the next page. Without that, a short first page can never paginate. Await in a try/catch and report errors. | 0.0.5 | Test (b) |
| B18 | `chat.dart:369` | `scrollToMessage` is `void … async`, so callers can't await it and its errors are unhandled. | Return `Future<void>`. Existing calls still compile. | 0.0.5 | Code |
| B19 | `chat.dart:415-417` | `mounted` is checked before the delay but not after. | Check again after it. | 0.0.5 | Code |
| B21 | `lib/chat_message_ui_kit.dart` | `MatchText` is the type of `TextMessageOptions.matchers` but isn't exported. | Export `src/models/match_text.dart`. | 0.0.5 | Code |
| B24 | `chat.dart:594` | `Chat` always wraps itself in `SafeArea`. The background and the image gallery stop at the notch, and `useTopSafeAreaInset` does nothing, because the padding is already used up. | Add a `safeArea` option and put the gallery outside it. | 0.1.0 | Test (padding) |
| B25 | `lib/src/widgets/typing_indicator.dart:233-237` | A typing user without a first name shows as "null is typing". | Use `getUserName`, and fall back to a localized "Someone". Do it with U27. | 0.0.5 (text fix) | Test |
| B27 | `image_message.dart:76`, `link_preview.dart:462` | The `ImageInfo` passed to the listener is never disposed. Flutter requires the listener to dispose it, so decoded images stay in memory longer than needed. | Read the size, then call `info.dispose()`. | 0.0.5 | Code |
| B28 | `lib/src/widgets/message/user_avatar.dart:52`, `typing_indicator.dart:401` | Avatars use `NetworkImage` without `onBackgroundImageError`, so a broken URL reports an error and shows an empty circle. An empty `imageUrl` counts as an image. | Fall back to the initials. | 0.1.0 | Code |
| B29 | `text_message.dart:307` | With the default `isTextSelectable: true`, `onMessageTap` and `onMessageLongPress` never fire on the text of a message. `SelectableText` takes the gestures; only double tap gets through. | Forward taps through `ParsedText.onTap`, which already exists. For long press, see D7. | 0.1.0 | Test |
| B30 | `optimized_chat_list.dart:299` | When a message arrives while the user is reading older ones, the text jumps up by the height of the new message (72 px in the test). Fix 9 alone does not solve this. | When scrolled away from the bottom, add the height of the new rows to the scroll offset. Pairs with U10. | 0.1.0 | Test |

**Check on a device:**
- `input.dart:189-190` uses `Focus(autofocus: !widget.options.autofocus)`. The comment says it's deliberate.
- `input.dart:70` ignores Enter during text composition only on web. On desktop, confirming a Japanese or Chinese word with Enter may send the message.

### Phase 2 tests
- **B22:** change a message's status, text and `previewData`; each change shows. `scrollToMessage` finishes after several inserts, for messages that were on screen before.
- **B2:** two `Chat` widgets; `scrollToMessage` on the first after the second is built. An unknown id follows D4.
- **B3/B4:** pump with an external controller, unmount, then use the controller. Swap the controller during a rebuild.
- **B6:** tapping an image that isn't in the gallery doesn't throw.
- **B8:** tap a `MatchText` without `onTap`; tapping bold text calls `onMessageTap`.
- **B9:** an emoji-only message has no bubble background.
- **B13e/B27:** a resolver that never completes times out, and the listener is removed.
- **B14:** one request per URL over many rebuilds (`http.runWithClient` with a `MockClient`).
- **B17:** a short list loads the next page once, not on every scroll. An `onEndReached` that throws is reported.
- **B29:** tap and long press with `isTextSelectable` on and off.
- **B30:** a visible message keeps its position when a new one arrives.
- **M2:** `Chat` in a `material_ui` app and in a `flutter/material.dart` app.

---
<a name="phase-3"></a>
## 6. Phase 3 — Performance

| Item | What it fixes | Release | Checked |
|---|---|---|---|
| Fix 5 | Stale widget cache (B22) | 0.0.5 | Test |
| Fix 8 | Isolate that costs more than it saves, and blocks web (B23) | 0.0.5 | Code |
| Fix 9 | Every visible message is recreated when one arrives | 0.0.5 | Test |
| Fix 1 | Whole list recalculated on every parent rebuild | 0.1.0 | Code |
| Fix 2 | Inline themes rebuild every message | 0.1.0 | Code |
| Fix 6 | Input regex rebuilt on every keystroke | 0.1.0 | Code |
| Fix 10 | Chat images decoded at full size | 0.1.0 | Code |
| Fix 11 | Messages rebuild on unrelated `MediaQuery` changes | 0.1.0 | Code |
| Fix 12 | Regexes compiled on every message build | 0.1.0 | Code |
| Fix 13 | Extra rebuilds in `Input` and with `bubbleBuilder` | 0.1.0 | Test (`bubbleBuilder`) |
| Fix 14 | Performance tests that don't measure performance | 0.1.0 | Code |

Fix 3 (`Room` equality), Fix 4 (`MatchText` equality) and Fix 7 (image listener) were dropped. See the revision log.

### 0.0.5: the message list
**File:** `lib/src/widgets/chat/optimized_chat_list.dart`. Fixes 5, 8 and 9 change the same code as B14, B16 and B17, so do them as one piece of work.

#### Fix 5 — replace the widget cache (was: remove it)
The cache is keyed by message id and never cleared, which causes B22. Removing it isn't enough:
- The `LayoutBuilder` in `chat.dart:615` rebuilds on every frame of the keyboard animation, so without a cache every visible message rebuilds on each of those frames.
- Those rebuilds would also trigger B14.

Cache rows in `ChatState` instead, and clear the cache whenever anything that affects a row can change:

```dart
final Map<int, Widget> _rowCache = {};
double? _rowCacheWidth;

Widget _buildRow(Object item, int index, BoxConstraints constraints) {
  if (_rowCacheWidth != constraints.maxWidth) {
    _rowCache.clear();
    _rowCacheWidth = constraints.maxWidth;
  }
  return _rowCache[index] ??= _messageBuilder(item, constraints, index);
}

// Call _rowCache.clear() in didUpdateWidget and in reassemble (hot reload).
```

Every builder, the theme and the messages come from `widget`, so a change to any of them goes through `didUpdateWidget`. Theme lookups inside a row still update through `InheritedChatTheme`. Delete `MessageCacheManager` (not exported) and its tests.

This snippet hasn't been run. The test on 2026-12-15 used no cache at all, and fixed B22.

#### Fix 8 — remove the isolate
Copying the whole list to an isolate to compare message ids costs more than the comparison.
- Replace `_calculateDiffsInIsolate` with the synchronous version, and delete `enableIsolateForDiff` and `diffThreshold`.
- This also removes the `dart:isolate` import (B23).
- Remove `diffutil_dart` from `pubspec.yaml`. A rewrite around `SliverAnimatedList` isn't worth it: it would have to rebuild scroll-to-message, pagination and the typing indicator.

#### Fix 9 — keep rows when the list changes
`SliverList.builder` (`:299`) has no `findChildIndexCallback`. When a message is added, every row moves to a new index, Flutter can't match it to its old state, and all visible messages are destroyed and rebuilt. Images resolve again, and text selection is lost.

- Give each message row a key based on its id, on the outermost widget (including the B16 animation wrapper).
- Pass a `findChildIndexCallback` that looks up the index in the id map from B2. Don't search the list for each row.

In the test, adding one message to four recreated all five rows. With keys and the callback, only the new row was created, and the endless scroll in B22 was gone.

### 0.1.0

#### Fix 1 — list recalculated on every parent rebuild (corrected)
**File:** `chat.dart:559`. The O(n) rewrite of the function itself is in core (P1).

The earlier version compared `widget.messages` with `oldWidget.messages`. Apps that change their list in place, as the example app does with `messages.insert(0, …)`, pass the same list object both times. The two would always look equal, and **new messages would never appear.** Compare with a saved copy:

```dart
List<MessageModel> _lastMessages = const [];

@override
void didUpdateWidget(covariant Chat oldWidget) {
  super.didUpdateWidget(oldWidget);
  if (widget.messages.isNotEmpty && _chatInputsChanged(oldWidget)) {
    // Copy: the app may change its own list in place.
    _lastMessages = List.of(widget.messages);
    _recomputeChatMessages();
  }
}

bool _chatInputsChanged(Chat old) =>
    !listEquals(widget.messages, _lastMessages) ||
    widget.user != old.user ||
    widget.customDateHeaderText != old.customDateHeaderText ||
    widget.dateFormat != old.dateFormat ||
    widget.dateHeaderThreshold != old.dateHeaderThreshold ||
    widget.dateIsUtc != old.dateIsUtc ||
    widget.dateLocale != old.dateLocale ||
    widget.groupMessagesThreshold != old.groupMessagesThreshold ||
    widget.showUserNames != old.showUserNames ||
    widget.timeFormat != old.timeFormat ||
    widget.scrollToUnreadOptions.lastReadMessageId !=
        old.scrollToUnreadOptions.lastReadMessageId;
```

The first build works without a special case, because `_lastMessages` starts empty. Unchanged messages are the same objects, so the comparison is fast. Tell consumers that `customDateHeaderText` and `DateFormat` compare by identity, so they should be created once, not inside `build`.

An isolate (`compute`) isn't needed. Measure again after core's O(n) fix.

#### Fix 2 — theme and user changes
**Files:** `lib/src/themes/chat_theme.dart`, `lib/src/inherited/inherited_chat_theme.dart`, `lib/src/inherited/inherited_user.dart`

`InheritedChatTheme.updateShouldNotify` compares `hashCode`, which is identity for `ChatTheme`. A theme created inside `build` rebuilds every message every time.
- Give `ChatTheme` value equality through `Equatable`, with all 57 fields in `props` (D5). `TypingIndicatorTheme` and `UnreadHeaderTheme` need it too, or two equal themes still compare as different.
- Compare with `!=` in `InheritedChatTheme` and `InheritedUser`. `InheritedUser` compares only `id` today, so name and avatar changes are missed.
- Document that the 7 `Widget?` icon fields compare by identity, so they should be `const`.
- `InheritedModel` stays deferred. It helps only if the 104 `InheritedChatTheme.of` calls change too.

#### Fix 6 — input regex rebuilt on every keystroke
**File:** `lib/src/widgets/input/input_text_field_controller.dart`

The span's text must stay identical to `text`. Removing markdown characters breaks the cursor and selection.

```dart
// One named group per pattern, so a match identifies its style
// without re-running each regex.
late final RegExp _combinedPattern = RegExp(
  [
    for (var i = 0; i < _listPatternStyle.length; i++)
      '(?<p$i>${_listPatternStyle[i].regExp.pattern})',
  ].join('|'),
);

@override
TextSpan buildTextSpan({
  required BuildContext context,
  TextStyle? style,
  required bool withComposing,
}) {
  final children = <TextSpan>[];
  text.splitMapJoin(
    _combinedPattern,
    onMatch: (match) {
      final m = match as RegExpMatch;
      var i = 0;
      while (m.namedGroup('p$i') == null) {
        i++;
      }
      final patternStyle = _listPatternStyle[i];
      children.add(TextSpan(
        text: m[0], // keep the full text, markers included
        style: style?.merge(patternStyle.textStyle) ?? patternStyle.textStyle,
      ));
      return '';
    },
    onNonMatch: (nonMatch) {
      children.add(TextSpan(text: nonMatch, style: style));
      return '';
    },
  );
  return TextSpan(style: style, children: children);
}
```

Test that `toPlainText()` always equals `controller.text`. Known limitation, out of scope: `withComposing` is ignored.

#### Fix 10 — decode chat images at display size
**File:** `lib/src/widgets/message/image_message.dart:125`, `:178`

Bubbles are at most 440 logical pixels wide, but images decode at full size. A 12-megapixel photo takes about 48 MB in memory.
- Wrap the provider in `ResizeImage` with `policy: ResizeImagePolicy.fit`, sized from `messageWidth` and the device pixel ratio.
- Read the original size separately when the message has no `width`/`height`. The aspect ratio survives resizing, so the resized image is enough for layout.
- Opening the gallery downloads the image again, because it uses a different size. This already happens today. A disk cache avoids it (D6).

#### Fix 11 — narrower `MediaQuery` lookups
`MediaQuery.of(context)` rebuilds the widget on any change, including the keyboard and text scale. Use `paddingOf` in `message.dart:278` and `optimized_chat_list.dart:313`, `sizeOf` in `text_message.dart:181` and `typing_indicator.dart:256`, and `paddingOf` + `viewInsetsOf` in `input.dart:159`.

#### Fix 12 — compile regexes once (includes C2)
- `lib/src/utils/functions.dart:79-84`: two emoji patterns, about 10 KB each, compiled on every `TextMessage` build. Make them top-level `final`s.
- `text_message.dart:185`: the link pattern.
- `parsed_text.dart:122`, `:136`: one combined pattern per build, plus one per match. Cache the combined pattern by matcher list, and use named groups to find the matcher, as in Fix 6.

#### Fix 13 — extra rebuilds
- `input.dart:144-153`: every keystroke calls `setState`, which rebuilds the whole `Input`. Call it only when the send button's visibility changes.
- `message.dart:196-216`: the default bubble is built even when `bubbleBuilder` is set, so custom message builders run twice. Build it only when it's used.

#### Fix 14 — useful performance tests
`test/performance/chat_list_performance_test.dart` checks elapsed milliseconds, which depends on the machine and passed while B22 and Fix 9 were broken. Replace it with:
- Rebuild and `initState` counts after: a new message, a status change, a keyboard animation, a parent `setState`.
- A frame-timing benchmark in the example app (`integration_test`, profile mode, 1000+ messages).

---

<a name="phase-4"></a>
## 7. Phase 4 — Cleanup and lints

C2 moved to Fix 12. C6 is in core.

| ID | Location | Issue | Fix | Release |
|---|---|---|---|---|
| C3 | `parsed_text.dart:162`, `:183`, `lib/src/widgets/linking/selectable_link.dart` | Tap recognizers are created in `build` and never disposed | Own them in a `State` and dispose them | 0.1.0 |
| C4 | `optimized_image_gallery.dart:186-202` | Closing the gallery evicts every image, so reopening downloads them again | Let `ImageCache` manage eviction | 0.1.0 |
| C5 | `optimized_image_gallery.dart:179` | `debugPrint` in release builds | Remove it | 0.1.0 |
| C7 | Dead code, none of it exported | `performance_optimized_chat.dart` (README advertises it; its send button sends the literal `'Test message'`), `lazy_image_message.dart`, `cached_image_provider.dart`, `image_compression.dart`, `utils/linkifier.dart`, `utils/element.dart`, `example/assets/messages.json.bak` | Delete them, and the tests in `test/performance/image_gallery_memory_test.dart` that cover them. Keep its widget tests for the gallery. | 0.0.5 |
| C8 | `test/input.dart`, `test/app_messaging_ui_test.dart` | One is empty; the other pumps an empty widget | Replace with real `Input` and `Chat` tests | 0.1.0 |
| C9 | `analysis_options.yaml` | Missing `unawaited_futures`, `discarded_futures`, `avoid_void_async`, `cancel_subscriptions`, `close_sinks` and `strict-casts`. These would have caught B17(c) and B18. | Enable them and fix the new warnings in the same PR | 0.1.0 |

---

<a name="phase-5"></a>
## 8. Phase 5 — UI roadmap

Nothing here has been started. Effort: S is under a day, M is one to three days, L is more than three days. Items that need a model change (U14, U16, U17, U18, U37) start in core.

### First: U31, flat / channel layout (M)

The package has one layout: left and right bubbles. A flat layout suits group chats, channels and wide screens.

```
(AV)  Ana Ruiz  10:42
      Shipped the build.
      Link is in the channel.        <- same group: no header, time on hover
--------------- Today ---------------
(AV)  You  11:05  ✓✓
      Testing now.
```

**API:** `Chat(layout: ChatLayout.flat)`. The default is `ChatLayout.bubble`, so it isn't breaking.

**How it behaves**
- All messages align to the start, the user's own included. No bubble colour.
- Avatar, name and time appear on the first message of a group. Later messages keep the same indent.
- Messages use the available width, up to a theme maximum, instead of `messageWidthRatio`.
- The date header becomes a divider line with a label.
- On desktop and web, the row is highlighted on hover and shows the time.

**How to build it**
1. Split `Message` into content (text, image, builders, gestures) and layout (`BubbleMessageLayout`, `FlatMessageLayout`). Both use the same content, so each message type and custom builder works in both.
2. Get the first-in-group flag from core (section 4). `showName` can't be used: it covers only other people's text messages.
3. Add theme fields for the header text, time text, hover colour and row spacing.
4. Depends on U7 (time per message). Do U32 first, because the header shows the status icon.
5. Add golden tests for both layouts, light and dark, left-to-right and right-to-left.

### Theming
| ID | Item | Evidence | Effort |
|---|---|---|---|
| U1 | `DarkChatTheme` | Only `DefaultChatTheme` exists (`chat_theme.dart:275`) | S |
| U2 | `ChatTheme.fromColorScheme(ColorScheme)` with Material 3 defaults | Nothing reads `Theme.of(context)`. Do it after M3, so it takes the new `ColorScheme`. | M |
| U3 | `ChatTheme.copyWith` | 57 fields and no `copyWith` | M |
| U4 | Bubble shape options: radius per corner, optional tail painter | One `messageBorderRadius`; the "tail" is a zeroed corner (`message.dart:288-308`) | M |
| U5 | Image bubble colour by sender | Image bubbles always use `secondaryColor` (`message.dart:201-203`) | S |
| U6 | Give `bubbleBuilder` the computed radius and `isAuthor` | It gets only `message` and `nextMessageInGroup` (`message.dart:68-73`) | S |
| U32 | Separate icons for sent and delivered, plus `sentIcon` in the theme | Both show one check mark (`message_status.dart:16-24`). Suggested: one grey check for sent, two grey for delivered, two coloured for seen. | S |
| U33 | Solid default colours | The default background is `white24` and received bubbles are `white30` (`chat_theme.dart:282`, `:355`), so received bubbles can't be seen on a white screen | S |

### Layout
| ID | Item | Evidence | Effort |
|---|---|---|---|
| U7 | Timestamp and status inside the bubble | Time appears only in date headers | M |
| U8 | "Today"/"Yesterday" date headers, localized | Today's header shows only the time. Needs a core hook or `customDateHeaderText`. | S |
| U9 | Sticky date header while scrolling | None | M |
| U10 | Jump-to-latest button with a new-message count | None. Pairs with B30. | M |
| U11 | Density option (compact or comfortable) | Spacing is fixed | S |
| U35 | Image grid for photos sent together | Each photo is its own full-width bubble | M |
| U42 | Year in old date headers (core) | "Mar 3, 14:00" looks the same for every year | S |

### Interactions
| ID | Item | Evidence | Effort |
|---|---|---|---|
| U12 | Reply: swipe gesture, quoted preview in the bubble, reply banner in `Input` | `repliedMessage` exists but nothing renders it | L |
| U13 | Long-press context menu builder (copy, reply, delete) | Only the raw `onMessageLongPress`, which doesn't fire on selectable text (B29, D7) | M |
| U14 | Reactions: model field (core), row under the bubble, builder | No field | L |
| U15 | "Edited" label from `updatedAt`, and a deleted-message placeholder | `updatedAt` is never read | S/M |
| U34 | Gallery as a full-screen route with a Hero transition, plus slots for a caption and share button | The gallery is an overlay inside `Chat`, which causes B12 and part of B24 | M |
| U36 | Retry for failed messages | An error icon with only a raw `onMessageStatusTap` | S |
| U38 | Select several messages (delete, forward, copy) | None | M |
| U40 | Search in the chat: highlight matches and jump between them | `scrollToMessage` and highlighting exist; needs B22 and B2 | M |
| U41 | Desktop: actions on hover, keyboard navigation, paste and drop callbacks for files | None | M |

### Message types
| ID | Item | Evidence | Effort |
|---|---|---|---|
| U16 | File/document bubble and `MessageType.file` (core) | `documentIcon`, both document icon colours and the l10n key `fileButtonAccessibilityLabel` exist but are unused | M |
| U17 | System messages (core) | None | M |
| U18 | Custom type plus a fallback bubble for unknown types | Ties into B5/D1 | M |
| U19 | Default voice-note and video bubbles | Without builders they render `const SizedBox()` (`message.dart:225`, `:259`), though README claims support. See D3. | L |
| U30 | Image load-error fallback: a default placeholder plus an `imageErrorBuilder` on `Chat` | `ImageMessage` (`image_message.dart:125`, `:178`) and the non-optimized `ImageGallery` set no `errorBuilder`, so a failed load reports a `FlutterError`. Extends B10. | S/M |
| U37 | Upload progress on image and file bubbles | Only a spinner on the attachment button | M |

### Input
| ID | Item | Evidence | Effort |
|---|---|---|---|
| U20 | Configurable `maxLines`, `textCapitalization` and padding; leading/trailing slots | Hardcoded (`input.dart:248`, `:258`) | S |
| U21 | Reply/edit banner above the field | With U12 | M |
| U22 | Slots for voice-record and emoji-picker buttons (no new dependencies) | None | S |
| U39 | @mentions: suggestion list while typing, styled mention in the message | Custom matchers can style them once B21 is fixed; the input has no suggestions | M |

### Accessibility and RTL
| ID | Item | Evidence | Effort |
|---|---|---|---|
| U23 | `Semantics` for bubbles (author, time, status), images, avatars and status icons | Only the send button has `Semantics` (`send_button.dart:26`) | M |
| U24 | Respect system text scaling | `parsed_text.dart:221` forces `TextScaler.linear(textScaleFactor)`; the typing indicator uses a fixed scale | S |
| U25 | 48×48 tap targets | The send button is constrained to 24×24 (`send_button.dart:29`) | S |
| U26 | RTL: use `EdgeInsetsDirectional`/`AlignmentDirectional` | `input.dart:207` forces `TextDirection.ltr`; `message.dart:311-334` uses absolute alignment by default | M |

### Localization
| ID | Item | Evidence | Effort |
|---|---|---|---|
| U27 | Move hardcoded English into `ChatL10n` | `typing_indicator.dart:233-237`; `optimized_image_gallery.dart:272`, `:293`, `:303`. New keys need defaults, or custom `ChatL10n` classes stop compiling. | S |
| U28 | Swedish class `ChatL10nSe`: the language code is `sv` | `chat_l10n.dart:195` | S, keeping a deprecated alias |
| U29 | Use `fileButtonAccessibilityLabel` in U16 | Defined but unused | S |

### Later: more layouts
Not planned in detail yet.

| Layout | What it needs first | Effort |
|---|---|---|
| **AI assistant:** full-width replies, streaming text, code blocks with copy, stop and regenerate | U31's layout split; real markdown blocks (today only bold, italic, strikethrough and inline code); appending text without rebuilding the list | L |
| **Conversation list:** avatar, last message, time, unread badge, typing state | Unread count in core's `Room` | M |
| **Split view for desktop and tablet:** conversation list beside the chat, with a details pane | The conversation list | M |

---

<a name="docs-tests"></a>
## 9. Docs, example app and tests

**README (0.0.5).** This is the pub.dev landing page, and its sample code doesn't compile:
- The install line says `^0.0.2`.
- Add `chat_message_core` to the dependencies and import it. Models no longer come from this package.
- `TextMessage(` should be `TextMessageModel(`, and `PartialTextMessage` should be `PartialTextModel`.
- Remove `PerformanceOptimizedChat`. It isn't exported and C7 deletes it.
- Fix the broken code fences and the leftover template comment.
- Remove claims that aren't true: ARIA support, and audio/video without builders. Claim web support only after B23.
- Show how to use `CachedNetworkImageProvider` through `imageProviderBuilder` (D6).

**Example app**
- Done: desktop and web targets removed, empty widget test removed.
- 0.1.0: fix the dead `source.unsplash.com` URL (`example/lib/chats.dart:170`) and the comment about `DarkChatTheme` (`:234`), which doesn't exist. Remove unused dependencies. Bring back the web target after B23, so web gets tested.
- Grow it into a gallery of variations: layouts (U31), light/dark (U1), RTL, languages, custom builders, typing indicator, pagination, reply.

**Tests**
- The Phase 2 and Fix 14 tests.
- Text-length test for the input controller (Fix 6).
- Golden tests for each theme, each layout and the status icons.
- No tests exist today for: link previews, `ParsedText` and the matchers, the attachment button, l10n, the inherited widgets, `consistsOfEmojis`, the unread header, pagination, `scrollToMessage`, or RTL.
- Model and `calculateChatMessages` coverage lives in core.

**CHANGELOG:** newest first, one entry per release, with API breaks under **BREAKING CHANGES**. `publish.yml` refuses a tag whose version has no `## <version>` heading.

---

<a name="release"></a>
## 10. Release process

The workflows match the `chat_message_core` repo. Setup on pub.dev and GitHub is done, and v0.0.4 was published through it.

| File | Runs on | Does |
|---|---|---|
| `.github/workflows/verify.yml` | Called by the other two | Formatting check, `flutter analyze --fatal-infos` (package and example), stale `.g.dart` check (remove in 0.0.5), `flutter test` |
| `.github/workflows/ci.yml` | Pull requests and pushes to `main` | Runs `verify.yml` |
| `.github/workflows/publish.yml` | Pushing a tag matching `v[0-9]+.[0-9]+.[0-9]+*` | Checks that the tag equals `v<pubspec version>`, that CHANGELOG has `## <version>` and that the tagged commit is on `main`. Then runs `verify.yml` and publishes with OIDC in the `pub.dev` environment (no secrets). |

A push to `main` does not publish by itself.

**To release:**
1. Bump `version:` in `chat_message_ui_kit/pubspec.yaml`.
2. Add a matching `## <version>` heading to `CHANGELOG.md`.
3. Merge to `main`.
4. Run `git tag v<version> && git push origin v<version>`.
5. Approve the publish job in GitHub Actions.

When the release needs a new core version, release core first, then raise the `chat_message_core` constraint here.

---

<a name="migration"></a>
## 11. Migration guide

### 0.0.4 (published)
0.0.3 was never published to pub.dev, so most apps come from 0.0.2. The full list is in `CHANGELOG.md`. The main changes:
- **Dart SDK `^3.13.4`** is required.
- **Models and enums come from `chat_message_core`.** Add `chat_message_core: ^0.0.4` and import `package:chat_message_core/chat_message_core.dart`.

  | Before | After |
  |---|---|
  | `regexEmail`, `regexLink` | `ChatCoreRegex.regexEmail`, `ChatCoreRegex.regexLink` |
  | `getPreviewData(...)` | `ChatCoreFunctions().getPreviewData(...)`. Without `imageSizeResolver`, image width and height are `0`. |

- **`toJson()` is deep:** nested models become maps.

### 0.0.5 (planned, no breaking changes)
- **Bump the constraint to `^0.0.5`.** `^0.0.4` does not include it.
- **Messages update on screen** when their status, text or preview data changes.
- **Link previews** show without app code. `onPreviewDataFetched` still fires, so apps can save the data.
- **Controllers:** `Chat` no longer disposes a `scrollController` you pass in, and `Input` no longer disposes your `textEditingController`. Dispose them yourself.
- **`scrollToMessage`** returns `Future<void>`. Existing calls still compile.
- **`MatchText`** is exported.
- **Apps on `material_ui`** no longer need `MaterialUiCompatibilityBridge` around `Chat`.

### 0.1.0 (planned)

**BREAKING CHANGES**
- **`material_ui`:** `ChatTheme.inputTextDecoration` takes `InputDecoration` from `package:material_ui/material_ui.dart`.
- **`formatBytes`** is no longer exported. Use `ChatCoreFunctions().formatBytes(size)`.

**Other changes**
- **Emoji-only messages** lose their bubble background, as `hideBackgroundOnEmojiMessages: true` (the default) always promised.
- **`onMessageTap`** fires on selectable text.
- **Themes** compare by value.

---

<a name="rollout"></a>
## 12. Rollout checklist

### 0.0.4
- [x] Phase 0: formatting, 11 failing tests, pub.dev and GitHub setup
- [x] Phase 1, steps 1, 2 and 4: core dependency, duplicate models removed, link previews from core
- [x] B7
- [x] Published 2026-11-12

### 0.0.5 — hotfix
- [ ] M1 first, so CI can pass. Pin the Flutter version in CI.
- [ ] Message list: B22, Fix 5, Fix 8, Fix 9, B14, B16, B17, B23
- [ ] `Chat` in `material_ui` apps: M2
- [ ] Crashes: B2, B3, B4, B6, B8
- [ ] Small fixes: B11, B12, B13e, B18, B19, B21, B25, B27
- [ ] Unused dependencies, codegen step, dead code: Phase 1 steps 6 and 8, C7
- [ ] README and CHANGELOG
- [ ] Tag `v0.0.5`

### Core 0.0.5 (any time before 0.1.0)
- [ ] B5, B13c, B26, P1, C6, U42, and the group flag for U31

### 0.1.0
- [ ] M3
- [ ] Core constraint `^0.0.5`, then Phase 1 steps 3, 5 and 7
- [ ] Bugs: B9, B10, B24, B28, B29, B30
- [ ] Performance: Fix 1, Fix 2, Fix 6, Fix 10, Fix 11, Fix 12, Fix 13, Fix 14
- [ ] Cleanup: C3, C4, C5, C8, C9
- [ ] CHANGELOG with BREAKING CHANGES, example app fixes
- [ ] Tag `v0.1.0`

### 0.1.x and later
- [ ] Flat layout: U32, U7, then U31
- [ ] Look: U33, U1, U2, U3
- [ ] Accessibility and language: U23, U24, U25, U26, U27, U28
- [ ] Dates and scrolling: U8, U9, U10
- [ ] Interactions: U12 with U21, U13, U34, U36
- [ ] Message types: U16 with U29, U18, U30, U37
- [ ] The rest: U4, U5, U6, U11, U14, U15, U17, U19, U20, U22, U35, U38, U39, U40, U41
- [ ] Later layouts: AI assistant, conversation list, split view

---

<a name="open"></a>
## 13. Open decisions and edge cases

### Decisions
| ID | Question | Options | Recommendation | Needed for |
|---|---|---|---|---|
| D1 | What should core's `fromJson` do with an unknown `type`? (B5) | Throw a clear `FormatException`, or map it to an `unsupported` type that shows a fallback bubble (U18) | `unsupported`, keeping the original type name. One new message type on the backend shouldn't break older apps. | Core 0.0.5 |
| D2 | What should `LinkPreview` do with core's `onError`? | Ignore it, or forward it through a new `Chat.onPreviewError` | Forward it. It's optional and breaks nothing. | 0.0.5 |
| D3 | How should audio and video work by default? (U19) | Add player dependencies, or stay builder-only | Builder-only, and correct the README. Players bring native code to every app. | README, 0.0.5 |
| D4 | What should `scrollToMessage` do with an unknown id? (B2) | Return without scrolling, or throw `ArgumentError` | Return without scrolling. The message may not be loaded yet. | 0.0.5 |
| D5 | Is a `ChatTheme` that consumers `implements` supported? (Fix 2) | Yes or no | No. The docs say to extend it. | 0.1.0 |
| D6 | Keep `cached_network_image`? Nothing imports it. | Remove it and let apps pass it through `imageProviderBuilder`, or make it the default provider to get a disk cache | Remove it. Apps that don't want it stop paying for `sqflite` and `path_provider`. | 0.0.5 |
| D7 | How should long press work on selectable text? (B29, U13) | Keep text selection on long press, or turn `isTextSelectable` off by default so `onMessageLongPress` fires | Keep selection, and add message actions to the selection menu in U13. Document the conflict. | 0.1.0 |

### Edge cases to cover while implementing
- An empty `messages` list. `build` already shows `emptyState`; keep that.
- Apps that change the `messages` list in place (Fix 1).
- A chat left open past midnight: after Fix 1, "today" headers refresh only when the messages change.
- Messages without `createdAt`. Date headers and grouping skip them; keep that.
- `lastReadMessageId` not found in the list: no unread header, and scroll-on-open does nothing. Document it.
- A first page shorter than the screen (B17).
- Images with `width`/`height` of 0 or null (B10), and size lookups that never complete (B13e).
- Web-only URI restrictions in the gallery (B6).
- External controllers swapped between builds (B3, B4).
- A core release that changes the output of `calculateChatMessages` (the `Map` keys `message`, `nextMessageInGroup`, `showName`, `showStatus`). Pin the constraint and cover it with a `Chat` render test.
