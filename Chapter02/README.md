# Chapter 2: Doors That Make Decisions: Events, Variables, and Branches

Files for *Chapter 2* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter02_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-02/TrainingFacility_Chapter02_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter02_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-02/TrainingFacility_Chapter02_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Following the execution wire and the data wires
- Giving the door a memory
- Making decisions with branches and Boolean logic
- Animating the door with a Timeline

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Blueprints/BP_FacilityDoor` | a door that opens only when unlocked and powered, animated by a Timeline |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter01_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-01/TrainingFacility_Chapter01_End.zip) from the [Chapter01](../Chapter01) folder.

## Testing checklist (from the book)

Run through these checks in Play mode:

1. With **Is Locked** checked, approach the door. It stays shut and prints "This door is locked."
2. Uncheck **Is Locked**. Approach the door. It swings open smoothly over one second.
3. Walk out of the trigger. The door swings shut, playing the same one-second animation in reverse.
4. Step out and back in quickly while it's moving. It changes direction from wherever it is, with no jump to fully open or fully closed.
5. Uncheck **Is Powered** (with **Is Locked** unchecked too). The door stays shut, because AND needs both conditions.
6. Change **Open Angle** to `-90` on the placed door. It now swings the other way, because a negative angle turns the hinge in the opposite direction.

## Challenge

Build a **sliding** door. Duplicate `BP_FacilityDoor` (right-click it in the Content Browser and choose **Duplicate**), name the copy `BP_FacilitySlidingDoor`, and change its animation so the panel slides sideways into the wall instead of swinging.

**Hints:**

- Skip the hinge and animate `DoorPanel` directly.
- Use **Lerp (Vector)** instead of **Lerp**, and **Set Relative Location** instead of **Set Relative Rotation**.
- Replace `OpenAngle` with a **Vector** variable named `OpenOffset`, set to `0`, `160`, `0`.

**About the solution:** Adds `BP_FacilitySlidingDoor`, placed at `0, 1250, 0` and unlocked, which slides `DoorPanel` with **Lerp (Vector)** and **Set Relative Location**.

## Figures in this chapter

- Figure 2.1 – The door's components: a frame, a panel, and a trigger
- Figure 2.2 – Execution flows along the top; data flows from Other Actor into Print String
- Figure 2.3 – Print String reporting who walked into the trigger
- Figure 2.4 – Choosing a variable's type
- Figure 2.5 – IsLocked: Instance Editable, in the Door category, locked by default
- Figure 2.6 – The placed door's own copy of the variables
- Figure 2.7 – The door's decision: NOT Is Locked AND Is Powered
- Figure 2.8 – Rotating the panel itself swings it around its center
- Figure 2.9 – DoorHinge, the panel's new parent, swings the door from its edge
- Figure 2.10 – Adding a Timeline to the graph
- Figure 2.11 – The Alpha track rising from 0 to 1 over one second
- Figure 2.12 – Alpha becomes an angle, the angle becomes a rotation, and the rotation drives the hinge
- Figure 2.13 – The complete door: decide, play forward, and reverse
- Figure 2.14 – An unlocked door swinging open for the trainee
- Figure 2.15 – A locked door refusing politely

---
[All chapters](../README.md)
