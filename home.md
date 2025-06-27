# Guidebook System Documentation

Welcome to the `@5-frame-studios/Guidebook` system. This system allows you to create dynamic, interactive pages with forms, buttons, and property management for players. All while having non-developers edit easy to understand markdown files.

**🚀 Quick Start**

```typescript
import { Guidebook, Guidebookdata } from  './Guidebook';
import  data  from  "./guidebook.json";

// Load your JSON data 
// Guidebook.json should just be an empty map. 
// It will be filled in by the guidebook regolith filter
const  guidebook  =  new  Guidebook(data as  GuidebookData, { debugMode: true });

// Running init() will register the custom item component "guide:is_guidebook". 
// Add this custom component to an item to make it trigger the guidebook when used.
guidebook.init();

  

// Open guidebook for a player
guidebook.open(player);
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

**📚 Documentation Structure**

**Getting Started**

[Installation & Setup](./Getting%20Started%20-%20Installation)

[Quick Start Guide](./Getting%20Started-%20Quick%20Start)

[Basic Concepts](./Getting%20Started%20-%20Concepts)

**Content System**

[Content System Overview](./Content%20System)

[Interactive Elements](./Content%20System%20-%20Interactive%20Elements)

[Text Placeholders](./Content%20System%20-%20Text%20Placeholders)

**Developer API**

[API Reference](./Api)

**Examples & Recipes**

[Complete Examples](./Complete%20Examples)

*This documentation covers both the markdown authoring system and the TypeScript developer API.* 