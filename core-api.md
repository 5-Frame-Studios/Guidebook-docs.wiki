# Core API Reference

The Core API provides the main interface for interacting with the Guidebook system.

## Guidebook Class

The main `Guidebook` class is the entry point for all guidebook functionality.

### Constructor

```typescript
constructor(data: GuidebookData, options?: GuidebookOptions)
```

Creates a new Guidebook instance.

**Parameters:**
- `data: GuidebookData` - The JSON data containing page definitions
- `options?: GuidebookOptions` - Optional configuration

**Options:**
```typescript
interface GuidebookOptions {
  debugMode?: boolean;     // Enable debug tools (default: false)
  logLevel?: "debug" | "info" | "warn" | "error";  // Log level (default: "debug")
}
```

**Example:**
```typescript
import { Guidebook } from './guidebook/Guidebook';
import guidebookData from './guidebook.json';

const guidebook = new Guidebook(guidebookData, {
  debugMode: true,
  logLevel: "info"
});
```

### Initialization

#### `init(): void`

Initializes the guidebook system. Must be called once after world initialization.

```typescript
import { world } from "@minecraft/server";

world.afterEvents.worldInitialize.subscribe(() => {
  guidebook.init();
});
```

## Player Interaction

### `open(player: Player, pageId?: string): void`

Opens the guidebook for a specific player.

**Parameters:**
- `player: Player` - The player to open the guidebook for
- `pageId?: string` - Optional page to open (defaults to last opened page or "main")

**Example:**
```typescript
// Open to main page
guidebook.open(player);

// Open to specific page
guidebook.open(player, "tutorial");
```

### `close(player: Player): void`

Closes the guidebook for a specific player.

**Parameters:**
- `player: Player` - The player to close the guidebook for

**Example:**
```typescript
guidebook.close(player);
```

### `isOpen(player: Player): boolean`

Checks if the guidebook is currently open for a player.

**Parameters:**
- `player: Player` - The player to check

**Returns:** `boolean` - True if the guidebook is open

**Example:**
```typescript
if (guidebook.isOpen(player)) {
  console.log(`${player.name} has the guidebook open`);
}
```

### `navigateTo(player: Player, pageId: string): void`

Navigates a player to a specific page.

**Parameters:**
- `player: Player` - The player to navigate
- `pageId: string` - The ID of the page to navigate to

**Example:**
```typescript
guidebook.navigateTo(player, "tutorial/advanced");
```

## Page Management

### `getPage(pageId: string): GuidebookPageDef | undefined`

Gets a page definition by ID.

**Parameters:**
- `pageId: string` - The ID of the page to retrieve

**Returns:** `GuidebookPageDef | undefined` - The page definition or undefined if not found

**Example:**
```typescript
const page = guidebook.getPage("tutorial");
if (page) {
  console.log(`Found page: ${page.title}`);
}
```

### `addPage(page: GuidebookPageDef): this`

Adds a new page to the guidebook.

**Parameters:**
- `page: GuidebookPageDef` - The page definition to add

**Returns:** `this` - The guidebook instance for chaining

**Throws:** `Error` if the page doesn't have an ID

**Example:**
```typescript
guidebook.addPage({
  id: "new_page",
  title: "New Page",
  body: "This is a dynamically added page",
  buttons: [
    { text: "Back", action: "back" }
  ]
});
```

### `updatePage(pageId: string, page: GuidebookPageDef): this`

Updates an existing page.

**Parameters:**
- `pageId: string` - The ID of the page to update
- `page: GuidebookPageDef` - The new page definition

**Returns:** `this` - The guidebook instance for chaining

**Throws:** `Error` if the page is not found

**Example:**
```typescript
guidebook.updatePage("tutorial", {
  id: "tutorial",
  title: "Updated Tutorial",
  body: "This tutorial has been updated!"
});
```

### `removePage(pageId: string): this`

Removes a page from the guidebook.

**Parameters:**
- `pageId: string` - The ID of the page to remove

**Returns:** `this` - The guidebook instance for chaining

**Example:**
```typescript
guidebook.removePage("old_page");
```

## Player State Management

### `getPlayerState(player: Player): PlayerState`

Gets the current navigation state for a player.

**Parameters:**
- `player: Player` - The player to get state for

**Returns:** `PlayerState` - Object containing navigation stack and current page

```typescript
interface PlayerState {
  navStack: string[];     // Navigation history
  currentPage?: string;   // Current page ID
}
```

**Example:**
```typescript
const state = guidebook.getPlayerState(player);
console.log(`Current page: ${state.currentPage}`);
console.log(`Navigation history: ${state.navStack.join(' -> ')}`);
```

### `resetPlayerState(player: Player): this`

Resets a player's navigation state.

**Parameters:**
- `player: Player` - The player to reset state for

**Returns:** `this` - The guidebook instance for chaining

**Example:**
```typescript
guidebook.resetPlayerState(player);
```

### `getLastOpenedPage(player: Player): string | undefined`

Gets the last page a player opened.

**Parameters:**
- `player: Player` - The player to check

**Returns:** `string | undefined` - The last opened page ID or undefined

**Example:**
```typescript
const lastPage = guidebook.getLastOpenedPage(player);
if (lastPage) {
  guidebook.open(player, lastPage);
}
```

### `setLastOpenedPage(player: Player, pageId: string): void`

Sets the last opened page for a player.

**Parameters:**
- `player: Player` - The player to set for
- `pageId: string` - The page ID to set as last opened

**Example:**
```typescript
guidebook.setLastOpenedPage(player, "tutorial");
```

## System Information

### `getComponentId(): string`

Gets the item component ID used for guidebook items.

**Returns:** `string` - The component ID

**Example:**
```typescript
const componentId = guidebook.getComponentId();
console.log(`Component ID: ${componentId}`);
```

### `getPageIds(): string[]`

Gets all page IDs in the guidebook.

**Returns:** `string[]` - Array of all page IDs

**Example:**
```typescript
const pageIds = guidebook.getPageIds();
console.log(`Total pages: ${pageIds.length}`);
```

### `getActionNames(): string[]`

Gets all registered custom action names.

**Returns:** `string[]` - Array of registered action names

**Example:**
```typescript
const actions = guidebook.getActionNames();
console.log(`Registered actions: ${actions.join(', ')}`);
```

### `getTextParserNames(): string[]`

Gets all registered text parser names.

**Returns:** `string[]` - Array of registered text parser names

**Example:**
```typescript
const parsers = guidebook.getTextParserNames();
console.log(`Text parsers: ${parsers.join(', ')}`);
```

### `isDebugMode(): boolean`

Checks if debug mode is enabled.

**Returns:** `boolean` - True if debug mode is enabled

**Example:**
```typescript
if (guidebook.isDebugMode()) {
  console.log("Debug mode is active");
}
```

## Action System

### `registerAction(name: string, callback: GuidebookActionCallback): this`

Registers a custom action that can be triggered from buttons or events.

**Parameters:**
- `name: string` - The action name to register
- `callback: GuidebookActionCallback` - The function to execute

**Returns:** `this` - The guidebook instance for chaining

```typescript
type GuidebookActionCallback = (player: Player, formValues?: any[]) => void | Promise<void>;
```

**Example:**
```typescript
guidebook.registerAction("give_diamond", (player, formValues) => {
  player.runCommand("give @s diamond 1");
  player.sendMessage("§aYou received a diamond!");
});

guidebook.registerAction("save_settings", async (player, formValues) => {
  if (formValues) {
    // Process form data
    const [name, age, preferences] = formValues;
    await savePlayerData(player, { name, age, preferences });
    player.sendMessage("§aSettings saved!");
  }
});
```

### `registerTextParser(name: string, callback: GuidebookTextParserCallback): this`

Registers a custom text parser for dynamic content.

**Parameters:**
- `name: string` - The parser name to register
- `callback: GuidebookTextParserCallback` - The function that returns the text value

**Returns:** `this` - The guidebook instance for chaining

```typescript
type GuidebookTextParserCallback = (player: Player) => string | number | boolean;
```

**Example:**
```typescript
guidebook.registerTextParser("current_time", (player) => {
  return new Date().toLocaleTimeString();
});

guidebook.registerTextParser("player_health", (player) => {
  return player.getComponent("health")?.currentValue ?? 20;
});

guidebook.registerTextParser("online_players", (player) => {
  return world.getAllPlayers().length;
});
```

### `triggerAction(player: Player, action: GuidebookAction | GuidebookAction[], formValues?: any[]): void`

Manually triggers an action or array of actions.

**Parameters:**
- `player: Player` - The player to execute the action for
- `action: GuidebookAction | GuidebookAction[]` - The action(s) to execute
- `formValues?: any[]` - Optional form values to pass to the action

**Example:**
```typescript
// Trigger single action
guidebook.triggerAction(player, "give_diamond");

// Trigger multiple actions
guidebook.triggerAction(player, [
  "give_diamond",
  "navigateTo:congratulations"
]);

// Trigger with form data
guidebook.triggerAction(player, "save_settings", ["John", 25, "expert"]);
```

## Static Utility Methods

### `Guidebook.showPopup(player: Player, title: string, body: string): void`

Shows a simple popup message to a player.

**Parameters:**
- `player: Player` - The player to show the popup to
- `title: string` - The popup title
- `body: string` - The popup content

**Example:**
```typescript
Guidebook.showPopup(player, "Success", "Your settings have been saved!");
```

### `Guidebook.showPage(player: Player, page: DynamicGuidebookPage): void`

Shows a dynamically created page to a player.

**Parameters:**
- `player: Player` - The player to show the page to
- `page: DynamicGuidebookPage` - The dynamic page to display

**Example:**
```typescript
const dynamicPage: DynamicGuidebookPage = {
  id: Symbol("dynamic"),
  title: "Dynamic Page",
  body: "This page was created at runtime!",
  buttons: [
    { text: "Close", action: "close" }
  ]
};

Guidebook.showPage(player, dynamicPage);
```

### `Guidebook.createActionPage(): ActionPageBuilder`

Creates a builder for constructing dynamic action pages.

**Returns:** `ActionPageBuilder` - A builder instance

**Example:**
```typescript
const page = Guidebook.createActionPage()
  .title("Dynamic Menu")
  .body("Choose an option:")
  .addButton("Option 1", "action1")
  .addButton("Option 2", "action2")
  .build();

Guidebook.showPage(player, page);
```

## Manager Access

The Guidebook class provides access to its internal managers for advanced usage:

### `pageManager: PageManager`

Access to page management functionality.

```typescript
// Perform search
guidebook.pageManager.performSearch(player, "tutorial");
```

### `debugManager: DebugManager`

Access to debug functionality (only available in debug mode).

### `formBuilder: FormBuilder`

Access to form building functionality.

### `eventManager: EventManager`

Access to event management functionality.

```typescript
// Register event hooks
guidebook.eventManager.onPageOpen("tutorial", (player) => {
  console.log(`${player.name} opened tutorial`);
});
```

### `propertyManager: PropertyManager`

Access to property management functionality.

```typescript
// Get/set properties directly
const value = guidebook.propertyManager.getProperty(player, {
  name: "level",
  scope: "player"
});

guidebook.propertyManager.setProperty(player, {
  name: "level",
  scope: "player"
}, 5);
```

### `itemManager: ItemManager`

Access to item management functionality.

```typescript
// Register custom item behaviors
guidebook.itemManager.onUse((event, guidebook) => {
  console.log("Guidebook item used!");
});
```

## Error Handling

The Guidebook system includes comprehensive error handling:

```typescript
try {
  guidebook.open(player, "nonexistent_page");
} catch (error) {
  console.error("Failed to open page:", error.message);
}

// Most methods return the guidebook instance for chaining
guidebook
  .registerAction("action1", callback1)
  .registerAction("action2", callback2)
  .registerTextParser("parser1", parser1);
```

## Complete Example

```typescript
import { world } from "@minecraft/server";
import { Guidebook } from './guidebook/Guidebook';
import guidebookData from './guidebook.json';

// Initialize guidebook
const guidebook = new Guidebook(guidebookData, {
  debugMode: true,
  logLevel: "info"
});

// Register custom actions
guidebook.registerAction("give_reward", (player) => {
  player.runCommand("give @s diamond 1");
  player.sendMessage("§aReward received!");
});

guidebook.registerAction("complete_tutorial", (player) => {
  guidebook.propertyManager.setProperty(player, {
    name: "tutorial_completed",
    scope: "player"
  }, "true");
  
  Guidebook.showPopup(player, "Tutorial Complete", 
    "Congratulations! You've completed the tutorial.");
});

// Register text parsers
guidebook.registerTextParser("server_uptime", () => {
  return Math.floor(Date.now() / 1000 - serverStartTime);
});

guidebook.registerTextParser("player_score", (player) => {
  return getPlayerScore(player.id);
});

// Register event hooks
guidebook.eventManager.onFirstPageOpen("welcome", (player) => {
  player.sendMessage("§6Welcome to the server!");
  player.runCommand("give @s bread 3");
});

// Initialize system
world.afterEvents.worldInitialize.subscribe(() => {
  guidebook.init();
});

// Handle item usage
world.afterEvents.itemUse.subscribe((event) => {
  if (event.itemStack.typeId === "my_namespace:special_book") {
    guidebook.open(event.source, "special_content");
  }
});
``` 