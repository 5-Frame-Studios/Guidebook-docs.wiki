# Quick Start Guide

This guide will walk you through creating your first interactive guidebook in just a few minutes.

## Step 1: Create Your First Page

Create a main page at `data/guidebook/main.md`:

```markdown
---
title: "My First Guidebook"
buttons:
  - text: "Tutorial"
    action: "navigateTo:tutorial"
    icon: "textures/items/book_writable"
  - text: "Settings"
    action: "navigateTo:settings"
    icon: "textures/items/compass_item"
---

# Welcome to My Guidebook!

This is your main page. Click the buttons above to navigate to other sections.

Hello {{c:player_name}}! You're playing in {{c:player_gamemode}} mode.
```

## Step 2: Add a Tutorial Page

Create `data/guidebook/tutorial.md`:

```markdown
---
title: "Tutorial"
on_first_open:
  - action: "set_property"
    property: { name: "tutorial_started", scope: "player" }
    value: "true"
buttons:
  - text: "Mark as Complete"
    action:
      - action: "set_properties"
        properties:
          - property: { name: "tutorial_completed", scope: "player" }
            value: "true"
      - "navigateTo:main"
  - text: "Back to Main"
    action: "back"
---

# Tutorial

Welcome to the tutorial! This page demonstrates:

- **Dynamic text**: Hello {{c:player_name}}!
- **Property tracking**: Tutorial started = {{p:tutorial_started|false}}
- **Event handling**: This page sets a property when first opened
- **Button actions**: The complete button sets a property and navigates

Click "Mark as Complete" when you're done reading.
```

## Step 3: Add a Settings Page

Create `data/guidebook/settings.md`:

```markdown
---
title: "Settings"
fields:
  - type: "textField"
    label: "Display Name:"
    property: { name: "display_name", scope: "player" }
    placeholder: "Enter your display name..."
    default: "{{c:player_name}}"
    
  - type: "toggle"
    label: "Enable Notifications"
    property: { name: "notifications_enabled", scope: "player" }
    default: true
    
  - type: "slider"
    label: "Volume Level"
    property: { name: "volume_level", scope: "player" }
    min: 0
    max: 100
    step: 10
    default: 50
    
  - type: "dropdown"
    label: "Preferred Language"
    property: { name: "language", scope: "player" }
    options: ["English", "Spanish", "French", "German"]
    default: 0

buttons:
  - text: "Save Settings"
    action: "back"
  - text: "Reset to Defaults"
    action: "reset_settings"
---

# Settings

Configure your preferences below:

**Current Settings:**
- Display Name: {{p:display_name|{{c:player_name}}}}
- Notifications: {{p:notifications_enabled|true}}
- Volume: {{p:volume_level|50}}%
- Language: {{p:language|English}}
```

## Step 4: Generate JSON

Run the Python script to process your markdown files:

```bash
python tools/guidebook-gen.py '{"output": "packs/behavior/scripts/guidebook.json"}'
```

This will create a `guidebook.json` file with your page data.

## Step 5: Initialize in TypeScript

In your main script file:

```typescript
import { world } from "@minecraft/server";
import { Guidebook } from "./guidebook/Guidebook";
import guidebookData from "./guidebook.json";

const guidebook = new Guidebook(guidebookData, {
    debugMode: true,
    logLevel: "info"
});

// Register custom action for settings reset
guidebook.registerAction("reset_settings", (player) => {
    // Reset all settings to defaults
    guidebook.propertyManager.setProperty(player, 
        { name: "display_name", scope: "player" }, player.name);
    guidebook.propertyManager.setProperty(player, 
        { name: "notifications_enabled", scope: "player" }, true);
    guidebook.propertyManager.setProperty(player, 
        { name: "volume_level", scope: "player" }, 50);
    guidebook.propertyManager.setProperty(player, 
        { name: "language", scope: "player" }, 0);
    
    player.sendMessage("§aSettings reset to defaults!");
    guidebook.navigateTo(player, "settings");
});

world.afterEvents.worldInitialize.subscribe(() => {
    guidebook.init();
});
```

## Step 6: Test Your Guidebook

1. **Get the item**: `/give @s your_namespace:guidebook`
2. **Use the item** to open the guidebook
3. **Navigate** between pages using the buttons
4. **Fill out the settings** form and save
5. **Check dynamic content** updates based on your inputs

## What You've Learned

In this quick start, you've created a guidebook with:

- ✅ **Multiple pages** with navigation
- ✅ **Dynamic text** using player constants and properties  
- ✅ **Interactive forms** with various field types
- ✅ **Event handling** (on_first_open)
- ✅ **Custom actions** registered in TypeScript
- ✅ **Property management** for persistent data

## Next Steps

### Add More Interactivity

```markdown
<!-- Add a search page -->
---
title: "Search"
fields:
  - type: "textField"
    label: "Search for:"
    property: { name: "search_term", scope: "player" }
    placeholder: "Enter search term..."
buttons:
  - text: "Search"
    action: "search"
on_submit_action: "search"
---
```

### Create Conditional Content

```markdown
<!-- Show different content based on tutorial completion -->
---
title: "Advanced Features"
versions:
  - value: "true"
    title: "Advanced Features"
    body: "Great! You've completed the tutorial. Here are advanced features..."
  - value: "false"
    title: "Complete Tutorial First"
    body: "Please complete the tutorial before accessing advanced features."
    buttons:
      - text: "Go to Tutorial"
        action: "navigateTo:tutorial"
version_control_property:
  name: "tutorial_completed"
  scope: "player"
  defaultValue: "false"
---
```

### Add Custom Text Parsers

```typescript
// Add dynamic content
guidebook.registerTextParser("current_time", (player) => {
    return new Date().toLocaleTimeString();
});

guidebook.registerTextParser("player_health", (player) => {
    return player.getComponent("health")?.currentValue ?? 20;
});
```

Then use in markdown:
```markdown
Current time: {{parser:current_time}}
Your health: {{parser:player_health}}/20
```

## Common Patterns

### Navigation Menu
```markdown
---
title: "Main Menu"
buttons:
  - text: "🎓 Tutorial"
    action: "navigateTo:tutorial"
  - text: "⚙️ Settings" 
    action: "navigateTo:settings"
  - text: "🔍 Search"
    action: "navigateTo:search"
  - text: "❓ Help"
    action: "navigateTo:help"
---
```

### Progress Tracking
```markdown
---
title: "Progress"
on_open:
  - action: "increment_property"
    property: { name: "page_views", scope: "player" }
    value: 1
---

You've viewed this page {{p:page_views|0}} times!
```

### Confirmation Dialog
```markdown
---
title: "Confirm Action"
buttons:
  - text: "✅ Yes, Continue"
    action: "dangerous_action"
  - text: "❌ Cancel"
    action: "back"
---

Are you sure you want to perform this action? This cannot be undone.
```

## Resources

- [Content System Overview](./Content%20System.md) - All configuration options
- [Interactive Elements](./Content%20System%20-%20Interactive%20Elements.md) - Buttons and form fields
- [Text Placeholders](./Content%20System%20-%20Text%20Placeholders.md) - Dynamic data management
- [API Reference](./Api.md) - Register custom behavior 