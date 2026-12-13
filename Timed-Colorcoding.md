# Timed Actor Colorcoding

[Home](https://github.com/amanosatosi/libassmod/wiki/Home) · [All Tags](https://github.com/amanosatosi/libassmod/wiki/All-Tags)

A character does not have to keep the same colors for the entire episode. A transformed character can have a different appearance for a specific interval, and Mangetsu evaluates it directly at the current rendered timestamp.

The traditional `mangetsu-colorcoding` Comment system is still supported. Those comment timestamps do not control appearance. For timed patches, use the shared Dialogue metadata carriers instead.

## Example

```ass
[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:00.00,9:59:59.99,Default,OBRCCS,0,0,0,OBRCC,{Default}
Dialogue: 0,0:00:00.00,9:59:59.99,Default,Nene,0,0,0,OBRCC,{\c&HFFB6D9&\3c&H502E7A&}
Dialogue: 0,0:05:00.00,0:10:00.00,Default,Nene,0,0,0,OBRCC,{\c&HFFFFAA&\3c&H703020&}
Dialogue: 0,0:07:00.00,0:08:00.00,Default,Nene,0,0,0,OBRCC,{\c&HAAFFFF&\3c&H205080&}
Dialogue: 0,0:07:30.00,0:08:30.00,Default,Nene,0,0,0,,Hello!
```

| Video time | Appearance |
| --- | --- |
| Before 05:00 | Normal |
| 05:00–07:00 | Transformation |
| 07:00–08:00 | Special appearance |
| 08:00–10:00 | Transformation resumes |
| After 10:00 | Normal resumes |

The last matching active actor declaration in source order wins. Start is inclusive, End exclusive. The example dialogue itself changes color at 08:00 while it is still visible. Each selected patch is sparse: unspecified fields inherit from the style/defaults, not automatically from the previous actor patch. Define every property needed for a temporary appearance.

## Metadata fields

| Field | Identifier | Legacy alias |
| --- | --- | --- |
| Effect | `OBRCC` | `oborodzuki-colorcoding` |
| Effect | `OBRS` | `oborodzuki-style` |
| Actor / Name on an `OBRCC` event | `OBRCCS` | `oborodzuki-colorcode-applied-styles` |

The Style field on `OBRS` selects an existing style. Its properties and the `OBRCCS` whitelist are track-wide; the last whitelist replaces the earlier one. With no timed patch for an actor/style, Mangetsu checks the original static Comment defaults and whitelist. Without a timed whitelist, named `\rStyle` skips the timed actor patch; with a whitelist, it reapplies it if the destination style is listed. Bare `\r` and empty supported appearance tags restore effective defaults.

Only supported appearance properties belong in actor patches, not timing, layout, drawing or `\t` tags. See the [technical reference](https://github.com/amanosatosi/libassmod/blob/3dd75989777746af40eeab793cf37df2a54a2850/docs/actor-colorcoding.md) for the supported list and reset rules.

## Preview and playback

Use a compatible renderer. Unlike Comment metadata, these are Dialogue carriers and an incompatible renderer may show their contents. Filtered editor previews should receive the declarations needed for each frame; global style and whitelist carriers should span the preview range. Matroska packet-based rendering must ingest relevant metadata for a seek position. See the technical reference for host details.
