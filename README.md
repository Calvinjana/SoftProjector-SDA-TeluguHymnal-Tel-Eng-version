# SoftProjector - SDA Kraisthava Keerthanalu (Telugu-English Bilingual)

This repository contains the **Seventh-day Adventist Kraisthava Keerthanalu** hymnal in a bilingual format compatible with [SoftProjector](https://softprojector.org/).

## 🎵 What's Inside

- **`SoftProjector-SDA-TeluguHymnal-Tel-Eng-version.sps`** — 282 songs with each slide line showing:
  ```
  Telugu Script Line | English Transliteration Line
  ```
  Example:
  ```
  అన్ని కాలంబుల నున్న యెహోవాని | Anni kaalambula-nunna yoahoavaani
  ```

## 📋 Sources

| File | Description |
|------|-------------|
| English transliteration | *Andhra Kraisthava Keerthanalu* (English Lipilo Telugu Patalu) |
| Telugu script | *Andhra Kraisthava Keerthanalu & Aradhana* |

Both books share the same song index numbers, enabling accurate bilingual pairing.

## 🛠️ Installation Guide

1. Install [SoftProjector](https://softprojector.org/download.html)
2. Download **`SoftProjector-SDA-TeluguHymnal-Tel-Eng-version.sps`** from this repository
3. Open SoftProjector
4. Go to **Edit → Manage Database**
5. Click the **Songbooks** tab
6. Click **Import**
7. Select the downloaded `SoftProjector-SDA-TeluguHymnal-Tel-Eng-version.sps` file
8. Click **Open**, then **Close**
9. ✅ Songs are now available from the **Songs** tab

## 🖥️ How It Looks in SoftProjector

Each presentation slide displays **both scripts simultaneously**:

```
┌─────────────────────────────────────────────────────┐
│  అన్ని కాలంబుల నున్న యెహోవాని |                   │
│  Anni kaalambula-nunna yoahoavaani                  │
│                                                     │
│  నెన్నట్టరంబయో కన్న తండ్రి వన్నె |               │
│  nnennatharambayoa kanna thandri – vanne            │
└─────────────────────────────────────────────────────┘
```

## 🤝 Contributing

Found a missing song, a typo, or incorrect pairing?

1. [Fork this repository](../../fork)
2. Edit `AKK_Telugu_English.sps`
3. Submit a **Pull Request** with a description of your fix

### SPS Format Guide

Each song entry follows this structure:
```
NUMBER#$#TITLE#$#0#$##$##$##$#Verse 1@%Line1@%Line2@$Verse 2@%Line3@%Line4#$##$#left#$#
```

| Separator | Meaning |
|-----------|---------|
| `#$#` | Field separator |
| `@%` | Line break within a verse (new slide line) |
| `@$` | Verse separator |

### Bilingual Line Format
```
తెలుగు పంక్తి | English transliteration line
```

## 📬 Support

If you find errors or songs that need improvement, please [open an issue](../../issues).

---
*Soli Deo Gloria* 🙏
