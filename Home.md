# DZR Environment Variables

In order to play a track, dzr will:

- Fetch track information using one of the following methods:

  - `DZR_API`: If defined, use the (semi-)official API to get track info
  - `DZR_SID`: If defined, use your private user Session ID ([how to get it](#DZR_SID))
  - `DZR_LUT`: If defined, dzr will use an external resolver to get track information ([example](#DZR_LUT))

  At least one of them need to be defined, otherwise dzr won't start.

- Use this track information to find the track URL
  - To do that `DZR_AES` is necessary and dzr won't boot if this key is not specified ([how to get it](#DZR_AES))
- Fetch the track URL and decrypt it
  - To do that, the `DZR_CBC` key  is necessary and dzr won't boot if this key is not specified ([how to get it](#DZR_CBC))

[Diagram Version](http://www.plantuml.com/plantuml/png/ZP91Ru9048NlyolcY5Jqr4jJ6bknriGsHl7IIxEoOoNYGfRHH7zzPq4tBQVUMEQzxxs17TMiB1yF1QYCIul7cYnKyYhFyaePHdsne1MhZQe9LsHFzEkSV2w_vkiKd2jw4YaYFc1gLRQV9G1nZD_4oEwCkTcM6CVWWlAJOchH5nj5ms4B5g_e6tjmXVJkmj2bh6P96FvR_RoOYTgK4bBGbe7j6KXbEpWGxqeDP3IwwGrutKE8yxBShwjKRGhoKD3KxVmO-GwDwaCTgDyylIVtWy7Wx-hRl21PNOp-AubnIeQiCDVBUN2pzl6wm6GLXhtMu9FUqdGHr3sSJbBa7Q4OErqc9hFdYacthJg12JNJu5Ngt8B6BsC9SZzGEAtI2prcH4RB5Va1)

</details>

## `DZR_SID`

To get your Session ID, look at the `network` [request panel of your browser debugger](https://imgur.com/DEQHaB6.png)
and you shall see a Set-Cookie line with `sid=yoursidnumber`

:warning: This key is temporary and will expire, so don't forget to update it periodically.

## `DZR_AES`

Used for URL Generation

- Go to the "source" panel of browser debugger, to show the deezer [webworker source code](https://imgur.com/pwS370Q.png)
- [pretty print](https://i.imgur.com/P3eaAf3.png) the source
- put a breakpoint on the [latest occurrence of the "JSON" word](https://i.imgur.com/E0UJDwX.png)
- Play a new track, to trigger the breakpoint
- You see the keys in the [the current scope](https://i.imgur.com/1e6P98L.png)

```
[...key].map(e=>String.fromCharCode(e)).join('')
```

## `DZR_CBC`

Used for track deciphering

Same method as the [DZR_AES](#DZR_AES), but the CBC keys are [split in 2 arrays](https://i.imgur.com/1e6P98L.png) that need to be reassembled using the following script

```js
a=[97, ... 103]
b=[49, ... 52]
[].concat(...a.map((c,i)=>[a[i],b[i]]).reverse()).map(e=>String.fromCharCode(e)).join('')
```
