# Installation & Setup

This guide will help you integrate the Guidebook system into your Minecraft Bedrock Edition project using Regolith.
Note; if you use the add-on template from 5-frame-studios you do not need to follow this guide.
All new projects uses this and it comes with all this done for you.

## Prerequisites

1. **A Regolith project** - You must have a Regolith-based Minecraft Bedrock project
2. **The Guidebook filter** - Available through the Regolith filter system
3. **Node.js and npm** - For installing the Guidebook package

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

Your project structure should look like this:

```
your-project/
├── config.json
├── packs/
│   ├── data/
│   │   └── guidebook/
│   │       └── main.md
│   └── BP/
│       └── scripts/
│           └── guidebook_data.json    # Empty JSON file: {}
├── filters/
│   └── guidebook/
│       └── main.py
└── node_modules/
    └── @5-frame-studios/
        └── guidebook/
```

## Complete Example Configuration

Here's a complete example of a `config.json` file with the Guidebook filter properly configured:

```json
{
    "$schema": "https://raw.githubusercontent.com/Bedrock-OSS/regolith-schemas/main/config/v1.4.json",
    "author": "5 Frame Studios",
    "name": "",
    "packs": {
        "behaviorPack": "./packs/BP",
        "resourcePack": "./packs/RP"
    },
    "regolith": {
        "dataPath": "./packs/data",
        "filterDefinitions": {
            "apply_version": {
                "runWith": "python",
                "script": "filters/apply_version/main.py"
            },
            "gametests": {
                "url": "github.com/Bedrock-OSS/regolith-filters",
                "version": "1.7.3"
            },
            "link_manifests": {
                "url": "github.com/Hatchibombotar/useful-regolith-filters",
                "version": "0.0.2"
            },
            "guidebook-gen": {
                "script": "filters/guidebook/main.py",
                "runWith": "python"
            }
        },
        "formatVersion": "1.4.0",
        "profiles": {
            "build": {
                "export": {
                    "bpName": "'PN BP'",
                    "rpName": "'PN RP'",
                    "target": "local"
                },
                "filters": [
                    {
                        "filter": "apply_version"
                    },
                    {
                        "filter": "link_manifests"
                    },
                    {
                        "filter": "guidebook-gen",
                        "settings": {
                            "output": "BP/scripts/guidebook_data.json"
                        }
                    },
                    {
                        "filter": "gametests",
                        "settings": {
                            "buildOptions": {
                                "bundle": true,
                                "entryPoints": [
                                    "BP/scripts/main.ts"
                                ],
                                "format": "esm",
                                "minify": false,
                                "target": "es2020"
                            },
                            "moduleUUID": "7f2f8659-b7f0-4369-99cd-e5ef1c902ba4",
                            "modules": [
                                "@minecraft/server@2.0.0",
                                "@minecraft/server-ui@2.0.0"
                            ]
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
                        "filter": "apply_version"
                    },
                    {
                        "filter": "link_manifests"
                    },
                    {
                        "filter": "guidebook-gen",
                        "settings": {
                            "output": "BP/scripts/guidebook_data.json"
                        }
                    },
                    {
                        "filter": "gametests",
                        "settings": {
                            "buildOptions": {
                                "bundle": true,
                                "entryPoints": [
                                    "BP/scripts/main.ts"
                                ],
                                "format": "esm",
                                "minify": false,
                                "target": "es2020"
                            },
                            "moduleUUID": "7f2f8659-b7f0-4369-99cd-e5ef1c902ba4",
                            "modules": [
                                "@minecraft/server@2.0.0",
                                "@minecraft/server-ui@2.0.0"
                            ]
                        }
                    }
                ]
            }
        }
    }
}
```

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