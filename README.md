# Webhooks > n8n for Discord   🧼

Automatizace pro naši Discord komunitu – novinky, denní dávky a soundboard, všechno postavené na [n8n](https://n8n.io) a Discord webhoocích.

**👉 Přidej se k nám: https://discord.gg/nfyWGgQP5**

## Co tu běží

| Workflow | Co dělá | Kdy |
|---|---|---|
| `ai-news.json` | AI & vibecoding novinky (Simon Willison, The Verge, Ars Technica, OpenAI, Google AI, Hugging Face, MIT Tech Review, DeepMind) | každé 2 h |
| `tech-news.json` | Tech novinky (Ars Technica, The Verge, BBC, Lupa.cz) | každé 2 h |
| `gaming-news.json` | Herní novinky (Eurogamer, PC Gamer, IGN, RPS) | každé 2 h |
| `retro-gaming-news.json` | 🕹️ Retro & nostalgie – PS2, PS1, N64, staré hry (Time Extension, Retro Dodo, RetroRGB, Hardcore Gaming 101, Retronauts) | každé 4 h |
| `music-production-news.json` | Produkce hudby, pluginy, gear | každé 2 h |
| `trap-news.json` | Trap / hip-hop scéna 🇺🇸 HipHopDX, XXL, The Source, HipHopWired, Uproxx, Vibe, Billboard · 🇨🇿 BBaRáK, HipHopStage.cz | každé 2 h |
| `praha-news.json` | Co se děje v Praze | každé 2 h |
| `epic-free-games.json` | Hry zdarma na Epic Games Store | denně 17:30 |
| `guru-youtube.json` | Nová videa z vybraných YouTube kanálů | každých 30 min |
| `tyler-daily.json` | Denní hláška Tylera Durdena (audio) | denně 8:00 |
| `felacek-daily.json` | Feláček – denní vibe | denně 18:00 |
| `versace-daily.json` | Versáče Servis – VIP lounge | denně 20:00 |
| `tyler-soundboard.json` | Soundboard přes webhook (`/webhook/soundboard`) | na vyžádání |

## Jak to funguje

```
Schedule → RSS zdroje (řetězec, chybný zdroj se přeskočí) → Code: výběr článku → HTTP POST na Discord webhook (embed)
```

Výběr v news workflows (node **Vybrat novinku**):

- bere jen články z posledních 24 h,
- vyřazuje citace, reklamy, slevy, souhrny a krátké poznámky (< 200 znaků),
- **skóre**: téma, o kterém píše víc zdrojů, má přednost; dál delší a čerstvější článek,
- **žádné duplikáty**: pamatuje si odkaz i normalizovaný titulek po dobu 7 dní (`$getWorkflowStaticData`),
- pošle max. jeden článek za běh.

## Instalace

1. V Discordu: *Nastavení kanálu → Integrace → Webhooky → Nový webhook* a zkopíruj URL.
2. V n8n: *Import from file* → vyber workflow z `workflows/`.
3. V Code nodu přepiš `DISCORD_WEBHOOK_URL` (v repu je placeholder `XXX/YYY`).
4. Workflow **aktivuj**. Pozor: paměť odeslaných článků se ukládá jen u produkčních (plánovaných) běhů, ruční test ji neukládá.

Tyler workflows čtou audio z `/sounds/tyler/` (soubory `*.mp3` + `popisky.csv`). Audio v repu není – dej si vlastní.

## Přispívání

Máš tip na lepší zdroj nebo nový workflow? Hoď issue / PR, nebo napiš na [Discordu](https://discord.gg/nfyWGgQP5).
