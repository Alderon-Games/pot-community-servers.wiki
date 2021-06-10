## Important Note: The server must be stopped / restarted for these changes to take effect.

How to enable and disable certain base game dinosaurs.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Navigate to the following path: `Config/WindowsServer/Game.ini`

3. Click on Game.ini to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.

This will set up a whitelist of permitted dinosaurs on your server. The reason why this is a whitelist, and not a blacklist (eg. a list of disabled dinosaurs) is so that as new official dinosaurs are released to the game, this new dinosaur won't suddenly appear in your server without your permission. This way, you can test the new dinosaur ahead of time and see if it is fit for your server and enable it on your own terms.

## List of Dinosaur Names
### Herbivores:
`Albertaceratops`
`Struthiomimus`
`Camptosaurus`
`Iguanodon`
`Kentrosaurus`
`Styracosaurus`
`Lambeosaurus`
`Stegosaurus`
`Barsboldia`
`Deinocheirus`

### Carnivores:
`Alioramus`
`Deinonychus`
`Spinosaurus`
`Ceratosaurus`
`Concavenator`
`Latenivenatrix`
`Metriacanthosaurus`
`Sarcosuchus`
`Suchomimus`

You must use the format `+AllowedCharacters=DinosaurName` where `DinosaurName` is the name of the dinosaur you want to enable.

For modded dinosaurs, you will need to find the name of the dinosaurs you want to enable and add it to this list. You can usually find the name of the dinosaur in the mod's description, or you can contact the creator of the mod.

```
[/Script/PathOfTitans.IGameSession]
+AllowedCharacters=Struthiomimus
+AllowedCharacters=Suchomimus
```
Note: Each option must be on its own line or else it will not work.