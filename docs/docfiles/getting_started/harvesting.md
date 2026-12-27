---
sidebar_position: 3
description: Add the Foliage Harvester Component to your character, harvest from input, show what the player is looking at and receive the rewards.
---

# Harvesting Foliage

The **Foliage Harvester Component** does the player side of harvesting for you: it traces from the player's view, sends the request to the server, checks range and cooldown and hands the rewards to you. You don't have to write any RPCs.

## Step 1: Add the Foliage Harvester Component
Open your Character, click **Add** in the **Components** panel and pick **Foliage Harvester**.

![Add a Foliage Harvester component](../../../static/img/getting_started/add-harvester-component.png)

![The component on the Character](../../../static/img/getting_started/harvester-component.png)

Select the component to see its settings:

![Foliage Harvester settings](../../../static/img/getting_started/harvester-details.png)

| Setting | What it does |
|---|---|
| **Range** | How far from the character the player can harvest. |
| **Trace Channel** | The channel of the trace. The foliage must block it. |
| **Mode** | **Interact** harvests without damage, for example for berries and mushrooms. **Damage** applies **Damage** of **Damage Type**, for axes and pickaxes. |
| **Cooldown** | The shortest time between two harvests. |
| **Auto Focus** | Keeps track of what the player is looking at, see Step 3. |

## Step 2: Harvest from input
Call **Harvest** from your input event. It returns true if the player is looking at something that can be harvested.

![Harvest from input](../../../static/img/blueprints/harvester-harvest.png)

The server traces again and does the harvest, so this works the same in single player and multiplayer. The first hit replaces the foliage instance with your Foliage Actor and already counts as a harvest.

## Step 3: Show what the player is looking at
With **Auto Focus** on, **On Focus Changed** is called for the local player when the player starts or stops looking at something harvestable. Select the component and click the **+** next to the event, then use **Foliage Data** to show a prompt.

![On Focus Changed](../../../static/img/getting_started/harvester-focus.png)

This example prints the **Resource Name**. In your game, show a widget when **Has Focus** is true and hide it when it is false.

## Step 4: Receive the rewards {#step-2-add-the-rewards-to-your-inventory}
Bind **On Rewards Received** to know what reached the player, for example to show *+3 Wood*. It is called on the server and on the owning client.

![On Rewards Received](../../../static/img/blueprints/harvester-rewards-received.png)

To put the rewards in your inventory, pick one of these:

- **Harvester Component:** make a Blueprint child of the component, override **Can Receive Reward** and **Give Rewards**, and add the child to your Character instead. See [Harvester and Inventory](/docfiles/guides/harvester-and-inventory).
- **Foliage Plugin Interface:** add it under **Class Settings → Implemented Interfaces** on your Character or Player Controller, and add the rewards in **On Foliage Harvested**. The default **Give Rewards** calls it. See [Foliage Plugin Interface](/docfiles/reference/foliage-plugin-interface).

:::info
**Give Rewards** and the interface events run on the **server**. Update a replicated inventory from there, and the clients will see the change.
:::

## Step 5: Decide what happens when the inventory is full
This applies when you override **Can Receive Reward**, the default accepts everything. **Reward Overflow** on the Data Table row decides what happens with rewards that don't fit. With **Drop As Pickup**, they are spawned in the world as a **Foliage Reward Pickup**.

To give the pickup your own look, create a Blueprint class with **Foliage Reward Pickup** as the parent and set the **Static Mesh** of its **Pickup Mesh**:

![Reward pickup Blueprint](../../../static/img/getting_started/reward-pickup-defaults.png)

Then select it in **Project Settings → Game → Foliage Plugin → Inventory**:

![Reward pickup settings](../../../static/img/getting_started/pickup-settings.png)

A player with a Foliage Harvester Component picks it up by walking into it. See [Reward pickups](/docfiles/guides/harvester-and-inventory#reward-pickups).

## Harvesting without the component
You can also apply **point damage** or **radial damage** to the foliage yourself, for example from a projectile or your own weapon code:

![Apply Point Damage to the foliage](../../../static/img/legacy/7-apply-point-damage-1024x261.png)

The rewards are then sent to the Foliage Plugin Interface, or to the harvester if the player has one.

:::warning Damage must be applied on the server
Damage applied on a client is ignored. In multiplayer, send a Server RPC from the client and apply the damage there. See [Multiplayer Harvesting](/docfiles/guides/multiplayer-harvesting).
:::

To harvest without damage from your own trace, use **Interact With Foliage**, see [Interaction and Pickups](/docfiles/guides/interaction-and-pickups).

## Next steps
- Read [Lifecycle of a Foliage Instance](/docfiles/concepts/lifecycle) to understand uses, lifetimes and respawning.
- Require tools for harvesting with [Damage Types](/docfiles/guides/damage-types).
- Make trees fall over with [Simulating Physics](/docfiles/guides/simulating-physics).
