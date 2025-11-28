# 🎮 Game Name Generator

**An AI-powered video game name generator built by Nicolas Niedersuess**

Generate creative, catchy video game names instantly with a single command. This tool combines AI-powered text generation with intelligent theme detection and curated vocabulary to produce professional-quality game titles.

---

## ✨ Features

- 🎯 **Smart Theme Detection** - Automatically recognizes 8 game genres (sci-fi, fantasy, horror, cozy, cyberpunk, retro, ocean, mech)
- 🎨 **Curated Vocabulary** - 140+ hand-picked words organized by theme
- ⚡ **Lightning Fast** - Generates 3 names in ~5-10 seconds
- 🔒 **100% Local** - No API calls, complete privacy
- 🎲 **Always Reliable** - Hybrid AI + rule-based approach ensures quality output
- 💬 **Natural Interface** - Simple conversational command

---

## 🚀 Quick Start

### Installation

```bash
# Install dependencies
pip install transformers sentencepiece protobuf torch

# Make the script executable
chmod +x game
```

### Usage

Just type `game` followed by your game description:

```bash
game dark fantasy rpg
game cozy farming sim
game cyberpunk racing
game space horror shooter
```

**Example Output:**
```
=== Video game names ===
- Mythic Dragon Citadel
- Arcane Shadow Vale
- Gilded Runebound Spire
Style: mythic fantasy sweep & eerie atmospheric tension.
```

---

## 🎨 Supported Themes

| Theme | Keywords | Example Names |
|-------|----------|---------------|
| 🚀 **Space/Sci-Fi** | space, cosmic, galaxy, star, void | Stellar Nebular Constellation, Astral Orbit Nova |
| ⚔️ **Fantasy** | fantasy, dragon, sword, mage, myth | Mythic Dragon Citadel, Arcane Gilded Vale |
| 👻 **Horror** | horror, ghost, haunt, dark, grim | Shrouded Phantom Manor, Nightfall Specter Crypt |
| 🌸 **Cozy** | cozy, wholesome, farming, cottage | Sunny Meadow Haven, Blossom Woolen Grove |
| 🤖 **Cyberpunk** | cyber, neon, synth, punk, future | Neon Chrome Circuit, Voltage Quantum Grid |
| 🕹️ **Retro** | retro, pixel, arcade, 8-bit | Pixel Turbo Arcade, Vector Bitwise Arena |
| 🌊 **Ocean** | ocean, sea, tide, sail, pirate | Tidal Coral Voyage, Azure Stormbound Reef |
| 🦾 **Mech** | mech, robot, steel, gear | Iron Titan Forge, Steel Gearbound Bastion |

---

## 🛠️ How It Works

### Architecture

1. **AI Generation Engine**:
   - Lightweight language model optimized for creative text
   - Fast inference, runs on CPU
   - Context-aware generation

2. **Intelligent Processing**:
   - Theme detection from user input
   - Curated word pools (adjectives, nouns, suffixes)
   - Hybrid generation (AI + deterministic fallback)
   - Quality assurance (no duplicates, proper length)

3. **Output Format**:
   - Always 3 names
   - 3-4 words each
   - Easy to pronounce
   - Theme-appropriate style summary

---

## 📝 Examples

```bash
# Space shooter
$ game spacecraft shooter
- Midnight Comet Orbit
- Stellar Nebular Legends
- Astral Voyager Nova
Style: sleek sci-fi flair.

# Cozy game
$ game farming with cats
- Sunny Meadow Haven
- Woolen Lantern Grove
- Blossom Harbor Hearth
Style: gentle cozy warmth.

# Dark fantasy
$ game soulslike with dragons
- Mythic Dragon Citadel
- Grim Runebound Spire
- Phantom Eldertide Vale
Style: mythic fantasy sweep & eerie atmospheric tension.
```

---

## 🎯 Technical Details

### Architecture
- **Hybrid System**: AI generation + rule-based synthesis
- **Theme Detection**: 8 specialized genre recognizers
- **Smart Fallback**: Deterministic generation ensures reliability
- **Word Pools**: 140+ curated terms across categories
- **Quality Assurance**: No duplicates, proper length validation

### Generation Parameters
- Temperature: 0.8
- Top-k: 50
- Top-p: 0.95
- Max new tokens: 160

### Word Pool System
- 10 default adjectives
- 10 default nouns
- 10 default suffixes
- 40+ theme-specific words per category
- Dynamic extraction from user descriptions

---

## 🔧 Customization

### Adding New Themes

Edit `.venv/game_name_generator.py` and add to the `THEMES` list:

```python
{
    "name": "western",
    "keywords": ("western", "cowboy", "frontier", "desert", "outlaw"),
    "adjs": ("Dusty", "Wild", "Frontier", "Lawless", "Rugged"),
    "nouns": ("Canyon", "Saloon", "Ranch", "Outlaw", "Sheriff"),
    "suffixes": ("Trail", "Showdown", "Frontier", "Legend"),
    "style": "wild west adventure",
}
```

### Adjusting Output

Modify generation parameters in the script:
- `max_new_tokens`: Length of AI output
- `temperature`: Creativity (0.7-1.0)
- `top_k` / `top_p`: Sampling diversity

---

## 📦 Project Structure

```
GName-LLM/
├── game                       # Main executable script
├── .venv/
│   └── game_name_generator.py # Core generator logic
├── config.json                # Model configuration
├── model.safetensors          # Model weights
├── tokenizer.json             # Tokenizer data
├── tokenizer.model            # SentencePiece model
├── README.md                  # This file
├── LICENSE                    # MIT License
├── CREDITS.md                 # Acknowledgments
└── requirements.txt           # Dependencies
```

---

## 🤝 Credits

**Created by**: Nicolas Niedersuess  
**License**: MIT  
**Built with**: Python, Transformers, PyTorch

---

## 📄 License

MIT License - Feel free to use, modify, and distribute this tool.

---

## 🎮 Happy Naming!

Generate unlimited creative game names for your projects. No limits, no API costs, complete creative freedom.

```bash
game your amazing idea here
```
