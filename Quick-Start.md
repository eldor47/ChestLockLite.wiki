# Quick Start Guide

Get started with ChestLockLite in just a few minutes.

## Basic Locking

### Lock Your First Container

1. Place a chest, barrel, hopper, or furnace in the world
2. Look at the container
3. Run: `/cl lock`

That's it! The container is now locked to you.

**Supported Containers:**
- Chests (all types: regular, trapped, copper, etc.)
- Barrels
- Hoppers (if enabled in config)
- Furnaces, Blast Furnaces, Smokers (if enabled in config)

### Unlock a Container

1. Look at your locked container
2. Run: `/cl unlock`

## Using the GUI

The GUI is the easiest way to manage your containers:

1. **Shift + Right-click** any container (while sneaking and empty-handed)
2. Click the "Lock" button
3. Click "Set Password" if you want password protection
4. Toggle hopper access if needed (for hoppers and containers with hoppers nearby)

**Note:** You must have an empty hand to open the GUI via Shift + Right-click. This prevents accidentally placing items like chests or hoppers.

Alternatively, use `/cl gui` while looking at a container (works even with items in hand).

## Adding Password Protection

1. Lock your chest: `/cl lock`
2. Set a password: `/cl password mypassword123`
3. Anyone with the password can now unlock it

## Trusting Players

Share access with friends without sharing passwords:

1. Lock your chest: `/cl lock`
2. Trust a player: `/cl trust PlayerName`
3. That player can now access your chest

## Common Commands

| Command | Description |
|---------|-------------|
| `/cl lock` | Lock the container you're looking at |
| `/cl unlock` | Unlock your container |
| `/cl password <pass>` | Set or enter a password |
| `/cl trust <player>` | Trust a player |
| `/cl gui` | Open the GUI menu |
| `/cl info` | View container lock information |

## Tips

- Use the GUI (Shift + Right-click) for visual management
- Passwords can contain letters and numbers
- Trusted players don't need passwords
- Auto-lock on place can be enabled in config
- Lock barrels, hoppers, and furnaces just like chests!
- Use GUI to toggle hopper access per container

## Next Steps

- Learn about [Password Protection](Password-Protection)
- Explore [Trusted Players](Trusted-Players)
- Check the [GUI Guide](GUI-Guide) for more features
