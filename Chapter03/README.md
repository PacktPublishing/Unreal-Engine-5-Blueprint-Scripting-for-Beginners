# Chapter 3: One Token, Many Doors: Functions, Custom Events, and Configurable Actors

Files for *Chapter 3* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter03_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-03/TrainingFacility_Chapter03_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter03_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-03/TrainingFacility_Chapter03_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Making one Blueprint behave two ways
- Folding repeated nodes into functions
- Choosing a function, a custom event, or a macro
- Linking the door to its token
- Keeping graphs readable

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Blueprints/BP_AccessToken` | a collectible, configurable access token |
| `/Game/Facility/Blueprints/BP_FacilityDoor` | updated: RequiredToken reference and HasAccess function |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter02_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-02/TrainingFacility_Chapter02_End.zip) from the [Chapter02](../Chapter02) folder.

## Testing checklist (from the book)

Run through these checks in Play mode:

1. Approach the door without collecting anything. It stays shut and prints "This door is locked."
2. Look at the tokens. Both spin slowly around the vertical axis, as in *Figure 3.15*.
3. Collect `TokenB`. It plays the pickup sound and disappears. The door still stays shut.
4. Collect `TokenA`, and return to the door. It swings open, as shown in *Figure 3.16*.
5. Walk back to where `TokenA` was. Nothing happens: it's hidden, and its collision is off.
6. Stop playing, clear the door's **Required Token**, and uncheck its **Is Locked** box. Play again. The door opens without a token, using its fallback.

Set the door's **Required Token** back to `TokenA` and check **Is Locked** again when you've finished.

## Challenge

Add a second gate to the facility without creating any new Blueprint, function, or variable. Place another `BP_FacilityDoor` on the opposite side of the start platform, at **Location** `0`, `1250`, `0` with **Rotation Z** `90`, and connect it to `TokenB`.

**Hints:**

- Duplicate the existing door with **Ctrl + D**, then type the new **Location** into the **Details** panel.
- Give `TokenB` a **Token Id** that describes its door, such as `DoorB`.
- If you get stuck, compare your new door's **Door** category with *Figure 3.13*.

**About the solution:** Adds a second `BP_FacilityDoor` at `0, 1250, 0`, linked to `TokenB` (Token Id `DoorB`). No new Blueprint, function, or variable.

## Figures in this chapter

- Figure 3.1 – The token's components, with Spinner selected
- Figure 3.2 – Points: Instance Editable, with a description and a 0–100 range
- Figure 3.3 – Two tokens from one Blueprint; TokenA's own settings in Details
- Figure 3.4 – The feedback nodes selected, ready for Collapse to Function
- Figure 3.5 – The four feedback nodes replaced by one function call
- Figure 3.6 – Inside PlayCollectFeedback
- Figure 3.7 – CanBeCollectedBy: a pure function with one input and one output
- Figure 3.8 – The finished token: the overlap decides, and Collect acts
- Figure 3.9 – Searching for Delay inside a function: the latent node isn't offered
- Figure 3.10 – Choosing BP Access Token as the variable's type
- Figure 3.11 – HasAccess: ask the token if there is one; otherwise, use Is Locked
- Figure 3.12 – The door's decision: Has Access AND Is Powered
- Figure 3.13 – The placed door's Required Token set to TokenA
- Figure 3.14 – The most famous error in Blueprints: Accessed None
- Figure 3.15 – The trainee approaching the door, with both tokens waiting
- Figure 3.16 – TokenA collected, and the door opening for the trainee

---
[All chapters](../README.md)
