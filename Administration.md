## Commands und Tools für die Administration des Serves.

**[Land Manger](https://github.com/thebrightspark/Land-Manager/wiki/Commands)**
- ```/lm show``` Zeigt alle Areas im umkreis
- ```/lm admin tool``` Gibt dem Spieler das "area tool" um bereiche fest zu legen
- ```/lm claim``` Sendet einen "claim" request an alle op's

---

**Basic Commands**
- ```/heal``` Heilt den Spieler.
- ```/spawn```
- ```/tp user1 user2``` Teleportiert "User1" zu "User2"
- ```/kill @e[type=modid:entityid]``` tötet alle aufkommen einer bestimmten entity (beispiel: minecraft:creeper)
- ```/save-all``` Speichert die Welt.
- ```/restart``` Startet den Server neu.


---

**Debug Commands**
- ```/setworldspawn``` Setzt den Welt Spawn in an diesen Punkt
- ```/forge tps``` Zeigt die aktuelle "TPS"
- ```/spark tps``` Zeigt detaillierte "TPS"
- ```/spark profiler --only-ticks-over 150``` Startet den Profiler wenn Ticks länger als 150ms dauern. -> [Spark Node Viewer](https://spark.lucko.me/docs/Using-the-viewer)
- ```/spark profiler --stop``` Stoppt den Profiler
- ```/wb``` [Forge World Border](https://www.curseforge.com/minecraft/mc-mods/worldborder-forge)
- ```/worldborder``` [FTB WorldBorder]
- ```/killall``` !Tötet alle entities! (auch selbst gespawnte oder mit nametag!) wirklich nur debug command!

---

**Event Commands**
- ```/bloodmoon force``` Erzwingt einen Bloodmoon in der nächsten Nacht.


