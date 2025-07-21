# Frontmatter Reference

This is the complete reference for all frontmatter options available in guidebook markdown files.

## Page Type Constraints

**IMPORTANT:** Pages must be exactly one of these three types:

1. **Content Page**: `buttons` + `body` (optional) - Navigation and content display
2. **Form Page**: `fields` - Data collection only
3. **Dialog Page**: exactly 2 `buttons` + `body` - Confirmation dialogs

**Invalid combinations:**
- ❌ `body` + `fields` or `buttons` + `fields`  (cannot mix content and form elements)
- ❌ Dialog with ≠ 2 buttons (dialogs must have exactly two choices)
- ❌ Form with buttons (forms have their own submit button)

## Basic Properties

### `title`
**Type:** `string`  
**Required:** No  
**Default:** Page ID

The display title shown at the top of the page.

```yaml
title: "Welcome to My Guidebook"
```

### `body`
**Type:** `string`  
**Required:** No  
**Default:** Markdown content below frontmatter

The main content text of the page. If not specified, the markdown content below the frontmatter is used.

```yaml
body: "This is the page content."
```

## Interactive Elements

### `buttons`
**Type:** `array`  
**Required:** No

Array of clickable buttons displayed on the page.

```yaml
buttons:
  - text: "Next Page"
    action: "navigateTo:next"
    icon: "textures/ui/arrow_right"
  - text: "Custom Action"
    action: "my_custom_action"
  - text: "Multiple Actions"
    action:
      - "navigateTo:page1"
      - action: "set_properties"
        properties:
          - property: { name: "visited", scope: "player" }
            value: "true"
```

#### Button Properties

**`text`** (required)
- **Type:** `string`
- Button display text
- Supports property placeholders: `"Hello {{c:player_name}}"`

**`action`** (required)
- **Type:** `string | object | array`
- Action(s) to perform when clicked
- See [Button Actions](#button-actions) section

**`icon`** (optional)
- **Type:** `string`
- Texture path for button icon
- Example: `"textures/items/diamond"`

### `fields`
**Type:** `array`  
**Required:** No

Array of form input fields for data collection.

```yaml
fields:
  - type: "textField"
    label: "Your Name:"
    property: { name: "player_name", scope: "player" }
    placeholder: "Enter your name..."
    default: "{{c:player_name}}"
    tooltip: "This will be your display name"
    
  - type: "toggle"
    label: "Enable notifications"
    property: { name: "notifications", scope: "player" }
    default: true
    set_properties:
      - property: { name: "notification_time", scope: "player" }
        value: "{{parser:current_time}}"
        
  - type: "slider"
    label: "Volume Level"
    property: { name: "volume", scope: "player" }
    min: 0
    max: 100
    step: 10
    default: 50
    
  - type: "dropdown"
    label: "Choose Language:"
    property: { name: "language", scope: "player" }
    options: ["English", "Spanish", "French"]
    default: 0
```

#### Common Field Properties

**`type`** (required)
- **Type:** `string`
- Field type: `"textField"`, `"toggle"`, `"slider"`, `"dropdown"`

**`label`** (required)
- **Type:** `string`
- Display label for the field
- Supports property placeholders

**`property`** (required)
- **Type:** `object`
- Property definition for storing the field value
- See [Property Definition](#property-definition)

**`default`** (optional)
- **Type:** `any`
- Default value for the field
- Supports property placeholders

**`tooltip`** (optional)
- **Type:** `string`
- Help text shown on hover
- Supports property placeholders

#### Text Field Properties

**`placeholder`** (optional)
- **Type:** `string`
- Placeholder text shown when empty
- Supports property placeholders

#### Toggle Field Properties

**`set_properties`** (optional)
- **Type:** `array`
- Properties to set when toggle is activated
- Each item has `property` and `value` fields

#### Slider Field Properties

**`min`** (required)
- **Type:** `number`
- Minimum slider value

**`max`** (required)
- **Type:** `number`
- Maximum slider value

**`step`** (required)
- **Type:** `number`
- Step size for slider increments

#### Dropdown Field Properties

**`options`** (required)
- **Type:** `array`
- Array of option strings
- Supports property placeholders in each option

## Page Events

### `on_open`
**Type:** `array`  
**Required:** No

Events triggered every time the page is opened.

```yaml
on_open:
  - action: "increment_property"
    property: { name: "page_views", scope: "player" }
    value: 1
  - action: "set_property"
    property: { name: "last_visited", scope: "player" }
    value: "{{parser:current_time}}"
```

### `on_close`
**Type:** `array`  
**Required:** No

Events triggered when the page is closed or navigated away from.

```yaml
on_close:
  - action: "set_property"
    property: { name: "time_spent", scope: "player" }
    value: "{{parser:session_duration}}"
```

### `on_first_open`
**Type:** `array`  
**Required:** No

Events triggered only the first time a player opens the page.

```yaml
on_first_open:
  - action: "set_property"
    property: { name: "tutorial_started", scope: "player" }
    value: "true"
  - action: "trigger_script_event"
    script_event_id: "my_namespace:tutorial_started"
    message: "{{c:player_name}}"
```

### `on_submit_action`
**Type:** `string`  
**Required:** No

Custom action to trigger when a form with fields is submitted.

```yaml
on_submit_action: "save_settings"
```

Common values:
- `"search"` - Enable built-in search functionality
- Custom action names registered in TypeScript

## Page Versioning

### `versions`
**Type:** `array`  
**Required:** No

Different versions of the page based on property values.

```yaml
versions:
  - value: "beginner"
    title: "Beginner Guide"
    body: "Welcome, new player!"
    buttons:
      - text: "Basic Tutorial"
        action: "navigateTo:tutorial_basic"
        
  - value: "intermediate"
    title: "Intermediate Guide"
    body: "You're making progress!"
    buttons:
      - text: "Intermediate Tutorial"
        action: "navigateTo:tutorial_intermediate"
        
  - value: "advanced"
    title: "Advanced Guide"
    body: "Master level content!"
    buttons:
      - text: "Advanced Tutorial"
        action: "navigateTo:tutorial_advanced"
```

Each version can override any page property except `id` and `versions`.

### `version_control_property`
**Type:** `object`  
**Required:** If using versions

Property that controls which version is displayed.

```yaml
version_control_property:
  name: "skill_level"
  scope: "player"
  defaultValue: "beginner"
```

## Display Options

### `showInSearch`
**Type:** `boolean`  
**Required:** No  
**Default:** `true`

Controls whether this page appears in search results.

```yaml
showInSearch: false  # Hide from search
```

### `associated_block`
**Type:** `string`  
**Required:** No

Block identifier that opens this page when the guidebook item is used on it.

```yaml
associated_block: "minecraft:crafting_table"
```

When a player uses the guidebook item on a crafting table, this page will open directly.

### `associated_item`
**Type:** `string`  
**Required:** No

Item identifier that adds a "Get Item" button in creative mode, allowing the player to receive the specified item.

```yaml
associated_item: "minecraft:diamond"
```

When set and the player is in creative mode, a "Get Item" button appears, allowing the player to receive the specified item. Includes logic for handling item delivery and user feedback.

## Nested Pages

### `children`
**Type:** `array`  
**Required:** No

Nested child pages that are automatically flattened during processing.

```yaml
children:
  - title: "Child Page 1"
    body: "This is a child page"
    buttons:
      - text: "Back to Parent"
        action: "back"
  - title: "Child Page 2"
    body: "Another child page"
```

Child pages inherit the parent's path structure for their IDs.

## Property Definition

Properties are defined using this structure:

```yaml
property:
  name: "property_name"        # Unique identifier
  scope: "player"              # "player", "world", or "const"
  defaultValue: "default"      # Optional default value
```

### Property Scopes

**`"player"`** - Stored per-player, persists across sessions
```yaml
property: { name: "tutorial_completed", scope: "player", defaultValue: "false" }
```

**`"world"`** - Stored globally, shared by all players
```yaml
property: { name: "server_name", scope: "world", defaultValue: "My Server" }
```

**`"const"`** - Read-only player constants
```yaml
property: { name: "player_name", scope: "const" }
```

Available constants:
- `player_name` - Player's display name
- `player_id` - Unique player identifier  
- `player_gamemode` - Current game mode
- `player_level` - Experience level
- `player_xp` - Total experience points
- `player_dimension` - Current dimension
- `player_location` - Current position

## Button Actions

### Navigation Actions

**Navigate to page:**
```yaml
action: "navigateTo:page_id"
```

**Go back:**
```yaml
action: "back"
```

**Close guidebook:**
```yaml
action: "close"
```

**Search (requires search field):**
```yaml
action: "search"
```

### Property Actions

**Set single property:**
```yaml
action:
  action: "set_properties"
  properties:
    - property: { name: "level", scope: "player" }
      value: 5
```

**Set multiple properties:**
```yaml
action:
  action: "set_properties"
  properties:
    - property: { name: "tutorial_completed", scope: "player" }
      value: "true"
    - property: { name: "completion_date", scope: "player" }
      value: "{{parser:current_date}}"
```

### Custom Actions

**Single custom action:**
```yaml
action: "my_custom_action"
```

**Multiple actions:**
```yaml
action:
  - "navigateTo:next_page"
  - "my_custom_action"
  - action: "set_properties"
    properties:
      - property: { name: "action_triggered", scope: "player" }
        value: "true"
```

## Event Actions

Events support these action types:

### `set_property`
```yaml
- action: "set_property"
  property: { name: "property_name", scope: "player" }
  value: "new_value"
```

### `increment_property`
```yaml
- action: "increment_property"
  property: { name: "counter", scope: "player" }
  value: 1  # Optional, defaults to 1
```

### `decrement_property`
```yaml
- action: "decrement_property"
  property: { name: "lives", scope: "player" }
  value: 1  # Optional, defaults to 1
```

### `trigger_script_event`
```yaml
- action: "trigger_script_event"
  script_event_id: "my_namespace:custom_event"
  message: "Event data string"
```

## Page Type Examples

### Content Page Example

```yaml
---
title: "Tutorial Overview"
showInSearch: true
associated_block: "minecraft:lectern"
associated_item: "minecraft:diamond_sword"

# Page events
on_first_open:
  - action: "set_property"
    property: { name: "tutorial_visited", scope: "player" }
    value: "true"

on_open:
  - action: "increment_property"
    property: { name: "tutorial_views", scope: "player" }

buttons:
  - text: "Next: {{p:next_page_title|Advanced}}"
    action: "navigateTo:advanced"
    icon: "textures/ui/arrow_right"
  - text: "Save Progress"
    action:
      - action: "set_properties"
        properties:
          - property: { name: "progress_saved", scope: "player" }
            value: "true"
      - "navigateTo:main"

# Conditional versions
versions:
  - value: "true"
    title: "Tutorial Overview (Completed)"
    body: "You've already completed this section!"
  - value: "false"
    title: "Tutorial Overview"
    body: "Welcome to this new section!"

version_control_property:
  name: "tutorial_completed"
  scope: "player"
  defaultValue: "false"
---

**Tutorial Overview**

This page demonstrates a content page with buttons and conditional versions.

Progress saved: {{p:progress_saved|No}}
```

### Form Page Example

```yaml
---
title: "Player Feedback Form"
on_submit_action: "save_feedback"

fields:
  - type: "textField"
    label: "Feedback for {{c:player_name}}:"
    property: { name: "player_feedback", scope: "player" }
    placeholder: "Enter your feedback here..."
    tooltip: "Your feedback helps us improve the server"
    
  - type: "slider"
    label: "Server Rating (1-10):"
    property: { name: "server_rating", scope: "player" }
    min: 1
    max: 10
    step: 1
    default: 5
    
  - type: "toggle"
    label: "Recommend to friends"
    property: { name: "would_recommend", scope: "player" }
    default: true
---

**Player Feedback**

We value your feedback! Please fill out the form above.

Your current rating: {{p:server_rating|Not set}}
```

### Dialog Page Example

```yaml
---
title: "Delete Confirmation"
buttons:
  - text: "Yes, Delete"
    action: "delete_player_data"
  - text: "Cancel"
    action: "back"
---

**Are you sure you want to delete all your player data?**

This action cannot be undone. All your progress, settings, and achievements will be permanently lost.
```

## Validation Rules

- `title` and `body` support property placeholders
- `buttons` array cannot be empty if specified
- `fields` array cannot be empty if specified  
- `versions` requires `version_control_property`
- Property names must be unique within their scope
- Button actions must be valid action strings or objects
- Field types must be one of the supported types
- Event actions must use valid action types 