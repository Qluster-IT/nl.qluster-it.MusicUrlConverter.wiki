# Play URL

[Flows](Flows) / [Actions](Flow-Actions) / Play URL

## Purpose

Use this card to play an audio file from a direct HTTP or HTTPS address
on Homey's built-in speaker.

## Arguments

| Field | What to enter |
| --- | --- |
| **URL** | A direct MP3 or WAV address. You can paste it or use a text token containing the address. |

A **token** is a value passed from another Flow card. Use the address text,
not an Image token, an uploaded-file token, or a web page containing a player.

## Outputs

The card does not return output tokens. It reports success or failure to
the Flow.

For a larger, split MP3, success does not mean the whole recording has
finished playing. The later parts are scheduled after playback starts.

## Behavior and limitations

- Homey must support the app's required speaker feature.
- The file is downloaded into Homey's memory before playback is prepared.
- Only the [supported audio types](Formats-and-Limits#supported-server-types)
  are accepted. The server's response matters, not just the filename.
- WAV files cannot exceed 900,000 bytes.
- MP3 files larger than 900,000 bytes are split into timed parts.
  Playback between parts may not be seamless.
- Starting another **Play URL** cancels the previous track's queued parts.
  Avoid starting several long tracks at once.

> [!WARNING]
> The app logs the requested URL. Avoid addresses containing passwords,
> private access tokens, or other secrets.

## Example

After the [first playback test](Getting-Started#play-your-first-sound) works,
replace the manual trigger with your doorbell's event and keep the same
short audio URL.

**Expected result:** the chosen sound plays when the event occurs.
See [Examples](Examples) for token connections and error handling.
