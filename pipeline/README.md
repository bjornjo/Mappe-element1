# Innholdspipeline

Daglig automatisert produksjon av norske finans-videoer for TikTok/Instagram Reels.

## Slik fungerer det

En Claude Code Routine kjører kl. 06:00 UTC (07:00/08:00 norsk tid) og:

1. Velger 3 emner basert på hva som ikke er brukt siste 7 dager
2. Genererer manus (norsk, uformell tone)
3. Lager voiceover via ElevenLabs
4. Lager B-roll-video via Higgsfield (Kling 3.0, 9:16)
5. Pusher alt til `content/YYYY-MM-DD/`
6. Oppdaterer `topic_log.json`

## Output per kjøring

```
content/YYYY-MM-DD/
├── scripts.json              – alle 3 manus som JSON
├── script_01_[emne].txt      – manus i klartekst
├── script_02_[emne].txt
├── script_03_[emne].txt
├── audio_01_[emne].mp3       – voiceover fra ElevenLabs
├── audio_02_[emne].mp3
├── audio_03_[emne].mp3
├── video_01_[emne].mp4       – B-roll fra Higgsfield
├── video_02_[emne].mp4
└── video_03_[emne].mp4
```

## Filer

| Fil | Formål |
|---|---|
| `routine_prompt.md` | Master-prompt for Claude Code Routine |
| `topic_log.json` | Logg over brukte emner (siste 30 dager) |

## Konfigurasjon (claude.ai/code/routines)

| Innstilling | Verdi |
|---|---|
| Schedule | `0 6 * * *` |
| Network access | Full |

### Påkrevde env-variabler

| Variabel | Kilde |
|---|---|
| `GITHUB_TOKEN` | Fine-grained PAT: `bjornjo/Mappe-element1`, `contents: write` |
| `ELEVENLABS_API_KEY` | elevenlabs.io/settings/api-keys |
| `ELEVENLABS_VOICE_ID` | Voice Library på ElevenLabs, filtrer norsk |
| `HIGGSFIELD_API_KEY` | cloud.higgsfield.ai |
| `KRON_REFERRAL_CODE` | Din Kron-vervekode |

## Merk i publisert innhold

Innlegg som promoterer Kron med din vervekode skal merkes `#reklame` eller `#samarbeid` i henhold til norsk markedsføringslov.
