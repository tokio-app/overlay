# Tokio Overlays Handler

Receive TikTok, Twitch, YouTube and Kick LIVE events from [Tokio](https://tokio.ialfaro.com) in your stream overlays.

Tokio sends the events of your LIVE (chat, gifts, likes, subscriptions, music requests and more) to overlays over a local WebSocket. This library connects to it, reconnects when Tokio restarts, and hands you each event with typed data. It also receives the events in Tokio's previews, so every overlay you import into Tokio needs it.

It has no dependencies and ships an ES module, a CommonJS build and a browser build, with TypeScript types. Formerly `tokio-event-loader`.

## Install

```sh
npm install @tokioapp/overlay
```

Or load the browser build from a CDN. It defines a global `TokioOverlay`:

```html
<script src="https://unpkg.com/@tokioapp/overlay@1"></script>
```

## The setup block

Your overlay's `index.html` must contain a `<script id="tokio-setup">` block. Write it yourself, before the scripts that read it:

```html
<script id="tokio-setup">
  window.__OVERLAY_ID__ = "";
  window.__OVERLAY_CONFIG__ = { title: "Likes" };
</script>
```

- `window.__OVERLAY_ID__` is required. Pass it to `tokio.connect`.
- `window.__OVERLAY_CONFIG__` is only for overlays with settings (`config: true` in `info.yaml`). Give it your `config.yaml` defaults.

Tokio rewrites the block with the overlay's ID and saved settings when it imports the overlay and when the streamer saves its settings. Outside Tokio, the page uses the values you write. Tokio refuses to import an overlay without the block.

If you build the overlay with a framework, keep the block in the `index.html` template so it survives the build. See [Building an overlay](https://tokio.ialfaro.com/docs/developers/building-an-overlay/) for the folder layout, `info.yaml` and `config.yaml`.

## Usage

```js
import { tokio, TOKIO_EVENTS } from "@tokioapp/overlay";

tokio.on(TOKIO_EVENTS.LIKE, (data) => {
  console.log(`${data.user.username} liked, ${data.totalLikes} likes in total`);
});

tokio.connect(window.__OVERLAY_ID__);
```

### In a plain HTML page

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <script src="https://unpkg.com/@tokioapp/overlay@1"></script>
    <script id="tokio-setup">
      window.__OVERLAY_ID__ = "";
      window.__OVERLAY_CONFIG__ = { title: "Likes" };
    </script>
  </head>
  <body>
    <h1 id="title">Likes</h1>
    <p id="likes">0</p>

    <script>
      const { tokio, TOKIO_EVENTS } = TokioOverlay;
      const title = document.getElementById("title");
      const likes = document.getElementById("likes");

      const apply = (config) => {
        title.textContent = config.title;
      };

      apply(window.__OVERLAY_CONFIG__);
      // Sent when the streamer saves the overlay's settings.
      tokio.on(TOKIO_EVENTS.CONFIG, apply);

      tokio.on(TOKIO_EVENTS.LIKE, (data) => {
        likes.textContent = data.totalLikes;
      });

      tokio.connect(window.__OVERLAY_ID__);
    </script>
  </body>
</html>
```

### In React

`tokio.on` returns its own unsubscribe function, so it fits an effect's cleanup:

```jsx
useEffect(
  () => tokio.on(TOKIO_EVENTS.LIKE, (data) => setLikes(data.totalLikes)),
  [],
);
```

Call `tokio.connect` once, when the overlay starts, not in each component.

### Testing while you build

Before you import the overlay, its ID is still empty. To test it:

1. In Tokio, turn on **Settings → Overlay Server**.
2. Create an ID under **Tools → Test Overlays**.
3. Connect with it, for example `tokio.connect("<test ID>")`, and open the overlay in your browser.
4. Click **Test**. Tokio sends your overlay every event your profile's platforms send, plus `LIVE`, and with TikTok a sample of `FANS` and `GIFTERS`. Each click carries on from the last: the same viewers come back, likes and coins add up, and a gift streak grows over a few clicks before it ends.

Switch back to `window.__OVERLAY_ID__` before you import it.

## API

### `tokio.connect(id, wsurl?)`

Connects to Tokio. Calling it again closes the previous connection first.

| Parameter | Description                                                                               |
| --------- | ----------------------------------------------------------------------------------------- |
| `id`      | The overlay ID, from `window.__OVERLAY_ID__`. Without one, it logs a warning and returns. |
| `wsurl`   | The WebSocket server. Defaults to `ws://localhost:37891`.                                 |

If Tokio isn't running or the connection drops, it keeps retrying: first after 2 to 3 seconds, then less often, up to every 30 seconds. Each attempt times out after 5 seconds.

Inside Tokio's own previews (the overlay cards in the app), it opens no WebSocket, so `OPEN`, `CLOSE` and `ERROR` never fire. Tokio posts the events to the preview's iframe instead.

### `tokio.disconnect()`

Closes the connection. No `CLOSE` event is sent for it. Subscribers stay registered, so you can call `connect` again.

### `tokio.on(event, callback)`

Subscribes `callback` to an event and returns a function that unsubscribes it. You can subscribe before or after `connect`. If a callback throws, the error is logged and the other callbacks still run.

### `tokio.off(event, callback)`

Removes a callback added with `on`.

## Events

Use the `TOKIO_EVENTS` constants. Messages with an unknown event are logged and ignored.

### LIVE events

| Constant         | Event name                 | Sent when                                       |
| ---------------- | -------------------------- | ----------------------------------------------- |
| `CHAT`           | `tokio:event:chat`         | A viewer sends a chat message                   |
| `FOLLOW`         | `tokio:event:follow`       | A viewer follows you                            |
| `SHARE`          | `tokio:event:share`        | A viewer shares the LIVE                        |
| `LIKE`           | `tokio:event:like`         | A viewer likes the LIVE                         |
| `GIFT`           | `tokio:event:gift`         | A viewer sends a gift                           |
| `ENVELOPE`       | `tokio:event:envelope`     | A treasure envelope or a Super Fan box is sent  |
| `SUPER_FAN`      | `tokio:event:superfan`     | A viewer becomes a Super Fan                    |
| `SUPER_FAN_BOX`  | `tokio:event:superfanbox`  | A Super Fan box is sent, before its `ENVELOPE`  |
| `SUPER_FAN_JOIN` | `tokio:event:superfanjoin` | A Super Fan joins the LIVE                      |
| `MEMBER_JOIN`    | `tokio:event:memberjoin`   | A viewer joins the LIVE                         |
| `ROOM_USER`      | `tokio:event:roomuser`     | The viewer count and top viewers change         |
| `SUBSCRIBE`      | `tokio:event:subscribe`    | A viewer subscribes, renews or becomes a member |
| `GIFT_SUB`       | `tokio:event:giftsub`      | A viewer gifts subscriptions or memberships     |
| `CHEER`          | `tokio:event:cheer`        | A viewer spends Bits                            |
| `RAID`           | `tokio:event:raid`         | Another channel raids or hosts you              |
| `REDEEM`         | `tokio:event:redeem`       | A viewer redeems a channel points reward        |
| `SUPER_CHAT`     | `tokio:event:superchat`    | A viewer sends a Super Chat or Super Sticker    |
| `KICKS`          | `tokio:event:kicks`        | A viewer sends Kicks                            |
| `MUSIC_CHANGE`   | `tokio:event:music:change` | The music request queue changes                 |

### Library events

| Constant  | Event name      | Sent when                                                                                 |
| --------- | --------------- | ----------------------------------------------------------------------------------------- |
| `OPEN`    | `tokio:open`    | The connection to Tokio opens, also after each reconnect                                  |
| `CLOSE`   | `tokio:close`   | The connection closes or an attempt fails. A failed one has code 1006, not `wasClean`     |
| `ERROR`   | `tokio:error`   | The connection fails or times out                                                         |
| `CONFIG`  | `tokio:config`  | The streamer saves the overlay's settings, or edits them in the preview                   |
| `FANS`    | `tokio:fans`    | The overlay connects, and again when the fans Tokio keeps change, at most every 5 seconds |
| `GIFTERS` | `tokio:gifters` | The overlay connects, and again when the top gifters change, at most once a second        |
| `LIVE`    | `tokio:live`    | The overlay connects, a LIVE starts or ends, and a platform joins or leaves it            |

### Data

Each event's data has a type named after it:

| Event                               | Type               | Data                                                                       |
| ----------------------------------- | ------------------ | -------------------------------------------------------------------------- |
| `CHAT`                              | `ChatData`         | `{ user, comment: { content, emotes, lang, translation? } }`               |
| `FOLLOW`                            | `FollowData`       | `{ user }`                                                                 |
| `SHARE`                             | `ShareData`        | `{ user, shareCount }`                                                     |
| `LIKE`                              | `LikeData`         | `{ user, likeCount, totalLikes }`                                          |
| `GIFT`                              | `GiftData`         | `{ user, gift: { id, name, coins, type, comboCount, repeatEnd, image } }`  |
| `SUPER_FAN`                         | `SuperFanData`     | `{ user }`                                                                 |
| `SUPER_FAN_JOIN`                    | `SuperFanJoinData` | `{ user }`                                                                 |
| `MEMBER_JOIN`                       | `MemberJoinData`   | `{ user }`                                                                 |
| `ROOM_USER`                         | `RoomUserData`     | `{ views, viewers, ranks: (UserData & { score, position })[], platforms }` |
| `SUBSCRIBE`                         | `SubscribeData`    | `{ user, tier, months, message }`                                          |
| `GIFT_SUB`                          | `GiftSubData`      | `{ user, count, tier }`                                                    |
| `CHEER`                             | `CheerData`        | `{ user, bits, message }`                                                  |
| `RAID`                              | `RaidData`         | `{ user, viewers }`                                                        |
| `REDEEM`                            | `RedeemData`       | `{ user, reward: { id, title, cost }, input }`                             |
| `SUPER_CHAT`                        | `SuperChatData`    | `{ user, amount, message, sticker, usd }`                                  |
| `KICKS`                             | `KicksData`        | `{ user, kicks, message }`                                                 |
| `MUSIC_CHANGE`                      | `MusicChangeData`  | The whole queue, `MusicInfo[]`: `{ title, thumbnail, playing, played }`    |
| `CLOSE`                             | `CloseData`        | `{ code, reason, wasClean }`                                               |
| `ERROR`                             | `ErrorData`        | `{ type: "error", message, error }`                                        |
| `CONFIG`                            | `ConfigData`       | The settings, the same object as `window.__OVERLAY_CONFIG__`               |
| `FANS`                              | `FansData`         | `{ fans: Fan[] }`                                                          |
| `GIFTERS`                           | `GiftersData`      | `{ live: TopGifter[], allTime: TopGifter[] }`                              |
| `LIVE`                              | `LiveData`         | `{ platforms: { platform, channel }[] }`, each `channel` without "@"       |
| `ENVELOPE`, `SUPER_FAN_BOX`, `OPEN` |                    | none                                                                       |

`user` is the viewer who triggered the event:

```ts
interface UserData {
  username: string; // display name
  handle: string; // @handle
  profilePictures: string[];
  superfan?: boolean;
  follower?: boolean;
  moderator?: boolean;
  vip?: boolean; // a VIP of your channel, on Twitch and Kick
  fanLevel?: number;
  fanBadge?: string; // the picture of the fan level's badge
  userId?: string; // the platform's id, which stays when the handle changes
  platform: "tiktok" | "twitch" | "youtube" | "kick"; // always there: the library fills in TikTok's
  subMonths?: number; // months subscribed or a member, from their badge
}
```

Each platform sends some events:

| Event                                                                                      | From                               |
| ------------------------------------------------------------------------------------------ | ---------------------------------- |
| `CHAT`                                                                                     | TikTok, Twitch, YouTube and Kick   |
| `FOLLOW`                                                                                   | TikTok and Twitch                  |
| `GIFT`                                                                                     | TikTok and YouTube                 |
| `SUBSCRIBE`, `GIFT_SUB`                                                                    | Twitch, YouTube and Kick           |
| `RAID`, `REDEEM`                                                                           | Twitch and Kick                    |
| `SHARE`, `LIKE`, `ENVELOPE`, `SUPER_FAN`, `SUPER_FAN_BOX`, `SUPER_FAN_JOIN`, `MEMBER_JOIN` | TikTok                             |
| `CHEER`                                                                                    | Twitch                             |
| `SUPER_CHAT`                                                                               | YouTube                            |
| `KICKS`                                                                                    | Kick                               |
| `ROOM_USER`                                                                                | All of them, summed and each apart |

A viewer's data depends on their platform too:

|                      | TikTok     | Twitch                                  | YouTube                                            | Kick                     |
| -------------------- | ---------- | --------------------------------------- | -------------------------------------------------- | ------------------------ |
| `userId`             | A bare id  | `twitch:1234`                           | `youtube:UC…`, or `youtube:@handle` for some Gifts | `kick:1234`, or none     |
| `profilePictures`    | Yes        | Not in `CHAT`                           | Yes                                                | Only a Kicks sender's    |
| `superfan` in `CHAT` | Super Fans | Subscribers                             | Members                                            | Subscribers and founders |
| `follower` in `CHAT` | Yes        | Always `false`                          | Always `false`                                     | Always `false`           |
| `subMonths`          | No         | In `CHAT`                               | The badge's milestone: 1 year is 12                | In `CHAT`                |
| `tier`               |            | `"1000"`, `"2000"`, `"3000"`, `"prime"` | `""`                                               | `""`                     |
| Money                | `GIFT`     | `CHEER`                                 | `SUPER_CHAT`, and `GIFT` with 0 `coins`            | `KICKS`                  |

What to watch for:

- **Gift streaks:** a streak sends several `GIFT` events with a growing `comboCount`. The last one has `repeatEnd: true`; react to that one for a single reaction per combo. A YouTube combo comes as one `GIFT`, always with `repeatEnd: true`.
- **Pictures that expire:** TikTok's links to profile pictures stop working about 2 days after it sends them. Fall back to something, such as the viewer's initial, when one fails to load. `fanBadge` links don't expire.
- **Anonymous viewers:** a Twitch cheer, subscription or gift can come with the username `Anonymous` and no `userId`.
- **Super Chats:** `amount` is text in the viewer's currency, like `"$4.99"`. Add up `usd` instead, which is `null` when Tokio can't convert it.
- **Chat:** `lang` is `""` outside TikTok. `translation` (`{ text, from, to }`) comes only when Tokio translated the message, so fall back to `content`. An emote (`{ emoteID, index, images }`) has its `index` in `content`, not in the translation.
- **`ROOM_USER`:** `viewers` and `views` add up every platform, and `platforms` has each one's own `{ platform, viewers, views }`. `ranks` are TikTok's, and only TikTok has `views`. An older Tokio sends no `platforms` and connects only to TikTok, so the library fills in TikTok's.
- **`LIVE`:** `platforms` is `[]` while Tokio isn't connected. An older Tokio doesn't send the event.
- **`FANS`:** up to 100 of the TikTok fans the profile has seen, the highest `fanLevel` first. A `Fan` is `{ userId, username, handle, fanLevel, fanBadge, superfan, seenAt }`, without a profile picture.
- **`GIFTERS`:** the top 10 TikTok gifters by coins, in this LIVE (`live`, `[]` while Tokio isn't connected) and in every LIVE the profile kept (`allTime`). A `TopGifter` is `{ userId, username, handle, picture, live, allTime, giftedAt, platform }`, its `live` and `allTime` as `{ coins, gifts }`.
- **`MUSIC_CHANGE`:** the songs already played, the one playing, then the ones waiting. It also comes as the overlay connects, while the queue has songs.
- **`CONFIG`:** a gift setting is a `CustomGift`, `{ value, label, img, coins }`. A table is a list of rows, each an object keyed by column id. A font is its name, or `""` for your overlay's own.

`FANS`, `GIFTERS`, `LIVE` and `MUSIC_CHANGE` come as samples in Tokio's previews when you click **Test**, and so do some translated chats.

[Events](https://tokio.ialfaro.com/docs/developers/events/) on Tokio's website describes every field on every platform.

## TypeScript

Event data is typed from the event you subscribe to. To name a type, import it:

```ts
import { tokio, TOKIO_EVENTS, type GiftData } from "@tokioapp/overlay";

const onGift = (data: GiftData) => {
  if (data.gift.repeatEnd) showGift(data.user, data.gift);
};

tokio.on(TOKIO_EVENTS.GIFT, onGift);
```

Besides the data types above, the package exports `UserData`, `Platform`, `PlatformRoom`, `LivePlatform`, `Fan`, `TopGifter`, `Emotes`, `ChatTranslation`, `MusicInfo`, `CustomGift`, `EventMap` (each event's data) and `TokioPayload` (a message from Tokio).

To type the setup block's values:

```ts
import type { ConfigData } from "@tokioapp/overlay";

declare global {
  interface Window {
    __OVERLAY_ID__: string;
    __OVERLAY_CONFIG__: ConfigData; // generic config type, you can use your own.
  }
}
```

## Raw WebSocket

A page you don't import into Tokio can connect a WebSocket itself, without the library, to `ws://localhost:37891/?id=<overlay ID>`. Each message is JSON with the event name and its data:

```json
{
  "type": "tokio:event:like",
  "data": { "user": {}, "likeCount": 5, "totalLikes": 1200 }
}
```

What the library fills in isn't there: TikTok viewers come without `platform`, and an older Tokio's `ROOM_USER` without `platforms`.

## Development

```sh
yarn install
yarn build      # dist/: index.es.js, index.cjs, index.umd.js and the types
yarn typecheck  # tsc
yarn lint       # oxlint
yarn format     # prettier
```

Commits follow [Conventional Commits](https://www.conventionalcommits.org/), checked by a commitlint hook.

### Releasing

Bump `version` in `package.json`, commit, and push a matching tag:

```sh
git tag v1.0.1
git push origin v1.0.1
```

The [Publish](.github/workflows/publish.yml) workflow checks the code, publishes the version to npm and creates its GitHub release. Prereleases such as `1.1.0-beta.1` are published under the `next` tag.

## License

[MIT](LICENSE)
