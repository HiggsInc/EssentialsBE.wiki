<p>You can configure the following permission nodes with any <code>Permission Manager Plugin</code></p>

<ul>
<li>
<code>essentials.ban</code>:
<ul>
<li>Default: false</li>
<li>Description: Ban utilities nodes</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.ban.exempt</code>:
<ul>
<li>Default: op</li>
<li>Description: Prevent the player from being banned</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.colorchat</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to chat using colors!</li>
</ul>
</li>
<li>
<code>essentials.afk</code>:
<ul>
<li>Default: false</li>
<li>Description: Toggle the AFK status</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.afk.use</code>:
<ul>
<li>Default: true</li>
<li>Description: Change self AFK status</li>
</ul>
</li>
<li>
<code>essentials.afk.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Change other's AFK status</li>
</ul>
</li>
<li>
<code>essentials.afk.preventauto</code>:
<ul>
<li>Default: op</li>
<li>Description: Players with this permission will NOT be put into AFK after a period of inaction</li>
</ul>
</li>
<li>
<code>essentials.afk.kickexempt</code>:
<ul>
<li>Default: op</li>
<li>Description: Exempt the user from being auto kicked for AFK</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.antioch</code>:
<ul>
<li>Default: op</li>
<li>Description: Place live TNT at the spot you're looking at</li>
</ul>
</li>
<li>
<code>essentials.back</code>:
<ul>
<li>Default: false</li>
<li>Description: Return to your previous spot before teleporting</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.back.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Return to your previous spot before teleporting</li>
</ul>
</li>
<li>
<code>essentials.back.ondeath</code>:
<ul>
<li>Default: op</li>
<li>Description: Return to the place where you die</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.balance</code>:
<ul>
<li>Default: false</li>
<li>Description: Allow players to see their balance</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.balance.use</code>:
<ul>
<li>Default: true</li>
<li>Description: See your current balance</li>
</ul>
</li>
<li>
<code>essentials.balance.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Let players to see other's balance</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.bigtree</code>:
<ul>
<li>Default: op</li>
<li>Description: Spawns a big tree</li>
</ul>
</li>
<li>
<code>essentials.break</code>:
<ul>
<li>Default: false</li>
<li>Description: Breaks the block you're looking at</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.break.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Breaks the block you're looking at</li>
</ul>
</li>
<li>
<code>essentials.break.bedrock</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to break Bedrock</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.broadcast</code>:
<ul>
<li>Default: op</li>
<li>Description: Broadcast a message</li>
</ul>
</li>
<li>
<code>essentials.burn</code>:
<ul>
<li>Default: op</li>
<li>Description: Set a player on fire</li>
</ul>
</li>
<li>
<code>essentials.clearinventory</code>:
<ul>
<li>Default: false</li>
<li>Description: Clear a player inventory</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.clearinventory.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Clear self inventory</li>
</ul>
</li>
<li>
<code>essentials.clearinventory.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Clear other's inventory</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.compass</code>:
<ul>
<li>Default: true</li>
<li>Description: Display your current bearing direction</li>
</ul>
</li>
<li>
<code>essentials.condense</code>:
<ul>
<li>Default: true</li>
<li>Description: Compact items into blocks in your inventory!</li>
</ul>
</li>
<li>
<code>essentials.delhome</code>:
<ul>
<li>Default: true</li>
<li>Description: Remove one of your homes</li>
</ul>
</li>
<li>
<code>essentials.delwarp</code>:
<ul>
<li>Default: op</li>
<li>Description: Remove a warp</li>
</ul>
</li>
<li>
<code>essentials.depth</code>:
<ul>
<li>Default: true</li>
<li>Description: Get your current height related to sea-level</li>
</ul>
</li>
<li>
<code>essentials.eco</code>:
<ul>
<li>Default: false</li>
<li>Description: Access to the /eco command</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.eco.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Access the /eco command</li>
</ul>
</li>
<li>
<code>essentials.eco.loan</code>:
<ul>
<li>Default: true</li>
<li>Description: Allow players to have negative balance</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.essentials</code>:
<ul>
<li>Default: op</li>
<li>Description: See the current Essentials version</li>
</ul>
</li>
<li>
<code>essentials.extinguish</code>:
<ul>
<li>Default: false</li>
<li>Description: Extinguish a player</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.extinguish.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Extinguish yourself</li>
</ul>
</li>
<li>
<code>essentials.extinguish.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Extinguish other players</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.fly</code>:
<ul>
<li>Default: false</li>
<li>Description: Fly in Survival or Adventure mode!</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.fly.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Switch your own fly mode</li>
</ul>
</li>
<li>
<code>essentials.fly.others</code>:
<ul>
<li>Default: op</li>
<li>Description: Make other players fly!</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.gamemode</code>:
<ul>
<li>Default: op</li>
<li>Description: Change your gamemode!</li>
</ul>
</li>
<li>
<code>essentials.geoip</code>:
<ul>
<li>Default: false</li>
<li>Description: GeoLocation nodes</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.geoip.show</code>:
<ul>
<li>Default: op</li>
<li>Description: See other's location in the real world</li>
</ul>
</li>
<li>
<code>essentials.geoip.hide</code>:
<ul>
<li>Default: false</li>
<li>Description: Hide location from other users that 'have' permissions to see it</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.getpos</code>:
<ul>
<li>Default: false</li>
<li>Description: Get any player's position</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.getpos.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Get your position</li>
</ul>
</li>
<li>
<code>essentials.getpos.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Get other player's position</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.god</code>:
<ul>
<li>Default: false</li>
<li>Description: Prevent a player to take any damage</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.god.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Prevent you to take damage</li>
</ul>
</li>
<li>
<code>essentials.god.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Prevent other players to take damage</li>
</ul>
</li>
<li>
<code>essentials.god.pvp</code>:
<ul>
<li>Default: op</li>
<li>Description: Let you attack other players while you're in god mode</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.hat</code>:
<ul>
<li>Default: op</li>
<li>Description: Get some new cool headgear!</li>
</ul>
</li>
<li>
<code>essentials.heal</code>:
<ul>
<li>Default: false</li>
<li>Description: Heal yourself or other players</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.heal.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Heal yourself</li>
</ul>
</li>
<li>
<code>essentials.heal.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Heal other players</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.home</code>:
<ul>
<li>Default: false</li>
<li>Description: Get to your home!</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.home.use</code>:
<ul>
<li>Default: true</li>
<li>Description: List or teleport to your homes</li>
</ul>
</li>
<li>
<code>essentials.home.bed</code>:
<ul>
<li>Default: true</li>
<li>Description: Set a home where you last sleep</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.item</code>:
<ul>
<li>Default: op</li>
<li>Description: Gives yourself an item</li>
</ul>
</li>
<li>
<code>essentials.itemdb</code>:
<ul>
<li>Default: op</li>
<li>Description: Let you see information attached to an item</li>
</ul>
</li>
<li>
<code>essentials.itemspawn</code>:
<ul>
<li>Default: op</li>
<li>Description: Let you spawn any item using /item</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.itemspawn.item-all</code>:
<ul>
<li>Default: op</li>
<li>Description: Let you spawn any item</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.jump</code>:
<ul>
<li>Default: op</li>
<li>Description: Teleport you to the block you're looking at</li>
</ul>
</li>
<li>
<code>essentials.kickall</code>:
<ul>
<li>Default: op</li>
<li>Description: Kick all the online players except the sender</li>
</ul>
</li>
<li>
<code>essentials.kill</code>:
<ul>
<li>Default: false</li>
<li>Description: Kill a player!</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.kill.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Commit to suicide</li>
</ul>
</li>
<li>
<code>essentials.kill.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Kill other players</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.kit</code>:
<ul>
<li>Default: false</li>
<li>Description: Access to the /kit command</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.kit.use</code>:
<ul>
<li>Default: true</li>
<li>Description: Access to the /kit command</li>
</ul>
</li>
<li>
<code>essentials.kit.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Give a kit to other players</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.lightning</code>:
<ul>
<li>Default: op</li>
<li>Description: Strike a lightning!</li>
</ul>
</li>
<li>
<code>essentials.more</code>:
<ul>
<li>Default: op</li>
<li>Description: Get a stack of the item you're holding</li>
</ul>
</li>
<li>
<code>essentials.msg</code>:
<ul>
<li>Default: true</li>
<li>Description: Send private messages to other players</li>
</ul>
</li>
<li>
<code>essentials.mute</code>:
<ul>
<li>Default: false</li>
<li>Description: Mute a player from the chat</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.mute.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Mute a player from the chat</li>
</ul>
</li>
<li>
<code>essentials.mute.exempt</code>:
<ul>
<li>Default: op</li>
<li>Description: Prevent a player from being muted</li>
</ul>
</li>
<li>
<code>essentials.mute.notify</code>:
<ul>
<li>Default: true</li>
<li>Description: Tell a user until when is muted from the chat</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.near</code>:
<ul>
<li>Default: false</li>
<li>Description: Let you search for near players</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.near.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Display players near to you</li>
</ul>
</li>
<li>
<code>essentials.near.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Let you see who is near to another player</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.nick</code>:
<ul>
<li>Default: false</li>
<li>Description: Change your or others name</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.nick.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Change self nickname</li>
</ul>
</li>
<li>
<code>essentials.nick.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Change others name</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.nuke</code>:
<ul>
<li>Default: false</li>
<li>Description: Spawn a thin carpet of bomb</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.nuke.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Spawn a thin carpet of bomb</li>
</ul>
</li>
<li>
<code>essentials.nuke.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to spawn a nuke on other player's position</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.oversizedstacks</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to get oversized stacks</li>
</ul>
</li>
<li>
<code>essentials.pay</code>:
<ul>
<li>Default: true</li>
<li>Description: Pay another player from your balance</li>
</ul>
</li>
<li>
<code>essentials.powertool</code>:
<ul>
<li>Default: false</li>
<li>Description: Allow to toggle and use PowerTool</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.powertool.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Access the /powertool command</li>
</ul>
</li>
<li>
<code>essentials.powertool.append</code>:
<ul>
<li>Default: op</li>
<li>Description: Let you add multiple commands to the PowerTool</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.powertooltoggle</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to disable PowerTool from all the items (of a player)</li>
</ul>
</li>
<li>
<code>essentials.ptime</code>:
<ul>
<li>Default: false</li>
<li>Description: Change your current time!</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.ptime.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Change your own time</li>
</ul>
</li>
<li>
<code>essentials.ptime.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Change other's time</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.pvp</code>:
<ul>
<li>Default: op</li>
<li>Description: Toggle PvP on/off</li>
</ul>
</li>
<li>
<code>essentials.realname</code>:
<ul>
<li>Default: op</li>
<li>Description: See a player's realname</li>
</ul>
</li>
<li>
<code>essentials.repair</code>:
<ul>
<li>Default: false</li>
<li>Description: Repair the item you're holding</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.repair.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Access the /repair command</li>
</ul>
</li>
<li>
<code>essentials.repair.all</code>:
<ul>
<li>Default: op</li>
<li>Description: Let you repair all the damaged tools/armors on your inventory</li>
</ul>
</li>
<li>
<code>essentials.repair.armor</code>:
<ul>
<li>Default: op</li>
<li>Description: Let your repair the equipped armor while using /repair all</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.reply</code>:
<ul>
<li>Default: true</li>
<li>Description: Allow the player to quick reply to the last player that messaged him</li>
</ul>
</li>
<li>
<code>essentials.seen</code>:
<ul>
<li>Default: op</li>
<li>Description: Check player's last online time</li>
</ul>
</li>
<li>
<code>essentials.sell</code>:
<ul>
<li>Default: true</li>
<li>Description: Sell an item with the /sell command</li>
</ul>
</li>
<li>
<code>essentials.sethome</code>:
<ul>
<li>Default: true</li>
<li>Description: Create/update a home</li>
</ul>
</li>
<li>
<code>essentials.setspawn</code>:
<ul>
<li>Default: op</li>
<li>Description: Change your server's general spawn</li>
</ul>
</li>
<li>
<code>essentials.setwarp</code>:
<ul>
<li>Default: op</li>
<li>Description: Create/update a warp</li>
</ul>
</li>
<li>
<code>essentials.setworth</code>:
<ul>
<li>Default: op</li>
<li>Description: Sets the worth of an item</li>
</ul>
</li>
<li>
<code>essentials.sign</code>:
<ul>
<li>Default: false</li>
<li>Description: Allow to manage special signs</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.sign.break</code>:
<ul>
<li>Default: false</li>
<li>Description: Allow to remove special signs</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.sign.break.free</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to remove Free signs</li>
</ul>
</li>
<li>
<code>essentials.sign.break.gamemode</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to remove Gamemode signs</li>
</ul>
</li>
<li>
<code>essentials.sign.break.heal</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to remove heal signs</li>
</ul>
</li>
<li>
<code>essentials.sign.break.kit</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to remove kit signs</li>
</ul>
</li>
<li>
<code>essentials.sign.break.repair</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to remove repair signs</li>
</ul>
</li>
<li>
<code>essentials.sign.break.time</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to remove Time signs</li>
</ul>
</li>
<li>
<code>essentials.sign.break.teleport</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to remove Teleport signs</li>
</ul>
</li>
<li>
<code>essentials.sign.break.warp</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to remove Warp signs</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.sign.color</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to create colored signs</li>
</ul>
</li>
<li>
<code>essentials.sign.create</code>:
<ul>
<li>Default: false</li>
<li>Description: Allow to create special signs</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.sign.create.free</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to create Free signs</li>
</ul>
</li>
<li>
<code>essentials.sign.create.gamemode</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to create Gamemode signs</li>
</ul>
</li>
<li>
<code>essentials.sign.create.heal</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to create Heal signs</li>
</ul>
</li>
<li>
<code>essentials.sign.create.kit</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to create Kit signs</li>
</ul>
</li>
<li>
<code>essentials.sign.create.repair</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to create Repair signs</li>
</ul>
</li>
<li>
<code>essentials.sign.create.time</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to create Time signs</li>
</ul>
</li>
<li>
<code>essentials.sign.create.teleport</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to create Teleport signs</li>
</ul>
</li>
<li>
<code>essentials.sign.create.warp</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to create Warp signs</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.sign.use</code>:
<ul>
<li>Default: false</li>
<li>Description: Allow to use special signs</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.sign.use.free</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to use Free signs</li>
</ul>
</li>
<li>
<code>essentials.sign.use.gamemode</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to use Gamemode signs</li>
</ul>
</li>
<li>
<code>essentials.sign.use.heal</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to use Heal signs</li>
</ul>
</li>
<li>
<code>essentials.sign.use.kit</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to use Kit signs</li>
</ul>
</li>
<li>
<code>essentials.sign.use.repair</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to use Repair signs</li>
</ul>
</li>
<li>
<code>essentials.sign.use.time</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to use Time signs</li>
</ul>
</li>
<li>
<code>essentials.sign.use.teleport</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to use Teleport signs</li>
</ul>
</li>
<li>
<code>essentials.sign.use.warp</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to use Warp signs</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.spawn</code>:
<ul>
<li>Default: false</li>
<li>Description: Teleport to server's main spawn</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.spawn.use</code>:
<ul>
<li>Default: true</li>
<li>Description: Teleport to server's spawn position</li>
</ul>
</li>
<li>
<code>essentials.spawn.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Teleport others to the server's main spawn</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.sudo</code>:
<ul>
<li>Default: false</li>
<li>Description: Run a command as another player</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.sudo.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Run a command as another player</li>
</ul>
</li>
<li>
<code>essentials.sudo.exempt</code>:
<ul>
<li>Default: false</li>
<li>Description: Prevent from being Sudo'ed</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.suicide</code>:
<ul>
<li>Default: op</li>
<li>Description: Kill yourself</li>
</ul>
</li>
<li>
<code>essentials.tpa</code>:
<ul>
<li>Default: true</li>
<li>Description: Request a player to teleport to its position</li>
</ul>
</li>
<li>
<code>essentials.tpaccept</code>:
<ul>
<li>Default: true</li>
<li>Description: Accept a Teleport Request</li>
</ul>
</li>
<li>
<code>essentials.tpahere</code>:
<ul>
<li>Default: true</li>
<li>Description: Request a player to teleport to your position</li>
</ul>
</li>
<li>
<code>essentials.tpall</code>:
<ul>
<li>Default: op</li>
<li>Description: Teleport all the online players to you</li>
</ul>
</li>
<li>
<code>essentials.tpdeny</code>:
<ul>
<li>Default: true</li>
<li>Description: Decline a Teleport Request</li>
</ul>
</li>
<li>
<code>essentials.tphere</code>:
<ul>
<li>Default: op</li>
<li>Description: Teleport another player to you</li>
</ul>
</li>
<li>
<code>essentials.tempban</code>:
<ul>
<li>Default: op</li>
<li>Description: Temporary bans a player</li>
</ul>
</li>
<li>
<code>essentials.top</code>:
<ul>
<li>Default: op</li>
<li>Description: Teleport to the highest block above you</li>
</ul>
</li>
<li>
<code>essentials.tree</code>:
<ul>
<li>Default: op</li>
<li>Description: Spawns a tree</li>
</ul>
</li>
<li>
<code>essentials.unlimited</code>:
<ul>
<li>Default: false</li>
<li>Description: Allow the player to place unlimited blocks</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.unlimited.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Access the /unlimited command</li>
</ul>
</li>
<li>
<code>essentials.unlimited.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to enable unlimited placing of blocks to other players</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.update</code>:
<ul>
<li>Default: false</li>
<li>Description: Allow to update EssentialsPE to the latest available version, or to check if there is one available</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.update.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Allow to update EssentialsPE with the '/essentials update' command</li>
</ul>
</li>
<li>
<code>essentials.update.notify</code>:
<ul>
<li>Default: op</li>
<li>Description: Get notified when a new version of EssentialsPE if found</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.vanish</code>:
<ul>
<li>Default: false</li>
<li>Description: Hide yourself or another player</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.vanish.use</code>:
<ul>
<li>Default: op</li>
<li>Description: Hide yourself from other players</li>
</ul>
</li>
<li>
<code>essentials.vanish.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Hide other players</li>
</ul>
</li>
<li>
<code>essentials.vanish.pvp</code>:
<ul>
<li>Default: op</li>
<li>Description: Let you attack other players while you're vanished</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.warp</code>:
<ul>
<li>Default: false</li>
<li>Description: Teleport to a warp</li>
<li>Children Nodes:
<ul>
<li>
<code>essentials.warp.use</code>:
<ul>
<li>Default: true</li>
<li>Description: Teleport to a warp</li>
</ul>
</li>
<li>
<code>essentials.warp.other</code>:
<ul>
<li>Default: op</li>
<li>Description: Teleport other players to a warp</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<code>essentials.whois</code>:
<ul>
<li>Default: true</li>
<li>Description: Display information about a player</li>
</ul>
</li>
<li>
<code>essentials.world</code>:
<ul>
<li>Default: op</li>
<li>Description: Teleport to another world</li>
</ul>
</li>
<li>
<code>essentials.worth</code>:
<ul>
<li>Default: true</li>
<li>Description: Get the price of an item</li>
</ul>
</li>
</ul>