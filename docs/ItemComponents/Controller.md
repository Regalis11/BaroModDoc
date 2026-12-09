# Controller


## Attributes

| Attribute                         | Type           | Default value | Description                                                                                                                                                                                                                 |
|-----------------------------------|----------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IsToggle                          | bool           | false         | When enabled, the item will continuously send out a signal and interacting with it will flip the signal (making the item behave like a switch). When disabled, the item will simply send out a signal when interacted with. |
| Output                            | string         | "1"           | The signal sent when the controller is being activated or is toggled on. If empty, no signal is sent.                                                                                                                       |
| FalseOutput                       | string         | "0"           | The signal sent when the controller is toggled off. If empty, no signal is sent. Only valid if IsToggle is true.                                                                                                            |
| State                             | bool           | false         | Whether the item is toggled on/off. Only valid if IsToggle is set to true.                                                                                                                                                  |
| HideHUD                           | bool           | true          | Should the HUD (inventory, health bar, etc) be hidden when this item is selected.                                                                                                                                           |
| HideAllItemComponentHUDs          | bool           | false         | Should the HUDs of all item components in this item be hidden when a character is using this controller.                                                                                                                    |
| UsableIn                          | UseEnvironment | Both          | Can the item be selected in air, underwater or both.                                                                                                                                                                        |
| DrawUserBehind                    | bool           | false         | Should the character using the item be drawn behind the item.                                                                                                                                                               |
| AllowSelectingWhenSelectedByOther | bool           | true          | Can another character select this controller when another character has already selected it?                                                                                                                                |
| AllowSelectingWhenSelectedByBot   | bool           | true          | Can another character select this controller when a bot has already selected it?                                                                                                                                            |
| AllowPuttingInOtherCharacters     | bool           | false         | Can a character put another character into this controller by dragging them and selecting this controller?                                                                                                                  |
| CanBeSelectedByCharacters         | bool           | true          | Can a character select this controller by themselves?                                                                                                                                                                       |
| SelectingKicksCharacterOut        | bool           | false         | If a character selects this controller, but another character already has it selected, should it be kicked out?                                                                                                             |
| KickOutCharacterMsg               | string         | ""            | Message displayed when there's a character inside this controller.                                                                                                                                                          |
| PutOtherCharacterMsg              | string         | ""            | Message displayed when you are putting a character into the controller.                                                                                                                                                     |
| SpawnItemOnSelected               | Identifier     | ""            | Spawns this item in the first available item container slot when a character selects this controller, if the item container is full, the character will not be able to select the controller.                               |
| NonInteractableWhenFlippedX       | bool           | false         |                                                                                                                                                                                                                             |
| NonInteractableWhenFlippedY       | bool           | false         |                                                                                                                                                                                                                             |
| RequirePower                      | bool           | false         | Does the Controller require power to function (= to send signals and move the camera focus to a connected item)?                                                                                                            |
| IsSecondaryItem                   | bool           | false         | If true, other items can be used simultaneously.                                                                                                                                                                            |
| ForceUserToStayAttached           | bool           | false         | If enabled, the user sticks to the position of this item even if the item moves.                                                                                                                                            |

This component also supports the attributes defined in: [ItemComponent](ItemComponent.md)


## Example
```xml
<Item identifier="deconstructor" tags="deconstructor,donttakeitems,dontsellitems,largeswappabledevice" category="Machine" linkable="true" allowedlinks="fabricator,medicalfabricator,locker" scale="0.5" damagedbyexplosions="true" explosiondamagemultiplier="0.2">
  <Controller msg="ItemMsgPutInside" kickoutcharactermsg="ItemMsgTakeOut" putothercharactermsg="ItemMsgPutInside" canbeselectedbycharacters="false" HideAllItemComponentHUDs="true" allowputtinginothercharacters="true" selectingkickscharacterout="true" spawnitemonselected="unidentifiedbiologicalmaterial" allowingameediting="false" UserPos="0,-20" direction="Right" canbeselected="true" selectkey="Use" drawuserbehind="true" forceusertostayattached="true">
    <limbposition limb="Head" position="74,-40" />
    <limbposition limb="Torso" position="74,-40" />
    <limbposition limb="Waist" position="74,-40" />
    <limbposition limb="LeftHand" position="74,-40" />
    <limbposition limb="RightHand" position="74,-40" />
    <limbposition limb="RightLeg" position="74,-40" />
    <limbposition limb="LeftLeg" position="74,-40" />
    <limbposition limb="RightFoot" position="74,-40" />
    <limbposition limb="LeftFoot" position="74,-40" />
    <StatusEffect type="OnActive" targettype="Character" delay="0.1" stackable="true" indetectable="true" DisableFocusingOnEntities="true" invisibletimer="0.1" IgnoreMeleeWeapons="true" PressureProtection="6500.0" setvalue="true" />
  </Controller>
  <ConnectionPanel selectkey="Action" canbeselected="true" hudpriority="10" msg="ItemMsgRewireScrewdriver">
    <GuiFrame relativesize="0.2,0.32" minsize="400,350" maxsize="480,420" anchor="Center" style="ConnectionPanel" />
    <RequiredSkill identifier="electrical" level="55" />
    <StatusEffect type="OnFailure" target="Character" targetlimbs="LeftHand,RightHand" AllowWhenBroken="true">
      <Sound file="Content/Sounds/Damage/Electrocution1.ogg" range="1000" />
      <Explosion range="100.0" force="1.0" flames="false" shockwave="false" sparks="true" underwaterbubble="false" />
      <Affliction identifier="stun" strength="4" probability="0.5" />
      <Affliction identifier="electricshock" strength="60" />
      <Affliction identifier="burn" strength="5" />
      <ParticleEmitter particle="ElectricShock" DistanceMin="10" DistanceMax="25" ParticleAmount="5" ScaleMin="0.1" ScaleMax="0.12" />
    </StatusEffect>
    <RequiredItem items="screwdriver" type="Equipped" />
    <input name="power_in" displayname="connection.powerin" />
    <output name="condition_out" displayname="connection.conditionout" />
  </ConnectionPanel>
  <ItemContainer capacity="3" canbeselected="true" hideitems="true" hudpos="0.5, 0.4" slotsperrow="3" uilabel="" allowuioverlap="true" />
  <ItemContainer capacity="5" canbeselected="true" hideitems="true" hudpos="0.5, 0.8" slotsperrow="5" uilabel="" allowuioverlap="true" />
  [...]
</Item>
```

