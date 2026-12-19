# How it works

## Why fast arrows curve

A vanilla 1.21.8 server clamps entity velocity to ±3.9 blocks/tick per axis when it sends it.
This happens in entity spawn and velocity packets.
For a projectile faster than that, both the speed and the direction the client receives are wrong.
The client flies the projectile on its own with that wrong velocity.
Then it snaps the projectile to the server position when one arrives (every 20 ticks for arrows).
That is why fast arrows look like they curve.

## What the plugin does

- When a packet with a clamped velocity goes out, the plugin sends the projectile's true position and velocity again.
  It catches the packet through ProtocolLib, including packets inside bundles.
  It sends on the channel `projectile_sync:motion`.
- It sends at the end of the same tick.
  So it always arrives after the vanilla packet, at almost the same time.
- Vanilla packets are left untouched.
  Clients without the mod get nothing, so joining and what they see stay the same.
- Only projectiles (`Projectile`) are handled.
  Server-side hits and trajectories do not change.

## Payload

`byte version (1)`, `int entity id`, `double x y z`, `double vx vy vz`.

It is 53 bytes, big-endian.
The client mod [MCmod_ProjectileSync](https://github.com/kwangsoo-assemble/MCmod_ProjectileSync) `0.1.0` reads payload version 1.
