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
- [Installation & Setup](./getting-started/installation.md)
- [Quick Start Guide](./getting-started/quick-start.md)
- [Basic Concepts](./getting-started/concepts.md)

### Markdown Guide
- [Frontmatter Reference](./markdown/frontmatter.md)
- [Page Structure](./markdown/page-structure.md)
- [Interactive Elements](./markdown/interactive-elements.md)
- [Property System](./markdown/properties.md)
- [Text Placeholders](./markdown/text-placeholders.md)

### Developer API
- [Core API Reference](./api/core-api.md)
- [Manager APIs](./api/managers.md)
- [Custom Actions](./api/custom-actions.md)
- [Text Parsers](./api/text-parsers.md)
- [Event Hooks](./api/event-hooks.md)
- [Item Integration](./api/item-integration.md)

### Advanced Features
- [Search System](./advanced/search.md)
- [Page Versioning](./advanced/versioning.md)
- [Debug Tools](./advanced/debugging.md)
- [Property Management](./advanced/properties.md)

### Examples & Recipes
- [Common Patterns](./examples/patterns.md)
- [Complete Examples](./examples/complete.md)
- [Tutorial System](./examples/tutorial-system.md)
- [Settings System](./examples/settings-system.md)

*This documentation covers both the markdown authoring system and the TypeScript developer API.* 