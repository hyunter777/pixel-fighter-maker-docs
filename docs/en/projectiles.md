# Projectiles

Four projectiles, each with its own hit effect, are ready to use as prefabs in `Assets/PixelActionHero/Projectiles/`:

| Projectile | Id | Fired by default |
|---|---|---|
| Sword Wave | `sword_wave` | `throw` with a weapon in hand |
| Dagger | `dagger` | `throw` with an empty hand |
| Fireball | `fireball` | `cast`, and `throw` with the Mage Staff in hand |
| Ice Lance | `ice_lance` | pick it in the editor or in code |

- **It works by itself:** a hero saved in the editor has a `HeroProjectileLauncher`, which fires at the `hit` moment of `cast` and
  `throw`, also inside combos. The shot flies the way the hero faces, stops at the first 2D collider and plays its hit effect.
- **Dealing damage:** subscribe to the launcher and to each shot.

```csharp
var launcher = root.GetComponent<HeroProjectileLauncher>();
launcher.Launched += shot => shot.Hit += (projectile, target) =>
{
    if (target != null) Debug.Log(projectile.id + " hit " + target.name);
};
launcher.choice = "ice_lance";                 // always this one; HeroProjectileLauncher.Auto or .Off
```

- **On the prefab:** speed, range, hit layers (`hitMask`), triggers and thickness. The hero's own colliders are never hit.
- **Without a hero:** `projectilePrefab.Launch(feetPosition, facing)` sends one off from anywhere.
- **Your own projectile:** put a sheet in `Art/Projectiles/`, add an entry to `projectiles.json` there and choose
  **Assets > Pixel Action Hero Maker > Build Projectiles**. Or make a prefab with `HeroProjectile` and add it to
  `Projectiles/HeroProjectiles.asset`.
- **Height:** a shot leaves at the height of the hand. That height belongs to the motion: **Cast Height** and **Throw Height** in
  `Projectiles/HeroProjectiles.asset`. Set one to 0 to use the projectile's own **Launch Offset** instead.
- The hit effects throw pieces that come to rest on the ground the hero stood on when firing.
