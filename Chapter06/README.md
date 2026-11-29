# Chapter 6: Press E to Interact: Enhanced Input and Line Traces

Files for *Chapter 6* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter06_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-06/TrainingFacility_Chapter06_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter06_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-06/TrainingFacility_Chapter06_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Meeting the cast: pawn, character, controller, and game mode
- Adding one action to the template's input setup
- Looking where the player looks with line traces
- Hinting that something can be used

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Blueprints/BP_FacilityCharacter` | a child of the template's character: an over-the-shoulder camera, a camera line trace, and a 0.1 s focus timer with a *Press E* prompt |
| `/Game/Facility/Blueprints/BP_FacilityPlayerController` | a child of the template's player controller that adds IMC_Facility after Parent: BeginPlay |
| `/Game/Facility/Blueprints/BP_FacilityGameMode` | a child of the template's game mode that uses the facility's character and controller |
| `/Game/Facility/Blueprints/BP_PowerSwitch` | a lever switch that blocks the Interactable trace channel and powers Door B when activated |
| `/Game/Facility/Input/IA_Interact` | the interact action (Digital, Pressed trigger) |
| `/Game/Facility/Input/IMC_Facility` | maps E and Gamepad Face Button Left to IA_Interact |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter05_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-05/TrainingFacility_Chapter05_End.zip) from the [Chapter05](../Chapter05) folder.

## Testing checklist (from the book)

Run through these checks:

1. Play. Walk toward the switch while looking at the floor. No prompt appears.
2. Look at the switch box. *Press E to use PowerSwitch* appears and stays while you keep looking. Look away, and it disappears within a fraction of a second.
3. Look at a wall and press **E**. Nothing happens.
4. Walk into Door B. It prints *This door is locked.* and stays shut.
5. Look at the switch and press **E**. The lever swings up, the light turns green, and *Power restored* appears.
6. Press **E** again. Nothing happens, because `IsOn` is already true.
7. Walk into Door B again. It swings open.
8. Walk past the lamps, collect `TokenA`, and open Door A. Overlap-driven Blueprints keep working exactly as before. Deliberate interactions sit alongside them, and each kind suits a different job.

## Challenge

The power switch is a little too easy to flip by accident. Make it a *hold* interaction: the trainee must hold E (or the left face button) for half a second before the lever moves, and a quick tap does nothing.

**Hints:**

- You don't need to change any Blueprint. Open `IA_Interact` and change its trigger from **Pressed** to **Hold**.
- Expand the trigger's **Index [0]** to find **Hold Time Threshold**. Set it to `0.5`, and check **Is One Shot**, so the action fires once per hold.
- Keep using the **Triggered** pin. With a **Hold** trigger, **Started** fires the moment the key goes down, before the half second has passed.

**About the solution:** `IA_Interact`'s trigger is **Hold** with **Hold Time Threshold** `0.5` and **Is One Shot** checked, so a quick tap does nothing and holding E throws the switch once. No Blueprint changes; the character still listens to **Triggered**.

## Figures in this chapter

- Figure 6.1 – The template's player controller adds IMC_Default when play begins
- Figure 6.2 – Creating a child of the template's character
- Figure 6.3 – BP_FacilityGameMode uses the facility's character and controller
- Figure 6.4 – The level's GameMode Override in World Settings
- Figure 6.5 – The template's IMC_Default maps keys to IA_Jump, IA_Move, and IA_Look
- Figure 6.6 – IA_Interact: a digital action with a Pressed trigger
- Figure 6.7 – IMC_Facility maps E and Gamepad Face Button Left to IA_Interact
- Figure 6.8 – The facility controller adds IMC_Facility after the template's contexts
- Figure 6.9 – The IA_Interact event and its output pins
- Figure 6.10 – Working out where the trace starts and ends
- Figure 6.11 – Line Trace By Channel and Break Hit Result
- Figure 6.12 – The debug line from the camera stops at the lamp post
- Figure 6.13 – BP_PowerSwitch and its components
- Figure 6.14 – Creating the Interactable trace channel
- Figure 6.15 – SwitchBox blocks the Interactable channel
- Figure 6.16 – A 0.1 second timer keeps FocusedActor up to date and shows a prompt
- Figure 6.17 – The prompt appears while the trainee looks at the switch
- Figure 6.18 – Activate checks IsOn, throws the lever, and turns the light green
- Figure 6.19 – The third part of Activate powers the door
- Figure 6.20 – Casting the focused actor to BP_PowerSwitch
- Figure 6.21 – Power restored: the green light and the open Door B

---
[All chapters](../README.md)
