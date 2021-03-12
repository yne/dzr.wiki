# DZR Environment Variables

In order to play a track, dzr will:

- Fetch track information using **at least one** of following methods:

  - [`DZR_API`](#DZR_API): undocumented mobile API (recommended)
  - [`DZR_SID`](#DZR_SID): Your private user Session ID
  - [`DZR_LUT`](#DZR_LUT): External resolver command

- Find the track URL using the **mandatory** [`DZR_AES` key](#DZR_AES)
- Decrypt the track using the **mandatory** [`DZR_CBC` key](#DZR_CBC)

[Diagram Version](http://www.plantuml.com/plantuml/png/ZP91Ru9048NlyolcY5Jqr4jJ6bknriGsHl7IIxEoOoNYGfRHH7zzPq4tBQVUMEQzxxs17TMiB1yF1QYCIul7cYnKyYhFyaePHdsne1MhZQe9LsHFzEkSV2w_vkiKd2jw4YaYFc1gLRQV9G1nZD_4oEwCkTcM6CVWWlAJOchH5nj5ms4B5g_e6tjmXVJkmj2bh6P96FvR_RoOYTgK4bBGbe7j6KXbEpWGxqeDP3IwwGrutKE8yxBShwjKRGhoKD3KxVmO-GwDwaCTgDyylIVtWy7Wx-hRl21PNOp-AubnIeQiCDVBUN2pzl6wm6GLXhtMu9FUqdGHr3sSJbBa7Q4OErqc9hFdYacthJg12JNJu5Ngt8B6BsC9SZzGEAtI2prcH4RB5Va1)

</details>

# Keys (All mandatory)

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
# Methods (at least one must be defined)

## `DZR_API`
:heavy_check_mark: **Recommended** 

- download the latest [deezer.android.app](https://apps.evozi.com/apk-downloader/?id=deezer.android.app)
- grep the key: `zipgrep -hoa '[0-9A-Z]{64}' deezer.*.apk classes.dex | grep -Pv '[0-9]{63}' | grep -Pv '[A-Z]{64}'`
- if you don't have zipgrep (windows without WSL) : see instructions [here](https://github.com/yne/dzr/issues/7#issue-830298046).

## `DZR_SID`

:warning: This key is temporary and will expire, so update it periodically.

To get your Session ID, look at the `network` [request panel of your browser debugger](https://imgur.com/DEQHaB6.png)
and you shall see a Set-Cookie line with `sid=yoursidnumber`

## `DZR_LUT`

Specify the command that'll retrieve the track `MD5:id` tuple.

<details><summary>RickRoll Resolver Example</summary>
The following script will resolve every track to the popular Rick Ashley song, for educational purpose.

```sh
# save + chmod this line as "rickroll.sh" script:
>&2 echo resolving track $1 ...
echo 5e45db8562beee18000ba19b2480a6db:997764
```
Now try
```sh
# 42 or whatever track ID you want to be rick-rolled over
DZR_LUT="/path/to/your/rickroll.sh %s" dzr 42 | mpv -
```

</details>