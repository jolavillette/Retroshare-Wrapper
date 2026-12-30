# RetroShare API wrapper for Dart

A Dart package to drive a RetroShare node from a Flutter application, through the
JSON API of the node. The mobile application,
[retroshare-mobile](https://github.com/jolavillette/retroshare-mobile), is built on it.

This repository is a fork of [RetroShare/Retroshare-Wrapper](https://github.com/RetroShare/Retroshare-Wrapper).
Its branch `bleeding-edge` is the one the mobile application of
[RetroShare Bleeding Edge](https://github.com/jolavillette/RetroShare) uses.

## Branches

| Branch | Content |
|---|---|
| `bleeding-edge` | the official code with our branches merged |
| `fix/...`, `feature/...` | one branch per change |
| `master` | the official code |

## What it covers

| Class | For |
|---|---|
| `RsLoginHelper`, `RsAccounts` | profiles, login |
| `RsIdentity` | identities and contacts |
| `RsPeers`, `RsStatus` | friends, invitations, connections |
| `RsMsgs`, `RsChats` | messages, chat rooms, private and distant chats |
| `RsGxsChannel`, `RsGxsForum`, `RsGxsCircles` | channels, forums, circles |
| `RsFiles` | shared folders, downloads, links |
| `RsEvents` | what happens in the node, as it happens |
| `RsConfig`, `RsServiceControl`, `RsJsonApi` | settings, services, API access |

Every call is in `lib/src/retroshare.dart`, with its comments.

## Use it

In the `pubspec.yaml` of your application (Flutter 3.27 or newer):

```yaml
dependencies:
  retroshare_api_wrapper:
    git:
      url: https://github.com/jolavillette/Retroshare-Wrapper.git
      ref: bleeding-edge
```

The node must have its JSON API enabled (**Preferences > JSON API** on the
desktop), on port 9092 of the same device. There, add a token: a name and a
password, which every call takes as an `AuthToken`.

```dart
import 'package:retroshare_api_wrapper/retroshare.dart';

Future<void> printFriends() async {
  if (!await isRetroshareRunning()) return;
  const token = AuthToken('name', 'password');
  for (final id in await RsPeers.getFriendList(token)) {
    final friend = await RsPeers.getPeerDetails(id, token);
    print(friend.accountName);
  }
}
```

A call throws when the node does not answer or refuses it: catch it where you can
tell the user.

## Work on it

    git clone -b bleeding-edge https://github.com/jolavillette/Retroshare-Wrapper.git
    cd Retroshare-Wrapper
    flutter pub get
    flutter test

## Licence

AGPL-3.0-or-later, see [LICENSE](LICENSE).
