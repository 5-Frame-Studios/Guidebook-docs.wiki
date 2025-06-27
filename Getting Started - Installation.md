# Installation & Setup

This guide will help you integrate the Guidebook system into your Minecraft Bedrock Edition project using Regolith.
Note; if you use the add-on template from 5-frame-studios you do not need to follow this guide.
All new projects uses this and it comes with all this done for you.

## Prerequisites

1. **A Regolith project** - You must have a Regolith-based Minecraft Bedrock project with scripting and the ability to add npm packages
2. **The Guidebook filter** 

## Installation Steps

### 1. Install the Guidebook Package

First, install the Guidebook package using npm:

```bash
npm add @5-frame-studios/guidebook
```

> **Note:** If the npm command fails due to authentication issues, contact `hallis` on Discord for assistance.

### 2. Add Guidebook Filter to Regolith Config

Open your `config.json` file and add the `guidebook-gen` filter to your `filterDefinitions`:

```json
{
    "$schema": "https://raw.githubusercontent.com/Bedrock-OSS/regolith-schemas/main/config/v1.4.json",
    "author": "Your Name",
    "name": "Your Project",
    "packs": {
        "behaviorPack": "./packs/BP",
        "resourcePack": "./packs/RP"
    },
    "regolith": {
        "dataPath": "./packs/data",
        "filterDefinitions": {
            "guidebook-gen": {
                "script": "filters/guidebook/main.py",
                "runWith": "python"
            }
        },
        "formatVersion": "1.4.0",
        "profiles": {
            "build": {
                "export": {
                    "target": "local"
                },
                "filters": [
                    {
                        "filter": "guidebook-gen",
                        "settings": {
                            "output": "BP/scripts/guidebook_data.json"
                        }
                    }
                ]
            }
        }
    }
}
```

### 3. Add to All Desired Profiles

Add the `guidebook-gen` filter to all profiles where you want it to run. Here's an example with both `build` and `dev` profiles:

```json
{
    "regolith": {
        "profiles": {
            "build": {
                "export": {
                    "bpName": "'PN BP'",
                    "rpName": "'PN RP'",
                    "target": "local"
                },
                "filters": [
                    {
                        "filter": "guidebook-gen",
                        "settings": {
                            "output": "BP/scripts/guidebook_data.json"
                        }
                    }
                ]
            },
            "dev": {
                "export": {
                    "bpName": "'PN BP - DEV'",
                    "build": "standard",
                    "readOnly": false,
                    "rpName": "'PN RP - DEV'",
                    "target": "development"
                },
                "filters": [
                    {
                        "filter": "guidebook-gen",
                        "settings": {
                            "output": "BP/scripts/guidebook_data.json"
                        }
                    }
                ]
            }
        }
    }
}
```

### 4. Create Empty JSON File

Create an empty JSON file at the same location as specified in your filter's output setting. For the example above, create `BP/scripts/guidebook_data.json` with the following content:

```json
{}
```

### 5. Create Minimal Main Guidebook File

Create a minimal `main.md` file inside `data/guidebook/` directory:

```markdown
---
title: Guidebook!
---

All great content starts with a blank canvas...
... or I suppose in this case an almost blank server ui!
```

## Supported Text Formatting

The Guidebook filter converts specific markdown syntax to Minecraft formatting codes for display in the Minecraft UI. **This is not a full markdown renderer** - it only supports the following formatting:

### Supported Formatting:
- `**bold text**` → Bold text (§l formatting code)
- `*italic text*` → Italic text (§o formatting code)
- `__underlined text__` → Underlined text (§n formatting code)
- `~~strikethrough text~~` → Strikethrough text (§m formatting code)
- `` `code text` `` → Gray colored text (§7 formatting code)
- `[link text](url)` → Just the link text (URL is removed)

### Important Notes:
- Content is rendered in Minecraft's UI system, not as web content
- Complex markdown features like headers, lists, tables, images, etc. are **NOT supported**
- The filter processes your markdown files and converts them to JSON data that displays in Minecraft
- All formatting uses Minecraft's built-in formatting codes for display

## Integrate in Your Main Script

You need to set up the Guidebook system in your main TypeScript file. Create or update your `main.ts` file in your behavior pack's scripts directory:

```typescript
// BP/scripts/main.ts
import { Logger } from "@5-frame-studios/logger";
import { Guidebook, GuidebookData } from "@5-frame-studios/guidebook";
import guidebookJson from "./guidebook_data.json";

// Make a new guidebook instance and load in an empty json file, this will be replaced at runtime by the guidebook filter!
const guidebook = new Guidebook(guidebookJson as GuidebookData);

// Running init() will register the custom item component "guide:is_guidebook". Add this custom component to an item to make it trigger the guidebook when used.
guidebook.init();
```

> **Important:** The JSON file you import should match the output path you specified in your filter settings. In this example, we're importing `guidebook_data.json` which matches the output setting `"BP/scripts/guidebook_data.json"`.

## Create Your First Guidebook Item

Add a guidebook item to your behavior pack:

```json
// items/guidebook.json
{
  "format_version": "1.20.50",
  "minecraft:item": {
    "description": {
      "identifier": "your_namespace:guidebook",
      "menu_category": {
        "category": "items"
      }
    },
    "components": {
      "minecraft:max_stack_size": 1,
      "minecraft:use_modifiers": {
        "use_duration": 1.0,
        "movement_modifier": 0.0
      },
      "minecraft:custom_components": [
        "guide:is_guidebook"
      ]
    }
  }
}
```

## Next Steps

1. Run `regolith run` to build your project
2. The guidebook filter will process your markdown files and generate the JSON data
3. Test your guidebook in-game by giving yourself the guidebook item
4. Continue to the [Quick Start](Getting%20Started-%20Quick%20Start) guide to learn how to create content

## Troubleshooting

- **npm authentication fails**: Contact `hallis` on Discord for help with package access
- **Filter not found**: Ensure the guidebook filter is properly installed in your `filters/` directory
- **Empty output**: Make sure your `main.md` file exists in `data/guidebook/` and has valid frontmatter
- **JSON errors**: Verify that your empty JSON file contains valid JSON: `{}` 