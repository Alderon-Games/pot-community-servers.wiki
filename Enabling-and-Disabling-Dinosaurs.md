<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>
> [!CAUTION]
> We have moved our documentation to a new location! Please visit [Dinosaur Whitelisting](https://hosting.pathoftitans.wiki/guide/dinosaurs) for the most up-to-date information for this page.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>

Important Note: The server must be stopped while editing server files. You must save your edits and restart your server for any edits to take effect.

This will set up a whitelist of permitted dinosaurs on your server. The reason why this is a whitelist, and not a blacklist (eg. a list of disabled dinosaurs) is so that as new official dinosaurs are released to the game, this new dinosaur won't suddenly appear in your server without your permission. This way, you can test the new dinosaur ahead of time and see if it is fit for your server and enable it on your own terms.

To enable/disable dinosaurs you must edit the `Game.ini` file on your server, and add the dinosaur names under the `[/Script/PathOfTitans.IGameSession]` header.

Path: `Config/WindowsServer/Game.ini`

## List of Dinosaur Names
Note: Each option must be on its own line or else it will not work.
### Herbivores:
`Albertaceratops`
`Amargasaurus`
`Anodontosaurus`
`Barsboldia`
`Camptosaurus`
`Deinocheirus`
`Eotriceratops`
`Iguanodon`
`Kentrosaurus`
`Lambeosaurus`
`Pachycephalosaurus`
`Stegosaurus`
`Struthiomimus`
`Styracosaurus`

### Carnivores:
`Alioramus`
`Allosaurus`
`Ceratosaurus`
`Concavenator`
`Daspletosaurus`
`Deinonychus`
`Kaiwhekea`
`Latenivenatrix`
`Megalania`
`Metriacanthosaurus`
`Pycnonemosaurus`
`Sarcosuchus`
`Spinosaurus`
`Suchomimus`
`Thalassodromeus`
`Tyrannosaurus`






You must use the format `+AllowedCharacters=DinosaurName` where `DinosaurName` is the name of the dinosaur you want to enable.

For modded dinosaurs, you will need to find the name of the dinosaurs you want to enable and add it to this list. You can usually find the name of the dinosaur in the mod's description, or you can contact the creator of the mod.

## Example Game.ini
```
[/Script/PathOfTitans.IGameSession]
AllowedCharacters=Struthiomimus
AllowedCharacters=Suchomimus
```
