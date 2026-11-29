# Chapter 4: Nudge, Spin, Spawn: Vectors, Transforms, and Physics

Files for *Chapter 4* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter04_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-04/TrainingFacility_Chapter04_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter04_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-04/TrainingFacility_Chapter04_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Speaking vector
- Spawning and cleaning up actors
- Pushing things around with physics
- Building in the editor with the Construction Script

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Blueprints/BP_SupplyDispenser` | a pressure plate and spawn point that launches crates |
| `/Game/Facility/Blueprints/BP_PhysicsCrate` | a labeled physics crate that thuds on hard hits and cleans itself up |
| `/Game/Facility/Blueprints/BP_LampRow` | a row of lamps built by the Construction Script |
| `/Game/Facility/Materials/M_FacilityLamp` | a lamp material with a Glow parameter |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter03_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-03/TrainingFacility_Chapter03_End.zip) from the [Chapter03](../Chapter03) folder.

## Testing checklist (from the book)

Run through these checks:

1. Play and step on the pressure plate. A crate appears at the top of the dispenser and flies forward.
2. Step off and on twice more. The crates are labeled *Crate 1*, *Crate 2*, and *Crate 3*.
3. Listen as each crate lands. You hear one thud per hard landing, with no constant rattle. Crates that crash into each other count as hard hits too, so a pile-up makes a few extra thuds.
4. Walk into a crate. It slides away and slowly comes to rest.
5. Wait thirty seconds. Each crate disappears thirty seconds after it was spawned.
6. Stop playing. Select the lamp row, and change **Lamp Count**, **Spacing**, and **Glow**. The row updates immediately each time.

## Challenge

The Supply Bay will happily spawn crates for as long as the trainee keeps stepping on the plate. Make the dispenser refuse to spawn when there are already five crates out, and print a friendly message instead.

**Hints:**

- `CratesSpawned` only goes up. You'll need a second Integer, such as `CratesAlive`, that goes up when a crate spawns and down when one disappears.
- The crate can tell the dispenser it's gone using **Event Destroyed** in the crate, and a reference to the dispenser passed in with **Expose on Spawn**.
- Put a **Branch** with `CratesAlive < 5` in front of the spawn node.

 *Chapter 5* shows a tidier way to keep track of many actors, with arrays.

**About the solution:** `BP_SupplyDispenser` counts `CratesAlive` and refuses a sixth crate; each `BP_PhysicsCrate` receives the dispenser through **Expose on Spawn** and reports back from **Event Destroyed**.

## Figures in this chapter

- Figure 4.1 – Two locations, and the vector between them
- Figure 4.2 – The dispenser, with SpawnPoint selected
- Figure 4.3 – Measuring the distance and direction to whoever stepped on the plate
- Figure 4.4 – The dispenser's forward vector, drawn in the world
- Figure 4.5 – Start + Forward × LaunchStrength = End
- Figure 4.6 – CrateMesh simulating physics with a 20 kg mass
- Figure 4.7 – CrateLabel: Instance Editable and Expose on Spawn
- Figure 4.8 – Show the label, and clean up after 30 seconds
- Figure 4.9 – Spawning a labeled crate at the arrow's transform
- Figure 4.10 – Launch it, and count it
- Figure 4.11 – Labeled crates, launched and tumbling
- Figure 4.12 – The crate's collision settings
- Figure 4.13 – Thud only on hard hits
- Figure 4.14 – M_FacilityLamp: color for Base Color, color × Glow for Emissive Color
- Figure 4.15 – For each lamp: position, post, and head
- Figure 4.16 – A private material copy for each head, with its own Glow
- Figure 4.17 – Four lamps, built by the Construction Script
- Figure 4.18 – The same actor with Lamp Count 8 and Spacing 150

---
[All chapters](../README.md)
