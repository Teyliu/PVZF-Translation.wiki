# PvZ Fusion Translation - Introduction and Standard Procedure Guidelines

## Introduction

Thank you for your interest in translating **PvZ Fusion**, an exceptional fan-made game. Please note that participating in this translation effort requires a **significant investment of time and responsibility**. As of version 4.0.5, there are:

- Approximately **4000 UI lines**  
- Around **1100 plant almanac entries**  
- Roughly **300 zombie almanac entries**
- Numerous miscellaneous texture files to translate as well  

This project is **not suitable for casual or inexperienced contributors**. Translators are expected to have **basic computer literacy** and are **strongly recommended to work on a PC**.  

This is a **self-directed translation project**. I will **NOT** provide step-by-step guidance, and contributors are expected to figure out most processes independently, as they are largely intuitive. While questions are permitted, and you may reach out on **Discord**, responses are not guaranteed.

> **N.B.:** This guide assumes that you are using the **MelonLoader** version of the translator mod, which is the **only officially supported** modloader. Although a BepInEx port exists, it is unlikely to receive continued support and functional details might differ slightly.

---

## Required Tools and Files

Translation work requires the use of the [**translator mod**](https://github.com/Teyliu/PVZF-Translation/blob/main/PvZ_Fusion_Translator.dll) and the components located in: [`main/PvZ_Fusion_Translator`](https://github.com/Teyliu/PVZF-Translation/tree/main/PvZ_Fusion_Translator)

This folder contains all files hosted in this repository. Key directories include:

- **Custom Fonts**: `main/PvZ_Fusion_Translator/[Custom Fonts]` — Font files for all supported languages  
- **Custom Textures**: `main/PvZ_Fusion_Translator/[Custom Textures]` — Game textures for all languages  
- **Custom Audios**: `main/PvZ_Fusion_Translator/[Custom Audios]` — Audio files for all languages  
- **Dumps**: `main/PvZ_Fusion_Translator/Dumps` — Dump files, details to be explained later for inexperienced translators
- **Localization**: `main/PvZ_Fusion_Translator/Localization` — Language-specific translation files  

The **English translations** are located in: [`main/PvZ_Fusion_Translator/Localization/English`](https://github.com/Teyliu/PVZF-Translation/tree/main/PvZ_Fusion_Translator/Localization/English)

These are **constantly updated**, so collaborators are encouraged to **clone the repository locally** to receive updates automatically. This also facilitates **pull requests**.  

If your language is **not yet supported**, please **contact me on Discord** or **open an issue** with substantial progress, and I will coordinate with the coders to add support.

---

## Translation Components

Translation efforts are divided into **text translations** and **sprite translations**.

- **Sprite translations** require image modification skills (e.g., Photoshop). Contributors may handle this themselves or contact the **texture editing team on Discord**.  
- **Text translations** constitute the majority of the work. There are **five main components** that are central to translation operations, all of which are managed through JSON files:


### Almanac Translations

Located in: `main/PvZ_Fusion_Translator/Localization/[language]/Almanac`



| File | Purpose |
|------|---------|
| `DetailStringsTranslate.json` | Translates mechanics almanac |
| `LawnStringsTranslate.json` | Translates plant almanac |
| `ZombieStringsTranslate.json` | Translates zombie almanac |



### UI Translations

Located in: `main/PvZ_Fusion_Translator/Localization/[language]/Strings`



| File | Purpose |
|------|---------|
| `changelog.txt` | Translates the changelog |
| `tips_fs.json` | Translates fusion showcase level start-up tips |
| `tips_iz.json` | Translates i, zombie level start-up tips |
| `translation_regexs.json` | Translates UI elements that require regex |
| `translation_strings.json` | Translates generic UI elements without regex |
| `travel_buffs.json` | Translates Odyssey modifiers |


`abyss_buffs.json` and `AchievementTranslate.json` are outdated data and should not be translated. Files related to custom levels are broken and not likely to be worked on in the foreseeable future due to the sheer amount of workload.


- Editing recommendation:

It is recommended to edit the JSON files directly using an advanced text editor, such as Notepad++. Almanac translations update automatically. Simply select another entry and return to see your changes. For UI translations, however, changes do not appear automatically, and you must reload the strings in-game by pressing the **Home key**, then refresh (click into another screen and return) before you can view the updates.

- Metadata in JSON:

JSON files include metadata, such as formatting information. While you may adjust these as needed, they do not form part of the translation and should only be modified by contributors who understand their function.

---

## Starting a New Language or Continuing Existing Work

- **New languages or fresh starts**: Copy the English files into the corresponding folder for your target language and begin translating.  
- **Continuing existing translations (for languages other than English)**: Use Python scripts located in: [`main/Useful Scripts`](https://github.com/Teyliu/PVZF-Translation/tree/main/Useful%20Scripts)


Specifically:

- `almanac_json_comparer.py` — Compares almanac files between English and your language  
- `strings_json_comparer.py` — Compares strings files between English and your language  

These scripts help **dump recompiled JSONs**, with new or changed content sorted at the bottom for translation.  
> **Important:** The almanac comparer only detects changes in IDs. **Balance changes to existing content are not detected**, so always verify with the English or original Chinese files to ensure stats are accurate.

---

## Recommended Workflow

1. **Finalize names** of plants and zombies first, as they will be referenced extensively.  
2. Translate **UI elements**.  
3. Translate the **rest of the almanac**, prioritizing information and stats.  
4. Translate **flavor texts** in the almanac last, as they are paragraphs without gameplay relevance.  

Translators are **encouraged to use AI or machine translation tools** to accelerate the process, rather than typing all content manually, but always ensure the final content has been manually validated. 

---