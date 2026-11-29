# Chapter 9: Heads Up!: Prompts, HUDs, and Overlays with UMG

Files for *Chapter 9* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter09_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-09/TrainingFacility_Chapter09_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter09_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-09/TrainingFacility_Chapter09_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

## What this chapter covers

- Swapping debug text for a real prompt
- Laying out the HUD
- One overlay, three moods: start, pause, and results
- Updating the screen only when something changes

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/UI/WBP_InteractPrompt` | the on-screen prompt, shown and hidden by the character's focus trace |
| `/Game/Facility/UI/WBP_HUD` | the HUD: objective list, m:ss clock and score, updated from the Supervisor's dispatchers |
| `/Game/Facility/UI/WBP_Overlay` | the start, pause and results screens in one Widget Switcher, with Resume and Restart buttons |
| `/Game/Facility/Input/IA_Start` | starts the mission, mapped to Enter and the gamepad's Menu button |
| `/Game/Facility/Input/IA_Pause` | pauses and resumes, mapped to P and the gamepad's View button; Trigger when Paused is checked |
| `/Game/Facility/Blueprints/BP_FacilityCharacter` | updated: creates the prompt once and shows or hides it from FocusTrace |
| `/Game/Facility/Blueprints/BP_FacilityPlayerController` | updated: creates the HUD and overlay; Enter starts and P pauses |
| `/Game/Facility/Blueprints/BP_FacilitySupervisor` | updated: waits for Enter to start, and its on-screen debug prints are gone |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter08_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-08/TrainingFacility_Chapter08_End.zip) from the [Chapter08](../Chapter08) folder.

## Testing checklist (from the book)

Run through these checks:

1. Play. The start screen appears, as in *Figure 9.22*, with the HUD visible behind it showing `3:00` and `Score: 0`.
2. Press Enter. The start screen disappears, the mouse cursor disappears, and the clock starts counting down.
3. Look at the power switch, and then away. The prompt appears and disappears.
4. Collect the token. The score reads `Score: 100`, and the first objective reads `Done`.
5. Press P. The game pauses, and the pause screen appears, as in *Figure 9.23*. The clock stops.
6. Press P again (or click **Resume**). The pause screen closes, the mouse turns the camera again, and the clock carries on.
7. Throw the switch and walk to the exit. The results screen appears with your final score, as in *Figure 9.24*.
8. Click **Restart**. The level reloads and the start screen appears again.
9. Set the Supervisor's **Time Limit** to `12`, play, press Enter, and wait. The results screen reads `TIME'S UP`. Set **Time Limit** back to `180` afterwards.

## Challenge

In the last ten seconds, the clock should demand attention. Make `TimeText` blink and grow.

**Hints:**

- At the end of `UpdateTime`, add a **Branch** that checks whether `TimeLeft` is **less than or equal to** `10`.
- While it is, use **% (Integer)** with `2` to tell even seconds from odd ones, and set the text's color with **Set Color and Opacity** to red on even seconds and white on odd ones.
- Make it grow as well, with **Set Render Scale** set to `1.3`, `1.3`. Use the **False** path to set white and a scale of `1.0`, so a restarted clock starts calm.
- The growth matters as much as the color: a warning that uses size and movement as well as color reaches every trainee, including those who see red and white differently.

**About the solution:** `WBP_HUD`'s `UpdateTime` checks whether `TimeLeft` is 10 or less. If it is, `TimeText` turns red on even seconds and white on odd ones (**% (Integer)** by 2) and grows with **Set Render Scale** 1.3; otherwise it stays white at scale 1.0.

## Figures in this chapter

- Figure 9.1 – The UMG Designer with the finished prompt and PromptText selected
- Figure 9.2 – ShowPrompt sets the text, then makes the prompt visible
- Figure 9.3 – The character creates the prompt once, adds it to the screen, and hides it
- Figure 9.4 – Looking at something usable shows its prompt; looking away hides it
- Figure 9.5 – The prompt in the game
- Figure 9.6 – The HUD layout: objectives on the left, time and score on the right
- Figure 9.7 – The Anchors presets: corners, edges, center, and stretch
- Figure 9.8 – Is Variable makes a widget available in the Graph
- Figure 9.9 – The overlay's Widget Switcher with its three screens
- Figure 9.10 – Adding an On Clicked event for a button
- Figure 9.11 – OpenScreen picks a screen, adds the overlay if needed, and frees the mouse
- Figure 9.12 – CloseOverlay removes the overlay and hands the input back to the game
- Figure 9.13 – BeginPlay finds the Supervisor, creates both widgets, and opens the start screen
- Figure 9.14 – Enter starts the mission once
- Figure 9.15 – P closes the pause screen, or pauses a mission in progress
- Figure 9.16 – UpdateTime shows the time as minutes and two-digit seconds
- Figure 9.17 – UpdateScore shows the score and refreshes the objective list
- Figure 9.18 – RefreshObjectives builds the list one line at a time
- Figure 9.19 – The HUD binds to the Supervisor and shows its starting values
- Figure 9.20 – HandleMissionState fills in the results and opens the results screen
- Figure 9.21 – The overlay listens for the end of the mission, and its buttons do their jobs
- Figure 9.22 – The start screen, with the HUD behind it
- Figure 9.23 – The pause screen
- Figure 9.24 – The results screen, with the final score and the Restart button

---
[All chapters](../README.md)
