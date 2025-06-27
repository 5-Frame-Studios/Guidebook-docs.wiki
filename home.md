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
- [Installation & Setup](./Getting%20Started%20-%20Installation.md)
- [Quick Start Guide](./Getting%20Started-%20Quick%20Start.md)
- [Basic Concepts](./Getting%20Started%20-%20Concepts.md)

### Content System
- [Content System Overview](./Content%20System.md)
- [Interactive Elements](./Content%20System%20-%20Interactive%20Elements.md)
- [Text Placeholders](./Content%20System%20-%20Text%20Placeholders.md)

### Developer API
- [API Reference](./Api.md)

### Examples & Recipes
- [Complete Examples](./Complete%20Examples.md)

*This documentation covers both the markdown authoring system and the TypeScript developer API.* 