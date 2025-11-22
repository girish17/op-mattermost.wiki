```mermaid
C4Context
  title System Context diagram for op-mattermost
  Person(opUser, "OpenProject user", "OpenProject user/admin <br>with access token")
  Person(opAdmin, "op-mattermost admin", "op-mattermost integration admin<br> with access tokens")
  Person(mmAdmin, "Mattermost admin", "Mattermost admin<br> with bot and slash command token")

  System(openProject, "OpenProject", "Project management resources <br>incl. work packages & time logs")
  System(integration, "op-mattermost integration", "Integration between <br>OpenProject & Mattermost")
  System(mattermost, "Mattermost", "Chat channels with<br> slash commands")

  Rel(opUser, openProject, "check <br>workpackage & hours")
  Rel(opUser, mattermost, "use slash commands<br> in channels")
  Rel(mmAdmin, mattermost, "configure <br>slash & bot tokens")
  Rel(mmAdmin, opAdmin, "share<br> tokens")
  Rel(opUser, opAdmin, "share<br> tokens")
  Rel(opAdmin, integration, "configure<br> tokens")
  BiRel(mattermost, integration, "call APIs <br>with slash & bot token")
  Rel(integration, openProject, "call API with <br>access token")

  UpdateLayoutConfig($c4ShapeInRow="3")
  UpdateRelStyle(opUser, openProject, $offsetX="-130")
  UpdateRelStyle(opUser, mattermost, $offsetY="30", $offsetX="100")
  UpdateRelStyle(opAdmin, integration, $offsetY="-30")
  UpdateRelStyle(mattermost, integration, $offsetY="40", $offsetX="-40")
  UpdateRelStyle(integration, openProject, $offsetY="40", $offsetX="-40")
```
