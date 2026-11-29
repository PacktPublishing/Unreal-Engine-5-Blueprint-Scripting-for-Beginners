# Chapter 12: Untangling the Spaghetti: Debugging and Profiling Blueprints

Files for *Chapter 12* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter12_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-12/TrainingFacility_Chapter12_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter12_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-12/TrainingFacility_Chapter12_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |
| [TrainingFacility_Chapter12_Start.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-12/TrainingFacility_Chapter12_Start.zip) | The starting point for this chapter: Chapter 11 End with five planted bugs to find |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
All three downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Meeting the bugs
- Pausing time with breakpoints and watches
- Reading the clues: logs, collision, and widgets
- Evicting work from Tick
- Profiling with evidence

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Blueprints/BP_FacilityCharacter` | fixed: the per-frame search moved to a CountNearby function on a 0.5 s timer behind Show Debug Info, printed with a Key; the second HUD is gone |
| `/Game/Facility/Blueprints/BP_FacilityDoor` | fixed: BeginPlay stores the Supervisor and checks Is Valid before binding |
| `/Game/Facility/Blueprints/BP_FacilitySupervisor` | fixed: ReportTask's Power case completes the Power objective |
| `/Game/Facility/Maps/L_Facility58` | fixed: BP_ProximityLamp2's TriggerZone uses the Blueprint's collision again |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter11_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-11/TrainingFacility_Chapter11_End.zip) from the [Chapter11](../Chapter11) folder.

## Testing checklist (from the book)

Run through these checks in the fixed project:

1. Play and press Enter. The top-left corner stays clear of debug text.
2. Walk past the three corridor lamps. Each one lights up as you approach.
3. Collect the token: *Find the access token* reads `Done`. Throw the power switch: *Restore the power* reads `Done`.
4. Walk to Door B. It opens for you.
5. Look closely at the HUD. Its text is crisp.
6. Stop playing. The **Message Log** shows no red entries.
7. Type `stat game` while playing. **Blueprint Time** is a fraction of what you measured at the start.
8. Open `BP_FacilityCharacter`'s **Class Defaults**, check **Show Debug Info**, and play. The nearby count appears in one steady line. Uncheck it afterwards.

> **Break It on Purpose**
> In `CountNearby`, change the **Print String**'s **Key** back to empty, and set the timer's **Time** to `0.01`. Before you play, predict what `stat game` and the screen will show. The screen floods again, and **Blueprint Time** climbs back toward the original cost, even though the logic is now in a function and on a timer. The work costs the same wherever it lives; the savings come from doing less of it. Restore the key and the `0.5` time afterwards.

## Challenge

You've hunted five bugs. Now plant one. Introduce a sixth bug into your fixed project, save a copy, and give it to a friend (or to yourself in a week) with just the symptom.

**Hints:**

- A good bug echoes a lesson. For example, in `BP_PatrolBot`'s `CalmDown` function, delete **Clear and Invalidate Timer by Handle** and connect the entry node straight to **Set Visibility**. The symptom: after an alarm, Kismet calms down and walks his route again, but his red light keeps flashing forever.
- Write the symptom the way a player would report it: what they did, what they expected, what happened.
- The person debugging should be able to find it with a tool from this chapter. For the flashing light, a breakpoint in `FlashAlertLight` keeps firing after `CalmDown` has run, and the call stack shows a timer calling it.

**About the solution:** A sixth bug to hand to a friend: `BP_PatrolBot`'s `CalmDown` skips **Clear and Invalidate Timer by Handle**, so after an alarm Kismet walks his route again with his red light flashing forever. A breakpoint in `FlashAlertLight` keeps firing after `CalmDown`, and the call stack shows a timer calling it.

## Figures in this chapter

- Figure 12.1 – The Start project in Play: a flood of debug text in the corner of the screen
- Figure 12.2 – The breakpoint pauses the game at Switch on Name
- Figure 12.3 – Stepping from the Power pin lands on a Complete Objective whose Id is Token
- Figure 12.4 – The Call Stack: BP_PowerSwitch's EventGraph called ReportTask
- Figure 12.5 – The Execution Trace lists the nodes that ran most recently
- Figure 12.6 – The Message Log: Accessed None trying to read property Supervisor
- Figure 12.7 – The link opens the door's EventGraph at the node that failed
- Figure 12.8 – show collision: the left lamp has a trigger box, the right lamp has none
- Figure 12.9 – The placed lamp's TriggerZone uses NoCollision, and a reset arrow shows it differs from the Blueprint
- Figure 12.10 – The Widget Reflector lists the widgets under the mouse, with the clock's text in the Details
- Figure 12.11 – Find in Blueprints lists both Create Widget nodes that create a WBP_HUD
- Figure 12.12 – The character's BeginPlay creates a second HUD
- Figure 12.13 – stat game before the fix: Blueprint Time is about 0.35 ms per frame
- Figure 12.14 – Event Tick sets a counter to zero and fetches every actor in the level, every frame
- Figure 12.15 – For each actor, it checks the interface and the distance, then counts
- Figure 12.16 – BeginPlay starts the count twice a second, only when Show Debug Info is checked
- Figure 12.17 – Print String with a Key: one line that updates in place, on screen only
- Figure 12.18 – stat game after the fix: Blueprint Time is about 0.06 ms per frame
- Figure 12.19 – The Trace menu starts a recording for Unreal Insights

---
[All chapters](../README.md)
