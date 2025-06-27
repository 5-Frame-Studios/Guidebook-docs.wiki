# Basic Concepts

Understanding these core concepts will help you effectively use the Guidebook system.

## System Overview

The Guidebook system transforms markdown files into interactive Minecraft UI forms. Here's how it works:

```
Markdown Files → Python Script → JSON Data → TypeScript System → Minecraft UI
```

1. **Write** markdown files with frontmatter configuration
2. **Process** with Python script to generate JSON
3. **Load** JSON data into TypeScript Guidebook system
4. **Display** as interactive forms in Minecraft

## Core Components

### Pages
**Pages** are the fundamental building blocks of your guidebook. Each page can contain:
- Title and body content
- Interactive buttons
- Form fields for input
- Event handlers
- Multiple versions based on conditions

```markdown
---
title: "My Page"
body: "Page content here"
buttons:
  - text: "Click me"
    action: "navigateTo:other_page"
---
```

### Properties
**Properties** store dynamic data that persists across sessions. They come in three scopes:

- **Player Properties** (`p:`) - Stored per-player (e.g., settings, progress)
- **World Properties** (`w:`) - Stored globally (e.g., server config)
- **Constants** (`c:`) - Read-only player data (e.g., player name, gamemode)

```markdown
Hello {{p:player_name|Player}}! 
Server: {{w:server_name|Default Server}}
You are {{c:player_name}} in {{c:player_gamemode}} mode.
```

### Actions
**Actions** define what happens when buttons are clicked or forms are submitted:

- **Navigation** - Move between pages
- **Property Changes** - Set or modify properties
- **Custom Actions** - Execute TypeScript functions

```yaml
buttons:
  - text: "Next Page"
    action: "navigateTo:next"
  - text: "Save Data"
    action: "custom_save_action"
```

### Events
**Events** trigger automatically at specific times:

- `on_open` - When page is displayed
- `on_close` - When page is closed or navigated away
- `on_first_open` - Only the first time a page is opened
- `on_submit_action` - When a form is submitted

```yaml
on_first_open:
  - action: "set_property"
    property: { name: "visited_tutorial", scope: "player" }
    value: "true"
```

## Page Types

The Guidebook system supports three distinct page types. **You cannot mix these types** - each page must be exactly one type.

### 1. Content Page (Body + Buttons)
A content page displays information with optional navigation buttons.

```markdown
---
title: "Content Page"
buttons:
  - text: "Next Page"
    action: "navigateTo:next"
  - text: "Back to Main"
    action: "navigateTo:main"
---

**Welcome to the Tutorial**

This page shows content with navigation buttons.
You can have as many buttons as needed.
```

### 2. Form Page (Fields Only)
A form page collects input from players. Forms automatically submit when navigating away.

```markdown
---
title: "Settings Form"
on_submit_action: "save_settings"
fields:
  - type: "textField"
    label: "Your name:"
    property: { name: "player_name", scope: "player" }
  - type: "toggle"
    label: "Enable notifications"
    property: { name: "notifications", scope: "player" }
---

**Configure Your Settings**

Fill out the form above. Your settings will be saved automatically.
```

### 3. Dialog Page (Body + Exactly 2 Buttons)
A dialog page presents a choice with exactly two options.

```markdown
---
title: "Confirm Action"
buttons:
  - text: "Yes, Delete"
    action: "delete_item"
  - text: "Cancel"
    action: "back"
---

Are you sure you want to delete this item? This action cannot be undone.
```

### Invalid Combinations
These combinations are **NOT allowed**:
- ❌ Content page with fields (`buttons` + `fields`)
- ❌ Form page with buttons (`fields` + `buttons`)
- ❌ Dialog page with fields (`buttons` + `fields` + body)
- ❌ Dialog page with more or less than 2 buttons

## Page Structure Rules

### Page Components
- **Title**: All page types can have a title
- **Body**: Content text (markdown or frontmatter `body`)
- **Buttons**: Navigation and action buttons
- **Fields**: Form input fields
- **Events**: `on_open`, `on_close`, `on_first_open`, `on_submit_action`

## Navigation System

### Page IDs
Each page has a unique ID based on its file path:

```
data/guidebook/main.md          → ID: "main"
data/guidebook/tutorial.md      → ID: "tutorial"  
data/guidebook/help/basics.md   → ID: "help/basics"
data/guidebook/help/main.md     → ID: "help"
```

### Navigation Stack
The system maintains a navigation history for each player:

```
Main → Tutorial → Step 1 → Step 2
                     ↑
              Current page
```

Use `"back"` action to return to the previous page.

### Navigation Actions
```yaml
# Go to specific page
action: "navigateTo:tutorial"

# Go back one page
action: "back"

# Close guidebook
action: "close"
```

## Property System Deep Dive

### Property Definition
```yaml
property:
  name: "property_name"      # Unique identifier
  scope: "player"            # player, world, or const
  defaultValue: "default"    # Value if not set
```

### Property Scopes

**Player Scope** - Individual player data:
```yaml
property: { name: "level", scope: "player", defaultValue: "1" }
```
- Stored per-player
- Persists across sessions
- Examples: settings, progress, preferences

**World Scope** - Global server data:
```yaml
property: { name: "server_name", scope: "world", defaultValue: "My Server" }
```
- Shared by all players
- Persists across server restarts
- Examples: server config, global events

**Constant Scope** - Read-only player data:
```yaml
property: { name: "player_name", scope: "const" }
```
- Cannot be modified
- Always current values
- Available constants:
  - `player_name` - Player's display name
  - `player_id` - Unique player identifier
  - `player_gamemode` - Current game mode
  - `player_level` - Experience level
  - `player_xp` - Total experience points
  - `player_dimension` - Current dimension
  - `player_location` - Current position

### Text Placeholders
Use properties in any text content:

```markdown
# Basic usage
Hello {{p:player_name}}!

# With default values
Welcome {{p:display_name|Player}}!

# Multiple properties
{{c:player_name}} has {{p:coins|0}} coins on {{w:server_name|Server}}.

# In form labels and tooltips
label: "Hello {{c:player_name}}, enter your age:"
```

## Form Fields

### Text Field
```yaml
- type: "textField"
  label: "Enter text:"
  property: { name: "text_data", scope: "player" }
  placeholder: "Type here..."
  default: "Default text"
  tooltip: "Help text"
```

### Toggle Switch
```yaml
- type: "toggle"
  label: "Enable feature"
  property: { name: "feature_enabled", scope: "player" }
  default: true
  set_properties:  # Set additional properties when toggled on
    - property: { name: "feature_timestamp", scope: "player" }
      value: "{{parser:current_time}}"
```

### Slider
```yaml
- type: "slider"
  label: "Volume level"
  property: { name: "volume", scope: "player" }
  min: 0
  max: 100
  step: 10
  default: 50
```

### Dropdown
```yaml
- type: "dropdown"
  label: "Choose option:"
  property: { name: "selected_option", scope: "player" }
  options: ["Option 1", "Option 2", "Option 3"]
  default: 0  # Index of default option
```

## Event System

### Event Types
```yaml
# Runs every time page opens
on_open:
  - action: "increment_property"
    property: { name: "page_views", scope: "player" }

# Runs when page closes
on_close:
  - action: "set_property"
    property: { name: "last_page", scope: "player" }
    value: "current_page_id"

# Runs only on first visit
on_first_open:
  - action: "set_property"
    property: { name: "tutorial_started", scope: "player" }
    value: "true"
```

### Event Actions
```yaml
# Set a property
- action: "set_property"
  property: { name: "property_name", scope: "player" }
  value: "new_value"

# Increment a number
- action: "increment_property"
  property: { name: "counter", scope: "player" }
  value: 1  # Amount to increment (optional, defaults to 1)

# Decrement a number  
- action: "decrement_property"
  property: { name: "lives", scope: "player" }
  value: 1

# Trigger script event (runs /scriptevent command)
- action: "trigger_script_event"
  script_event_id: "my_namespace:custom_event"
  message: "Event data"

# Custom actions (registered in TypeScript)
- action: "my_custom_action"
- action: "save_player_data"
- action: "award_achievement"
```

**Built-in Actions:**
These actions are handled directly by the Guidebook system:
- `navigateTo:page_id` - Navigate to a specific page
- `back` - Go back to the previous page
- `close` - Close the guidebook
- `search` - Perform a search (when used with search forms)
- `set_property` - Set a property value
- `increment_property` - Increase a numeric property
- `decrement_property` - Decrease a numeric property
- `trigger_script_event` - Execute `/scriptevent (script_event_id) (message)` Minecraft command

**Custom Actions:**
Any action name not defined as a built-in action can be registered in TypeScript using `registerAction()`. This allows you to create custom behavior that runs when buttons are clicked or events are triggered. See the [API documentation](./Api) for details on registering custom actions.

## Page Versioning

Show different content based on property values:

```yaml
title: "Dynamic Page"
versions:
  - value: "beginner"
    title: "Beginner Guide"
    body: "Basic information..."
    buttons:
      - text: "Basic Tutorial"
        action: "navigateTo:tutorial_basic"
        
  - value: "advanced"
    title: "Advanced Guide"
    body: "Advanced techniques..."
    buttons:
      - text: "Advanced Tutorial"
        action: "navigateTo:tutorial_advanced"

version_control_property:
  name: "skill_level"
  scope: "player"
  defaultValue: "beginner"
```

The system will show the version that matches the player's `skill_level` property value.

## Best Practices

### Page Organization
```
data/guidebook/
├── main.md              # Main hub page
├── tutorial/
│   ├── main.md          # Tutorial hub (ID: "tutorial")
│   ├── basics.md        # Tutorial basics (ID: "tutorial/basics")
│   └── advanced.md      # Advanced tutorial (ID: "tutorial/advanced")
├── reference/
│   ├── main.md          # Reference hub (ID: "reference")
│   └── commands.md      # Commands reference (ID: "reference/commands")
└── settings.md          # Settings page (ID: "settings")
```

### Property Naming
Use consistent, descriptive names:
```yaml
# Good
property: { name: "tutorial_completed", scope: "player" }
property: { name: "notification_enabled", scope: "player" }
property: { name: "server_motd", scope: "world" }

# Avoid
property: { name: "tc", scope: "player" }
property: { name: "flag1", scope: "player" }
property: { name: "data", scope: "world" }
```

### Navigation Design
- Always provide a way back to the main page
- Use consistent button text and icons
- Group related pages in directories
- Provide breadcrumb-style navigation for deep hierarchies

### Content Writing
- Use clear, concise language
- Leverage dynamic content for personalization
- Provide helpful default values for form fields
- Use events to track user progress and behavior

## Common Patterns

### Hub Page
```markdown
---
title: "Main Menu"
buttons:
  - text: "Tutorial"
    action: "navigateTo:tutorial"
  - text: "Reference"
    action: "navigateTo:reference"
  - text: "Settings"
    action: "navigateTo:settings"
  - text: "Search"
    action: "navigateTo:search"
---

**Welcome to the Guidebook**

Choose a section to get started.
```

### Progress Tracking
```markdown
---
title: "Tutorial Progress"
on_open:
  - action: "set_property"
    property: { name: "last_visited", scope: "player" }
    value: "tutorial_progress"
---

**Your Progress**

Tutorial completed: {{p:tutorial_completed|false}}
Pages visited: {{p:pages_visited|0}}
Last visit: {{p:last_visited|Never}}
```

### Conditional Navigation
```markdown
---
title: "Advanced Section"
versions:
  - value: "true"
    buttons:
      - text: "Continue"
        action: "navigateTo:advanced_content"
  - value: "false"
    buttons:
      - text: "Complete Tutorial First"
        action: "navigateTo:tutorial"
version_control_property:
  name: "tutorial_completed"
  scope: "player"
  defaultValue: "false"
---
```

This foundation will help you understand how all the pieces fit together as you explore the more detailed documentation sections. 