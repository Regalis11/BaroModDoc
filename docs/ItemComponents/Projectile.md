# Projectile


## Attributes

| Attribute                              | Type  | Default value                   | Description                                                                                                                                                                                                                                         |
|----------------------------------------|-------|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| LaunchImpulse                          | float | 10                              | The impulse applied to the physics body of the item when it's launched. Higher values make the projectile faster.                                                                                                                                   |
| ImpulseSpread                          | float | 0                               | The random percentage modifier used to add variance to the launch impulse.                                                                                                                                                                          |
| LaunchRotation                         | float | 0                               | The rotation of the item relative to the rotation of the weapon when launched (in degrees).                                                                                                                                                         |
| DoesStick                              | bool  | false                           | When set to true, the item can stick to any target it hits.                                                                                                                                                                                         |
| StickToCharacters                      | bool  | false                           | Can the projectile stick to characters.                                                                                                                                                                                                             |
| StickToStructures                      | bool  | false                           | Can the projectile stick to walls.                                                                                                                                                                                                                  |
| StickToItems                           | bool  | false                           | Can the projectile stick to items.                                                                                                                                                                                                                  |
| StickToDoors                           | bool  | false                           | Can the projectile stick to doors. Caution: may cause issues.                                                                                                                                                                                       |
| StickToDeflective                      | bool  | false                           | Can the item stick even to deflective targets.                                                                                                                                                                                                      |
| StickToLightTargets                    | bool  | false                           |                                                                                                                                                                                                                                                     |
| GoThroughLightTargets                  | bool  | false                           |                                                                                                                                                                                                                                                     |
| LightTargetMassThreshold               | float | -1                              | Minimum mass of targets to stick to when StickToLightTargets is disabled. Defaults to half of the projectile's mass.                                                                                                                                |
| Hitscan                                | bool  | false                           | Hitscan projectiles cast a ray forwards and immediately hit whatever the ray hits. It is recommended to use hitscans for very fast-moving projectiles such as bullets, because using extremely fast launch velocities may cause physics glitches.   |
| HitScanCount                           | int   | 1                               | How many hitscans should be done when the projectile is launched. Multiple hitscans can be used to simulate weapons that fire multiple projectiles at the same time without having to actually use multiple projectile items, for example shotguns. |
| MaxTargetsToHit                        | int   | 1                               | How many targets the projectile can hit before it stops.                                                                                                                                                                                            |
| HitScanMaxRange                        | float | Same as HitScanAbsoluteMaxRange | How far from the launch point can the hitscan projectile still do damage? Default: 50000 (pixels), which is also the max value. On non-hitscan projectiles, use DeactivationTime                                                                    |
| MaxStructuresToHit                     | int   | -1                              | How many walls or doors the projectile can hit before it stops. If not set, defaults to MaxTargetsToHit.                                                                                                                                            |
| MaxCharactersToHit                     | int   | -1                              | How many characters the projectile can hit before it stops. If not set, defaults to MaxTargetsToHit.                                                                                                                                                |
| RemoveOnHit                            | bool  | false                           | Should the item be deleted when it hits something.                                                                                                                                                                                                  |
| Spread                                 | float | 0                               | Random spread applied to the launch angle of the projectile (in degrees).                                                                                                                                                                           |
| StaticSpread                           | bool  | false                           | Override random spread with static spread; projectiles are launched with an equal amount of angle between them. Only applies when firing multiple projectiles.                                                                                      |
| FriendlyFire                           | bool  | true                            |                                                                                                                                                                                                                                                     |
| DeactivationTime                       | float | 0                               |                                                                                                                                                                                                                                                     |
| StickDuration                          | float | 0                               |                                                                                                                                                                                                                                                     |
| MaxJointTranslation                    | float | -1                              |                                                                                                                                                                                                                                                     |
| JointBreakPoint                        | float | 1000                            |                                                                                                                                                                                                                                                     |
| Prismatic                              | bool  | true                            |                                                                                                                                                                                                                                                     |
| IgnoreProjectilesWhileActive           | bool  | false                           | Enable only if you want to make the projectile ignore collisions with other projectiles when it's shot. Doesn't have any effect, if the item is not set to be damaged by projectiles.                                                               |
| IgnoreProjectilesOfSameTypeWhileActive | bool  | false                           | Similar to IgnoreProjectilesWhileActive, but makes the projectile only ignore collisions with projectiles of the same type.                                                                                                                         |
| DamageDoors                            | bool  | false                           |                                                                                                                                                                                                                                                     |
| DamageUser                             | bool  | false                           | Can the projectile hit the user? Should generally be disabled, unless the projectile is for example something like shrapnel launched by a projectile impact.                                                                                        |

This component also supports the attributes defined in: [ItemComponent](ItemComponent.md)


## Example
```xml
<Item identifier="deepdiverduck" category="Misc" Tags="smallitem,traitormissionitem" maxstacksize="1" impacttolerance="4" inventoryiconcolor="110,120,110,255" spritecolor="110,120,110" impactsoundtag="impact_metal_heavy">
  <Projectile characterusable="false" launchimpulse="0.0" sticktocharacters="false">
    <Attack structuredamage="5">
      <Affliction identifier="blunttrauma" strength="5" />
      <Affliction identifier="stun" strength="0.5" />
      <StatusEffect type="OnUse" target="UseTarget">
        <Conditional entitytype="eq Character" />
        <Sound file="Content/Items/Weapons/Smack1.ogg" selectionmode="random" range="500" />
        <Sound file="Content/Items/Weapons/Smack2.ogg" range="500" />
      </StatusEffect>
      <StatusEffect type="OnUse" target="Limb" targetLimbs="Head">
        <Affliction identifier="concussion" strength="10" />
        <Affliction identifier="stun" strength="5" />
      </StatusEffect>
    </Attack>
  </Projectile>
  <Throwable slots="Any,RightHand,LeftHand" holdpos="0,0" handle1="0,0" throwforce="3.5" msg="ItemMsgPickUpSelect">
    <StatusEffect type="OnSecondaryUse" target="This" delay="0.1">
      <Use />
    </StatusEffect>
  </Throwable>
  [...]
</Item>
```

