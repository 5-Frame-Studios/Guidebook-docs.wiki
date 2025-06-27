# Text Placeholders

Text placeholders allow you to insert dynamic content into any text field in your guidebook. They are replaced with actual values when the page is displayed to players.

## Placeholder Syntax

All placeholders use double curly braces: `{{type:name|default}}`

- `type` - The placeholder type (`p`, `w`, `c`, or `parser`)
- `name` - The property or parser name
- `default` - Optional default value if the property is not set

## Property Placeholders

### Player Properties (`p:`)

Access player-specific properties that persist across sessions.

```markdown
Hello {{p:player_name|Player}}!
Your level: {{p:level|1}}
Tutorial completed: {{p:tutorial_completed|No}}
```

**Examples:**
```markdown
# Basic usage
Welcome back, {{p:display_name|Player}}!

# With default values
Your score: {{p:score|0}} points
Settings saved: {{p:settings_saved|Never}}

# In button text
- text: "Continue (Level {{p:current_level|1}})"

# In form labels
label: "Notes for {{p:display_name|yourself}}:"
```

### World Properties (`w:`)

Access world-wide properties shared by all players.

```markdown
Server: {{w:server_name|Default Server}}
MOTD: {{w:message_of_the_day|Welcome!}}
Event: {{w:current_event|None}}
```

**Examples:**
```markdown
# Server information
Welcome to {{w:server_name|Our Server}}!
Current version: {{w:server_version|1.0.0}}

# Global events
Active event: {{w:current_event|No events}}
Next restart: {{w:next_restart|Unknown}}

# Dynamic content
Today's featured item: {{w:featured_item|Diamond}}
```

### Constants (`c:`)

Access read-only player information that's always current.

Available constants:
- `player_name` - Player's display name
- `player_id` - Unique player identifier
- `player_gamemode` - Current game mode
- `player_level` - Experience level
- `player_xp` - Total experience points
- `player_dimension` - Current dimension
- `player_location` - Current position

```markdown
Hello {{c:player_name}}!
You're in {{c:player_gamemode}} mode
Current level: {{c:player_level}}
```

**Examples:**
```markdown
# Player identification
Player: {{c:player_name}} ({{c:player_id}})

# Game state
Mode: {{c:player_gamemode}}
Level: {{c:player_level}}
XP: {{c:player_xp}}

# Location info
Dimension: {{c:player_dimension}}
Position: {{c:player_location}}

# In dynamic content
Welcome {{c:player_name}} to the {{c:player_dimension}} tutorial!
```

## Custom Text Parsers (`parser:`)

Use custom text parsers registered in TypeScript for dynamic content.

```markdown
Current time: {{parser:current_time}}
Server uptime: {{parser:server_uptime}}
Online players: {{parser:online_count}}
```

**Common parser examples:**
```markdown
# Time and date
Current time: {{parser:current_time}}
Today's date: {{parser:current_date}}
Server uptime: {{parser:server_uptime}}

# Server statistics
Online players: {{parser:online_count}}/{{parser:max_players}}
Server TPS: {{parser:server_tps}}
Memory usage: {{parser:memory_usage}}

# Player statistics
Your health: {{parser:player_health}}/20
Your hunger: {{parser:player_hunger}}/20
Your score: {{parser:player_score}}

# Custom data
Weather: {{parser:current_weather}}
Temperature: {{parser:temperature}}°F
Next event: {{parser:next_event}}
```

## Usage Locations

Placeholders can be used in most text content:

### Page Content
```markdown
---
title: "Welcome {{c:player_name}}"
body: "Your level is {{p:level|1}}"
---

# Hello {{c:player_name}}!

You have {{p:coins|0}} coins on {{w:server_name|Server}}.
```

### Button Text
```yaml
buttons:
  - text: "Level {{p:level|1}} Player Menu"
    action: "navigateTo:player_menu"
  - text: "Hello {{c:player_name}}"
    action: "greet_player"
  - text: "Server: {{w:server_name|Default}}"
    action: "server_info"
```

### Form Field Labels
```yaml
fields:
  - type: "textField"
    label: "Enter name for {{c:player_name}}:"
    property: { name: "custom_name", scope: "player" }
    
  - type: "slider"
    label: "Volume for {{c:player_name}}:"
    property: { name: "volume", scope: "player" }
    min: 0
    max: 100
```

### Form Field Defaults
```yaml
fields:
  - type: "textField"
    label: "Display Name:"
    property: { name: "display_name", scope: "player" }
    default: "{{c:player_name}}"
    
  - type: "textField"
    label: "Server Message:"
    property: { name: "server_message", scope: "world" }
    default: "Welcome to {{w:server_name|Our Server}}!"
```

### Form Field Placeholders
```yaml
fields:
  - type: "textField"
    label: "Message:"
    property: { name: "message", scope: "player" }
    placeholder: "Type a message for {{c:player_name}}..."
```

### Tooltips
```yaml
fields:
  - type: "toggle"
    label: "Enable notifications"
    property: { name: "notifications", scope: "player" }
    tooltip: "{{c:player_name}} will receive server notifications"
```

### Dropdown Options
```yaml
fields:
  - type: "dropdown"
    label: "Select team:"
    property: { name: "team", scope: "player" }
    options:
      - "Team {{w:team1_name|Red}}"
      - "Team {{w:team2_name|Blue}}"
      - "Team {{w:team3_name|Green}}"
```

## Advanced Examples

### Conditional Content
```markdown
# Show different content based on properties
Status: {{p:tutorial_completed|Not completed}}
{{p:tutorial_completed|Complete the tutorial to unlock more features!}}

# Player progress
Progress: {{p:level|1}}/{{w:max_level|100}}
Experience: {{p:xp|0}}/{{p:xp_needed|100}}
```

### Nested Placeholders
```markdown
# Use placeholders in default values
Welcome {{p:display_name|{{c:player_name}}}}!

# Complex combinations
{{c:player_name}} has {{p:coins|0}} coins on {{w:server_name|Server}} ({{parser:current_time}})
```

### Dynamic Navigation
```yaml
buttons:
  - text: "{{p:next_page_title|Continue}}"
    action: "navigateTo:{{p:next_page_id|main}}"
  - text: "Back to {{p:previous_page_title|Main}}"
    action: "navigateTo:{{p:previous_page_id|main}}"
```

### Personalized Messages
```markdown
# Greeting based on time
{{parser:time_greeting}} {{c:player_name}}!

# Progress messages
{{c:player_name}}, you've completed {{p:quests_completed|0}} quests!
Your rank: {{p:player_rank|Newcomer}}

# Server status
{{w:server_name|Server}} has been online for {{parser:server_uptime}}
{{parser:online_count}} players are currently online
```

## Registering Custom Text Parsers

In your TypeScript code, register custom parsers:

```typescript
// Simple value
guidebook.registerTextParser("current_time", (player) => {
  return new Date().toLocaleTimeString();
});

// Player-specific data
guidebook.registerTextParser("player_health", (player) => {
  return player.getComponent("health")?.currentValue ?? 20;
});

// Server statistics
guidebook.registerTextParser("online_count", (player) => {
  return world.getAllPlayers().length;
});

// Complex calculations
guidebook.registerTextParser("time_greeting", (player) => {
  const hour = new Date().getHours();
  if (hour < 12) return "Good morning";
  if (hour < 18) return "Good afternoon";
  return "Good evening";
});

// External data
guidebook.registerTextParser("weather", async (player) => {
  // Could fetch from external API
  return "Sunny";
});
```

## Best Practices

### Use Meaningful Defaults
```markdown
# Good - provides fallback
Welcome {{p:display_name|Player}}!
Score: {{p:score|0}} points

# Avoid - no fallback
Welcome {{p:display_name}}!
Score: {{p:score}} points
```

### Keep Placeholders Simple
```markdown
# Good - clear and simple
Hello {{c:player_name}}!
Level: {{p:level|1}}

# Avoid - too complex
{{p:greeting|Hello}} {{p:title|}} {{c:player_name}}{{p:suffix|}}!
```

### Use Consistent Naming
```markdown
# Good - consistent naming
{{p:tutorial_completed|false}}
{{p:tutorial_started|false}}
{{p:tutorial_progress|0}}

# Avoid - inconsistent
{{p:tutorial_done|false}}
{{p:tut_start|false}}
{{p:tutorialProgress|0}}
```

### Provide Context in Defaults
```markdown
# Good - helpful defaults
Last login: {{p:last_login|Never}}
Preferred language: {{p:language|English}}

# Avoid - unclear defaults
Last login: {{p:last_login|N/A}}
Preferred language: {{p:language|0}}
```

## Common Patterns

### Progress Tracking
```markdown
**Tutorial Progress:**
- Basic Tutorial: {{p:tutorial_basic|❌ Not Started}}
- Advanced Tutorial: {{p:tutorial_advanced|❌ Not Started}}
- Expert Tutorial: {{p:tutorial_expert|❌ Not Started}}

**Completion Rate:** {{p:tutorial_completion_rate|0}}%
```

### Player Statistics
```markdown
**{{c:player_name}}'s Stats:**
- Level: {{p:level|1}}
- Experience: {{p:xp|0}}/{{p:xp_needed|100}}
- Play Time: {{p:playtime|0}} hours
- Last Seen: {{p:last_seen|Now}}
```

### Server Information
```markdown
**Server Status:**
- Name: {{w:server_name|Default Server}}
- Version: {{w:server_version|1.0.0}}
- Uptime: {{parser:server_uptime}}
- Players: {{parser:online_count}}/{{w:max_players|20}}
```

### Dynamic Content
```markdown
**Today's Information:**
- Date: {{parser:current_date}}
- Time: {{parser:current_time}}
- Weather: {{parser:weather}}
- Featured Item: {{w:daily_featured_item|Diamond}}
- Server Message: {{w:daily_message|Have a great day!}}
``` 