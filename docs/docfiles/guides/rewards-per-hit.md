---
sidebar_position: 15
description: Give rewards on every hit, only when the tree is destroyed, or both, and drop the wood in the world next to the tree.
---

# Rewards per Hit

In this example the player chops a tree that takes 5 hits. Each hit sometimes gives wood, and the last hit always gives an extra log. At the end, the wood is dropped next to the tree instead of going straight into the inventory.

Every **use** of a resource gives **Rewards on Harvest**. The use that brings the uses to 0 depletes the tree, and also gives **Rewards on Depletion**.

:::note
**Drop Chance**, **Damage Per Use**, **Rewards on Depletion** and **Reward Overflow** are not in older versions of the plugin. Update the plugin if they are missing from your Data Table.
:::

## Step 1: Set the number of hits
Open the tree's row in the [Foliage Data Table](/docfiles/reference/data-table-settings) and set:

| Column | Value | Why |
|---|---|---|
| **Max Uses** | `5` | The tree can be harvested 5 times before it is depleted. With `1`, the first use also destroys it. |
| **Damage Per Use** | `0` | Every hit consumes one use, whatever its damage. |
| **Harvest Without Actor** | Off | When on, the first hit gives all rewards and removes the tree. **Max Uses** is ignored. |
| **Depleted Foliage Actor Life Time** | `5` | Seconds the depleted tree stays before it disappears. |

![The tree row with Max Uses 5, Damage Per Use 0 and Harvest Without Actor off](../../../static/img/guides/rewards-per-hit-max-uses.png)

### Stronger tools need fewer hits
Set **Damage Per Use** above `0` to make the damage matter. Damage is added up between hits, and a use is consumed each time it reaches this value. With **Damage Per Use** set to `50`:

| Damage per hit | Result |
|---|---|
| `25` | Every second hit consumes a use and gives rewards. |
| `50` | Every hit consumes a use. |
| `100` | Every hit consumes two uses, and the rewards are rolled twice. |

**Interact With Foliage** always consumes one use, and ignores **Damage Per Use**.

## Step 2: Add the rewards for each hit
Add a reward to **Rewards on Harvest**:

| Field | Value |
|---|---|
| **Reward Name** | `Wood` |
| **Item** | The wood item from your inventory system. Optional. |
| **Number of Rewards** | **Min** `1`, **Max** `3` |
| **Drop Chance** | `0.5` |

![Rewards on Harvest with 1 to 3 Wood and a Drop Chance of 0.5](../../../static/img/guides/rewards-per-hit-on-harvest.png)

**Drop Chance** goes from `0` to `1`, so `0.5` gives wood on about half of the hits. It is rolled separately for each reward and each use. A hit that gives nothing still consumes a use.

## Step 3: Add the rewards for destroying the tree
Add a reward to **Rewards on Depletion**, for example `Log` with **Drop Chance** `1`. It is given once, to the player who consumes the last use, on top of that hit's **Rewards on Harvest**.

![Rewards on Depletion with 1 Log and a Drop Chance of 1](../../../static/img/guides/rewards-per-hit-on-depletion.png)

| You want rewards | Rewards on Harvest | Rewards on Depletion |
|---|---|---|
| On every hit | Filled in | Empty |
| Only when the tree is destroyed | Empty | Filled in |
| Both | Filled in | Filled in |

The player now receives the rewards through the [Foliage Harvester Component](/docfiles/guides/harvester-and-inventory) or the [Foliage Plugin Interface](/docfiles/reference/foliage-plugin-interface). Stop here if they should go straight into the inventory.

## Step 4: Drop the wood next to the tree
The plugin already drops rewards that do not fit in the inventory as a **Foliage Reward Pickup**. To drop everything, tell it that nothing fits while the player is chopping.

1. Leave **Reward Overflow** on **Drop As Pickup** in the row.

   ![Reward Overflow set to Drop As Pickup](../../../static/img/guides/rewards-per-hit-overflow.png)
2. Make a Blueprint child of the **Foliage Harvester Component** and use it on your Character, as in [Harvester and Inventory](/docfiles/guides/harvester-and-inventory#step-3-connect-your-inventory).
3. Override **Can Receive Reward**. Break the **Context** and check **Foliage Actor** with **Is Valid**:
   - **Valid:** the reward comes from a hit on the tree. Return `0`, so it is dropped.
   - **Not valid:** the player is picking up a pickup. Return how many fit in the inventory, or the **Amount** of the **Reward** to accept everything.

   ![Can Receive Reward returns 0 when Foliage Actor is valid, and the Amount of the reward when it is not](../../../static/img/guides/rewards-per-hit-can-receive.png)
4. Override **Give Rewards** and add the **Rewards** to your inventory. It now runs when the player takes the pickup, and so does **On Rewards Received**.

   ![Give Rewards loops over the Rewards. Print String stands in for the inventory](../../../static/img/guides/rewards-per-hit-give-rewards.png)

   In this image **Print String** stands in for your inventory. Replace it with the node that adds the item.

This applies to every resource the player harvests with a Foliage Actor. To only drop wood, also check the **Resource Row** in the **Context**.

:::info
**On Foliage Rewarded** on the Foliage Manager is not called for rewards that are dropped as a pickup.
:::

### Show the wood and move it away from the trunk
A pickup spawns at the tree's location, 50 units up, and has no mesh. Make a Blueprint child of **Foliage Reward Pickup** and:

1. Override **BPE On Rewards Updated** and set the static mesh of **Pickup Mesh**, for example based on the **Reward Name**.
2. On **Begin Play**, after a **Switch Has Authority**, move the actor about 150 units in a random horizontal direction. Otherwise it is inside the trunk while the tree still stands.

   ![The pickup Blueprint sets its mesh and moves itself 150 units away from the trunk](../../../static/img/guides/rewards-per-hit-pickup-graph.png)
3. Select your class as **Reward Pickup Class** under **Inventory** in the [plugin settings](/docfiles/reference/plugin-settings). **Reward Pickup Life Span** sets how many seconds it stays, and `0` keeps it until it is picked up.

   ![Reward Pickup Class and Reward Pickup Life Span in the plugin settings](../../../static/img/guides/rewards-per-hit-pickup-settings.png)

The player takes the pickup by walking over it. To use a key instead, turn off **Pickup on Overlap** and call **Pickup** on the server.

### Use your own pickup
If you already have a wood pickup Actor that adds itself to the inventory, leave **Can Receive Reward** as it is. Override **Give Rewards** without calling the parent, and spawn your Actor near the **Location** in the **Context** for each reward.

:::warning Do not spawn it from On Rewards Received
**On Rewards Received** is called on both the server and the owning client, after the rewards were already given. Use **Give Rewards**, which only runs on the server.
:::

## Troubleshooting
**I only get rewards when the tree is destroyed**
- **Max Uses** is `1`, so the first use is also the last.
- The reward is in **Rewards on Depletion** instead of **Rewards on Harvest**.
- **Damage Per Use** is higher than the damage of a hit, so it takes several hits to consume a use.
- Your Foliage Actor overrides **Handle Foliage Damage**, for example from the [Health](/docfiles/guides/health) guide, and only calls the parent when the health reaches 0.
- You give the reward yourself in **BPE On Foliage Depleted**, which only runs when the last use is consumed.

**The tree disappears on the first hit**
- **Harvest Without Actor** is on, or **Max Uses** is `1`.

**Some hits give nothing**
- **Drop Chance** is below `1`, or **Min** in **Number of Rewards** is `0`.
- **Damage Per Use** is not reached yet.

**The wood is dropped, but cannot be picked up**
- **Can Receive Reward** returns `0` for the pickup too. Only return `0` when **Foliage Actor** is valid.
- The player has no **Foliage Harvester Component**.

**Nothing is dropped, and Can Receive Reward never runs**
- Your Foliage Actor overrides **Handle Foliage Reward** without calling the parent, so the rewards never reach the **Foliage Harvester Component**.
