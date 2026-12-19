# Definition
Note Channel instruments are defined in the directory `data/[namespace]/subterrous/note_channel_instruments/[instrument].json`:
``` 
{
  "name": "bass",
  "note_block_instrument": "bass",
  "start_sound": {
    "sound_id": "subterrous:note_channel_bass_start"
  },
  "sustain_sound": {
    "sound_id": "subterrous:note_channel_bass"
  },
  "fade_in": true,
  "fade_during_sustain": true,
  "release_fade_amount": 0.06
}
```
or:
``` 
{
  "name": "electric_guitar",
  "block_tag": "subterrous:wolfram_blocks",
  "note_block_sound": {
    "sound_id": "subterrous:note_channel_electric_guitar_start"
  },
  "start_sound": {
    "sound_id": "subterrous:note_channel_electric_guitar_start"
  },
  "sustain_sound": {
    "sound_id": "subterrous:note_channel_electric_guitar"
  },
  "fade_in": true,
  "fade_during_sustain": true,
  "release_fade_amount": 0.1
}
```

- `"name"` - the name for this instrument.
- Either:
  - `"note_block_instrument"` - the id of the associated note block instrument. This should be used when all the blocks that create a specific instrument for note blocks should create this instrument for note channels as well.
    
  Or:
  - `"block_tag"` - a block tag containing all blocks that should create this instrument. This should be used when a specific value in the note block instrument block state relates to this instrument.
  - `"note_block_sound"` - required for instruments that use `"block_tag"`. A sound event that would be used for normal note blocks, and is used when tuning a note channel. Should be relatively short.
- `"start_sound"` - a sound event that plays at the very beginning of playing a note. It should quickly fade out, as the other sound event should be the one that sustains the note.
- `"sustain_sound"` - a sound event that continuously loops for the duration of a note. It can be any length but should loop seamlessly.
- `"fade_in"` - whether or not the sustain sound should fade in slightly at the beginning of playing a note. This helps resolve any auditory issues at the start of playing a looping sound, like clicking. Should typically be set to `true` if there is an audible start sound defined.
- `"fade_during_sustain"` - whether or not the sustain sound should fade in volume slightly as the note is played.
- `"release_fade_amount"` - how quickly the sustain sound should fade at the end of a note. A larger value will fade the sound quicker.

For references on how sounds should be made for note channel instruments, check out the ones used by Subterrous [here](https://github.com/Heccology/Subterrous/tree/1.21-ML/common/src/main/resources/assets/subterrous/sounds/note_channel).