# Chapter 1: Let There Be Light: Your First Blueprint in Unreal Engine 5

Files for *Chapter 1* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter01_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-01/TrainingFacility_Chapter01_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter01_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-01/TrainingFacility_Chapter01_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Entering Training Facility 5.8
- Taking an ‘actor’ apart
- Getting introduced to the Blueprint Editor
- Building a lamp that notices you as you walk to it

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Maps/L_Facility58` | the facility level (a copy of the template's Lvl_ThirdPerson) |
| `/Game/Facility/Blueprints/BP_ProximityLamp` | a lamp that switches on when the trainee walks near it |

## Testing checklist (from the book)

A Blueprint in the Content Browser is a recipe that nobody has cooked yet. To see it work, place it in the level:

1. Return to the Level Editor. The trainee starts on a round platform in the middle of the level, facing a ramp.
2. Drag `BP_ProximityLamp` into the Viewport and place it on the floor at the foot of the ramp.
3. Add two more lamps in a row across the trainee's path, about eight meters apart. For exact positions, set their **Locations** to `(1250, -800, 0)`, `(1250, 0, 0)`, and `(1250, 800, 0)`.
4. Press **Play**.

Walk down the ramp toward the middle lamp. As you enter its trigger box, the light switches on and throws a nice warm pool of light around the post, as shown in *Figure 1.16*. Walk away, and it switches off. Achievement unlocked.

Each lamp is a separate **instance** of the same Blueprint. You wrote the recipe once and cooked it three times, and each copy looks after its own light. *Chapter 3* builds on that idea.

Two more ways to test are worth knowing right now:

- **Eject** (**F8** while playing) lets you fly around the running game and select things. Select a lamp in the **Outliner** to see its components live, as in *Figure 1.17*. Press **F8** again to return to the trainee.
- **Simulate** (**Alt + S**) runs the level with no player at all. In this case, the lamps stay dark because nobody walks into them, which is a neat demonstration that nothing happens unless an event starts it.

## Challenge

A lamp that switches fully off is a bit dramatic. Change `BP_ProximityLamp` so the light is always visible, **dims to 10%** of its brightness when the trainee leaves, and returns to full brightness when they come back.

**Hint:** search for the **Set Intensity** node.

**About the solution:** `BP_ProximityLamp` keeps its light on and uses **Set Intensity** to dim to 10% when the trainee leaves.

## Figures in this chapter

- Figure 1.1 – Engine versions in the Library tab of the Epic Games Launcher
- Figure 1.2 – Creating the TrainingFacility project from the Third Person template
- Figure 1.3 – The main areas of the Level Editor
- Figure 1.4 – The project's folder structure, with the Facility folder for our own content
- Figure 1.5 – Setting L_Facility58 as the default map in Project Settings
- Figure 1.6 – The move tool and the Transform section of the Details panel
- Figure 1.7 – The components that make up the template's character
- Figure 1.8 – Choosing Actor as the parent class of a new Blueprint
- Figure 1.9 – The Blueprint Editor for BP_ProximityLamp
- Figure 1.10 – The three default event nodes in a new Event Graph
- Figure 1.11 – The lamp's three components
- Figure 1.12 – LampLight's settings, with Visible unchecked
- Figure 1.13 – TriggerZone's custom collision settings: only Pawns overlap
- Figure 1.14 – Switching the light on when something overlaps TriggerZone
- Figure 1.15 – The complete lamp graph
- Figure 1.16 – A lamp switching on as the trainee walks into its trigger box
- Figure 1.17 – Inspecting a running lamp after ejecting with F8

---
[All chapters](../README.md)
