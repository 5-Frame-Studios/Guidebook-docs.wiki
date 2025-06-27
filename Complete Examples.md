# Complete Examples

This section provides complete, working examples of guidebook implementations that you can use as templates for your own projects.

## Example 1: Server Guidebook

A comprehensive server guidebook with rules, tutorials, and player management.

### File Structure
```
data/guidebook/
├── main.md
├── rules.md
├── tutorial/
│   ├── main.md
│   ├── basics.md
│   ├── building.md
│   └── advanced.md
├── commands.md
├── settings.md
└── search.md
```

### Main Hub Page
```markdown
<!-- data/guidebook/main.md -->
---
title: "{{w:server_name|Server}} Guidebook"
on_open:
  - action: "increment_property"
    property: { name: "guidebook_opens", scope: "player" }
    value: 1

buttons:
  - text: "Tutorial"
    action: "navigateTo:tutorial"
    icon: "textures/items/book_writable"
  - text: "Server Rules"
    action: "navigateTo:rules"
    icon: "textures/items/paper"
  - text: "Settings"
    action: "navigateTo:settings"
    icon: "textures/items/compass_item"
  - text: "Search"
    action: "navigateTo:search"
    icon: "textures/items/spyglass"
  - text: "Commands"
    action: "navigateTo:commands"
    icon: "textures/items/command_block"
---

**Welcome to {{w:server_name|Our Server}}!**

Hello **{{c:player_name}}**! Welcome to our Minecraft server.

**Quick Stats**
**Your Level:** {{p:player_level|1}}
**Time Played:** {{p:time_played|0}} hours
**Tutorial Complete:** {{p:tutorial_completed|No}}
**Guidebook Opens:** {{p:guidebook_opens|1}}

**Getting Started**

If this is your first time here, we recommend starting with the **Tutorial** to learn the basics. Make sure to read our **Server Rules** to understand our community guidelines.

Use the **Settings** page to customize your experience, and the **Search** function to quickly find information.

---
*Server uptime: {{parser:server_uptime}} | Online players: {{parser:online_count}}*
```

### Tutorial System
```markdown
<!-- data/guidebook/tutorial/main.md -->
---
title: "Tutorial Hub"
on_first_open:
  - action: "set_property"
    property: { name: "tutorial_started", scope: "player" }
    value: "true"

buttons:
  - text: "Basic Tutorial"
    action: "navigateTo:tutorial/basics"
    icon: "textures/items/arrow"
  - text: "Building Guide"
    action: "navigateTo:tutorial/building"
    icon: "textures/blocks/crafting_table_top"
  - text: "Advanced Features"
    action: "navigateTo:tutorial/advanced"
    icon: "textures/items/nether_star"
  - text: "Back to Main"
    action: "navigateTo:main"
    icon: "textures/ui/home"

versions:
  - value: "true"
    title: "Tutorial Hub [Complete]"
    body: |
      Great job! You've completed the tutorial system.
      
      **Completed Sections:**
      Basic Tutorial: {{p:tutorial_basics_completed|Not Complete}}
      Building Guide: {{p:tutorial_building_completed|Not Complete}}
      Advanced Features: {{p:tutorial_advanced_completed|Not Complete}}
      
      You can always return here to review any section.
  - value: "false"
    title: "Tutorial Hub"
    body: |
      Welcome to the tutorial system! This will teach you everything you need to know about our server.
      
      **Progress:**
      - Basic Tutorial: {{p:tutorial_basics_completed|Not Started}}
      - Building Guide: {{p:tutorial_building_completed|Not Started}}
      - Advanced Features: {{p:tutorial_advanced_completed|Not Started}}
      
      Start with the Basic Tutorial if you're new to the server.

version_control_property:
  name: "tutorial_completed"
  scope: "player"
  defaultValue: "false"
---
```

```markdown
<!-- data/guidebook/tutorial/basics.md -->
---
title: "Basic Tutorial"
on_first_open:
  - action: "set_property"
    property: { name: "tutorial_basics_started", scope: "player" }
    value: "true"

buttons:
  - text: "Mark as Complete"
    action:
      - action: "set_properties"
        properties:
          - property: { name: "tutorial_basics_completed", scope: "player" }
            value: "Complete"
          - property: { name: "tutorial_basics_completion_date", scope: "player" }
            value: "{{parser:current_date}}"
      - "tutorial_basics_complete"
      - "navigateTo:tutorial"
  - text: "Next: Building Guide"
    action: "navigateTo:tutorial/building"
  - text: "Back to Tutorial Hub"
    action: "back"
---

**Basic Tutorial**

Welcome to the basic tutorial, {{c:player_name}}!

**Server Basics**

**1. Getting Started**
**Spawn Protection:** You're safe in the spawn area
**Claims:** Use `claim` to protect your builds
**Economy:** Earn money with `jobs` and spend at `shop`

**2. Essential Commands**
`spawn` - Return to spawn
`home` - Go to your home (set with `sethome`)
`tpa <player>` - Request to teleport to a player
`msg <player> <message>` - Send a private message

**3. Server Rules Summary**
Be respectful to all players
No griefing or stealing
Keep chat family-friendly
Ask for help if you need it!

**4. Getting Help**
Use `help` for command list
Ask questions in chat - our community is friendly!
Contact staff with `ticket <message>`

**Your Progress**
Tutorial Started: {{p:tutorial_basics_started|false}}
Completion Status: {{p:tutorial_basics_completed|Not Complete}}

Click "Mark as Complete" when you've read everything!
```

### Settings Form Page (Form)
```markdown
<!-- data/guidebook/settings.md -->
---
title: "Player Settings"
on_submit_action: "save_player_settings"

fields:
  - type: "textField"
    label: "Display Name:"
    property: { name: "display_name", scope: "player" }
    placeholder: "Enter your preferred name..."
    default: "{{c:player_name}}"
    tooltip: "This name will be shown in some server features"
    
  - type: "dropdown"
    label: "Preferred Language:"
    property: { name: "language", scope: "player" }
    options: ["English", "Spanish", "French", "German", "Portuguese"]
    default: 0
    tooltip: "Choose your preferred language for server messages"
    
  - type: "slider"
    label: "Chat Notification Volume:"
    property: { name: "chat_volume", scope: "player" }
    min: 0
    max: 100
    step: 10
    default: 70
    tooltip: "Volume for chat notification sounds"
    
  - type: "toggle"
    label: "Enable Join/Leave Messages"
    property: { name: "join_leave_messages", scope: "player" }
    default: true
    tooltip: "Show messages when players join or leave"
    
  - type: "toggle"
    label: "Enable Private Messages"
    property: { name: "allow_private_messages", scope: "player" }
    default: true
    tooltip: "Allow other players to send you private messages"
    
  - type: "toggle"
    label: "Enable Server Announcements"
    property: { name: "server_announcements", scope: "player" }
    default: true
    tooltip: "Receive important server announcements"
    
  - type: "dropdown"
    label: "Time Zone:"
    property: { name: "timezone", scope: "player" }
    options: ["UTC", "EST", "PST", "CET", "JST", "AEST"]
    default: 0
    tooltip: "Your local time zone for event scheduling"
---

**Player Settings**

Customize your server experience below.

**Current Settings**
**Display Name:** {{p:display_name|{{c:player_name}}}}
**Language:** {{p:language|English}}
**Chat Volume:** {{p:chat_volume|70}}%
**Join/Leave Messages:** {{p:join_leave_messages|Enabled}}
**Private Messages:** {{p:allow_private_messages|Enabled}}
**Announcements:** {{p:server_announcements|Enabled}}
**Time Zone:** {{p:timezone|UTC}}

Fill out the form above. Your settings will be saved automatically when you navigate away from this page.

**Note:** Some settings may require a server restart to take full effect.
```

### Settings Menu Page (Content)
```markdown
<!-- data/guidebook/settings-menu.md -->
---
title: "Settings Menu"
buttons:
  - text: "Edit Settings"
    action: "navigateTo:settings"
    icon: "textures/items/compass_item"
  - text: "Reset to Defaults"
    action: "navigateTo:settings-reset-confirm"
    icon: "textures/items/barrier"
  - text: "Back to Main"
    action: "navigateTo:main"
    icon: "textures/ui/home"
---

**Settings Menu**

Choose an option below:

**Current Settings Summary:**
**Display Name:** {{p:display_name|{{c:player_name}}}}
**Language:** {{p:language|English}}
**Chat Volume:** {{p:chat_volume|70}}%
```

### Settings Reset Confirmation (Dialog)
```markdown
<!-- data/guidebook/settings-reset-confirm.md -->
---
title: "Reset Settings"
buttons:
  - text: "Yes, Reset All"
    action: "reset_player_settings"
  - text: "Cancel"
    action: "back"
---

**Are you sure you want to reset all settings to their default values?**

This action cannot be undone. All your customized settings will be lost.
```

### Search Page (Form)
```markdown
<!-- data/guidebook/search.md -->
---
title: "Search Guidebook"
on_submit_action: "search"

fields:
  - type: "textField"
    label: "Search for:"
    property: { name: "search_term", scope: "player" }
    placeholder: "Enter keywords to search..."
    tooltip: "Search through all guidebook pages for information"
---

**Search Guidebook**

Use the search function to quickly find information across all guidebook pages.

**Recent Searches**
Last search: {{p:search_term|None}}
Search count: {{p:search_count|0}}

**Quick Links**
**Tutorial:** Search for tutorial or guide
**Commands:** Search for command or help
**Rules:** Search for rules or policy
**Settings:** Search for settings or config

Enter your search term above. The search will execute automatically when you navigate away from this page.
```

### Search Results Page (Content)
```markdown
<!-- data/guidebook/search-results.md -->
---
title: "Search Results"
buttons:
  - text: "New Search"
    action: "navigateTo:search"
    icon: "textures/items/spyglass"
  - text: "Back to Main"
    action: "navigateTo:main"
    icon: "textures/ui/home"
---

**Search Results for "{{p:search_term|none}}"**

**Results:**
{{p:search_results|No results found. Try different keywords.}}

**Search again or return to the main menu using the buttons above.**
```

## Example 2: TypeScript Integration

Complete TypeScript setup with custom actions and text parsers.

```typescript
// main.ts
import { world, system } from "@minecraft/server";
import { Guidebook } from "./guidebook/Guidebook";
import guidebookData from "./guidebook.json";

// Server start time for uptime calculation
const serverStartTime = Date.now();

// Initialize guidebook
const guidebook = new Guidebook(guidebookData, {
  debugMode: true,
  logLevel: "info"
});

// Custom text parsers
guidebook.registerTextParser("server_uptime", () => {
  const uptimeMs = Date.now() - serverStartTime;
  const uptimeHours = Math.floor(uptimeMs / (1000 * 60 * 60));
  const uptimeMinutes = Math.floor((uptimeMs % (1000 * 60 * 60)) / (1000 * 60));
  return `${uptimeHours}h ${uptimeMinutes}m`;
});

guidebook.registerTextParser("online_count", () => {
  return world.getAllPlayers().length;
});

guidebook.registerTextParser("current_date", () => {
  return new Date().toLocaleDateString();
});

guidebook.registerTextParser("current_time", () => {
  return new Date().toLocaleTimeString();
});

guidebook.registerTextParser("server_tps", () => {
  // This would require actual TPS calculation
  return "20.0";
});

// Custom actions
guidebook.registerAction("save_player_settings", (player, formValues) => {
  if (formValues) {
    const [displayName, language, chatVolume, joinLeave, privateMsg, announcements, timezone] = formValues;
    
    // Save settings
    guidebook.propertyManager.setProperty(player, { name: "display_name", scope: "player" }, displayName);
    guidebook.propertyManager.setProperty(player, { name: "language", scope: "player" }, language);
    guidebook.propertyManager.setProperty(player, { name: "chat_volume", scope: "player" }, chatVolume);
    guidebook.propertyManager.setProperty(player, { name: "join_leave_messages", scope: "player" }, joinLeave);
    guidebook.propertyManager.setProperty(player, { name: "allow_private_messages", scope: "player" }, privateMsg);
    guidebook.propertyManager.setProperty(player, { name: "server_announcements", scope: "player" }, announcements);
    guidebook.propertyManager.setProperty(player, { name: "timezone", scope: "player" }, timezone);
    
    player.sendMessage("§aSettings saved successfully!");
    
    // Log settings change
    console.log(`${player.name} updated their settings`);
  }
});

guidebook.registerAction("reset_player_settings", (player) => {
  // Reset all settings to defaults
  guidebook.propertyManager.setProperty(player, { name: "display_name", scope: "player" }, player.name);
  guidebook.propertyManager.setProperty(player, { name: "language", scope: "player" }, 0);
  guidebook.propertyManager.setProperty(player, { name: "chat_volume", scope: "player" }, 70);
  guidebook.propertyManager.setProperty(player, { name: "join_leave_messages", scope: "player" }, true);
  guidebook.propertyManager.setProperty(player, { name: "allow_private_messages", scope: "player" }, true);
  guidebook.propertyManager.setProperty(player, { name: "server_announcements", scope: "player" }, true);
  guidebook.propertyManager.setProperty(player, { name: "timezone", scope: "player" }, 0);
  
  player.sendMessage("§6Settings reset to defaults!");
  guidebook.navigateTo(player, "settings");
});

guidebook.registerAction("tutorial_basics_complete", (player) => {
  player.sendMessage("§aCongratulations! You've completed the basic tutorial!");
  player.runCommand("give @s diamond 1");
  
  // Check if all tutorials are complete
  const basicsComplete = guidebook.propertyManager.getProperty(player, { name: "tutorial_basics_completed", scope: "player" });
  const buildingComplete = guidebook.propertyManager.getProperty(player, { name: "tutorial_building_completed", scope: "player" });
  const advancedComplete = guidebook.propertyManager.getProperty(player, { name: "tutorial_advanced_completed", scope: "player" });
  
  if (basicsComplete && buildingComplete && advancedComplete) {
    guidebook.propertyManager.setProperty(player, { name: "tutorial_completed", scope: "player" }, "true");
    player.sendMessage("§6You've completed ALL tutorials! You're now a server expert!");
    player.runCommand("give @s emerald 5");
  }
});

guidebook.registerAction("give_welcome_kit", (player) => {
  player.runCommand("give @s bread 10");
  player.runCommand("give @s wooden_sword 1");
  player.runCommand("give @s wooden_pickaxe 1");
  player.sendMessage("§aWelcome kit received!");
  
  guidebook.propertyManager.setProperty(player, { name: "welcome_kit_received", scope: "player" }, "true");
});

// Event hooks
guidebook.eventManager.onFirstPageOpen("main", (player) => {
  player.sendMessage("§6Welcome to the server guidebook!");
  
  // Check if they need a welcome kit
  const hasWelcomeKit = guidebook.propertyManager.getProperty(player, { name: "welcome_kit_received", scope: "player" });
  if (!hasWelcomeKit) {
    system.runTimeout(() => {
      const welcomePage = Guidebook.createActionPage()
        .title("Welcome New Player!")
        .body(`Hello ${player.name}! Since this is your first time opening the guidebook, would you like a welcome kit to get started?`)
        .addButton("Yes, give me the kit!", "give_welcome_kit")
        .addButton("No thanks, just show the guidebook", "navigateTo:main")
        .build();
      
      Guidebook.showPage(player, welcomePage);
    }, 20); // Small delay to ensure main page is processed
  }
});

guidebook.eventManager.onPageOpen("*", (player) => {
  // Track page views globally
  const currentViews = guidebook.propertyManager.getProperty(player, { name: "total_page_views", scope: "player" }) || 0;
  guidebook.propertyManager.setProperty(player, { name: "total_page_views", scope: "player" }, currentViews + 1);
});

// Initialize system
world.afterEvents.worldInitialize.subscribe(() => {
  guidebook.init();
  
  // Set server name
  guidebook.propertyManager.setProperty(world.getAllPlayers()[0] || null, { name: "server_name", scope: "world" }, "Awesome Minecraft Server");
  
  console.log("Guidebook system initialized!");
});

// Handle player join
world.afterEvents.playerSpawn.subscribe((event) => {
  const player = event.player;
  
  // Give guidebook item to new players
  const hasGuidebook = guidebook.propertyManager.getProperty(player, { name: "has_guidebook_item", scope: "player" });
  if (!hasGuidebook) {
    system.runTimeout(() => {
      player.runCommand("give @s my_namespace:guidebook 1");
      player.sendMessage("§aYou received a guidebook! Use it to learn about the server.");
      guidebook.propertyManager.setProperty(player, { name: "has_guidebook_item", scope: "player" }, "true");
    }, 60); // Wait 3 seconds after spawn
  }
});

// Chat command to open guidebook
world.beforeEvents.chatSend.subscribe((event) => {
  if (event.message === "!guide" || event.message === "!guidebook") {
    event.cancel = true;
    system.run(() => {
      guidebook.open(event.sender);
    });
  }
});

export { guidebook };
```

**Example 3: Advanced Features**

**Conditional Content System**
```markdown
<!-- data/guidebook/player-dashboard.md -->
---
title: "Player Dashboard"
versions:
  - value: "new"
    title: "Welcome, New Player!"
    body: |
      Welcome to the server! Here's what you should do first:
      
      1. Complete the tutorial
      2. Read the server rules
      3. Set up your home base
      4. Join our community Discord
    buttons:
      - text: "Start Tutorial"
        action: "navigateTo:tutorial"
      - text: "Read Rules"
        action: "navigateTo:rules"
        
  - value: "intermediate"
    title: "Player Dashboard"
    body: |
      Welcome back! Here's your progress:
      
      **Tutorial Progress:** {{p:tutorial_progress|0}}%
      **Play Time:** {{p:total_playtime|0}} hours
      **Level:** {{p:player_level|1}}
    buttons:
      - text: "View Full Stats"
        action: "navigateTo:player-stats"
      - text: "Achievements"
        action: "navigateTo:achievements"
        
  - value: "veteran"
    title: "Veteran Dashboard"
    body: |
      Welcome back, veteran player!
      
      **Rank:** {{p:player_rank|Member}}
      **Total Play Time:** {{p:total_playtime|0}} hours
      **Achievements:** {{p:achievements_unlocked|0}}/{{w:total_achievements|50}}
    buttons:
      - text: "Veteran Features"
        action: "navigateTo:veteran-features"
      - text: "Leaderboards"
        action: "navigateTo:leaderboards"

version_control_property:
  name: "player_tier"
  scope: "player"
  defaultValue: "new"
---
```

**Dynamic Quest System**
```markdown
<!-- data/guidebook/quests.md -->
---
title: "Daily Quests"
on_open:
  - action: "trigger_script_event"
    script_event_id: "server:refresh_daily_quests"
    message: "{{c:player_name}}"

buttons:
  - text: "Active Quest: {{p:daily_quest_name|No Quest}}"
    action: "view_daily_quest"
  - text: "Complete Current Quest"
    action: "complete_daily_quest"
  - text: "Get New Quest"
    action: "get_new_daily_quest"
  - text: "Quest History"
    action: "navigateTo:quest-history"
---

**Daily Quests**

Complete daily quests to earn rewards and experience!

**Current Quest**
**Quest:** {{p:daily_quest_name|No active quest}}
**Description:** {{p:daily_quest_description|Get a new quest to start!}}
**Progress:** {{p:daily_quest_progress|0}}/{{p:daily_quest_target|0}}
**Reward:** {{p:daily_quest_reward|Unknown}}

**Quest Stats**
**Quests Completed Today:** {{p:daily_quests_completed|0}}
**Total Quests Completed:** {{p:total_quests_completed|0}}
**Quest Streak:** {{p:quest_streak|0}} days

**Available Quest Types**
**Building Quests** - Construct specific structures
**Mining Quests** - Collect certain materials
**Farming Quests** - Grow and harvest crops
**Combat Quests** - Defeat specific mobs
**Fishing Quests** - Catch specific fish
```

This complete example demonstrates:

1. **Structured Content** - Organized file hierarchy
2. **Dynamic Content** - Property-based personalization
3. **Progressive Disclosure** - Content that changes based on player progress
4. **Interactive Forms** - Settings and configuration pages
5. **Custom Actions** - TypeScript integration for complex behaviors
6. **Event Handling** - Page lifecycle management
7. **Search Integration** - Built-in search functionality
8. **Conditional Logic** - Different content for different player types

You can use these examples as starting points and modify them to fit your specific server needs. 