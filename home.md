# Guidebook System Documentation

Welcome to the Guidebook System - a comprehensive interactive guidebook framework for Minecraft Bedrock Edition. This system allows you to create dynamic, interactive pages with forms, buttons, and property management for players.

## 🚀 Quick Start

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

## 📚 Documentation Structure

### Getting Started
- [Installation & Setup](./getting-started/installation)
- [Quick Start Guide](./getting-started/quick-start)
- [Basic Concepts](./getting-started/concepts)

### Markdown Guide
- [Frontmatter Reference](./markdown/frontmatter)
- [Page Structure](./markdown/page-structure)
- [Interactive Elements](./markdown/interactive-elements)
- [Property System](./markdown/properties)
- [Text Placeholders](./markdown/text-placeholders)

### Developer API
- [Core API Reference](./api/core-api)
- [Manager APIs](./api/managers)
- [Custom Actions](./api/custom-actions)
- [Text Parsers](./api/text-parsers)
- [Event Hooks](./api/event-hooks)
- [Item Integration](./api/item-integration)

### Advanced Features
- [Search System](./advanced/search)
- [Page Versioning](./advanced/versioning)
- [Debug Tools](./advanced/debugging)
- [Property Management](./advanced/properties)

### Examples & Recipes
- [Common Patterns](./examples/patterns)
- [Complete Examples](./examples/complete)
- [Tutorial System](./examples/tutorial-system)
- [Settings System](./examples/settings-system)

*This documentation covers both the markdown authoring system and the TypeScript developer API.* 