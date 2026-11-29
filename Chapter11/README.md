# Chapter 11: Writing It Down: SaveGame, Game Instance, and Data Tables

Files for *Chapter 11* of *Unreal Engine 5 Blueprint Scripting for Beginners*.

## Downloads

| Download | What it is |
|---|---|
| [TrainingFacility_Chapter11_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-11/TrainingFacility_Chapter11_End.zip) | The project exactly as it is at the end of this chapter |
| [TrainingFacility_Chapter11_Challenge.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-11/TrainingFacility_Chapter11_Challenge.zip) | The end-of-chapter project plus one solution to the chapter's challenge |

Unzip, then double-click `TrainingFacility/TrainingFacility.uproject`. It opens in Unreal Engine 5.8 on the `L_Facility58` level.
Both downloads include the Third Person template content, so nothing else is needed.

[DT_Objectives.csv](DT_Objectives.csv) is the spreadsheet you import in *Driving objectives from a Data Table*.

## What this chapter covers

- Deciding what deserves to be remembered
- Saving and loading with a SaveGame object
- Surviving missing or old save files
- Driving objectives from a Data Table

## Assets added in this chapter

All of the book's own assets live in `Content/Facility`, exactly as in the book's screenshots.

| Asset | What it is |
|---|---|
| `/Game/Facility/Data/SG_FacilityProgress` | the save file's contents: BestScore, RunsCompleted, SaveVersion |
| `/Game/Facility/Blueprints/BP_FacilityGameInstance` | the project's Game Instance: loads the save on Init, records each run, saves to slot Facility58, upgrades old saves, and deletes the save on request |
| `/Game/Facility/Data/S_ObjectiveRow` | the Data Table's row struct: Title (Text) and Points (Integer) |
| `/Game/Facility/Data/DT_Objectives` | the objective titles and points, imported from DT_Objectives.csv (in this folder) |
| `/Game/Facility/Blueprints/BP_FacilitySupervisor` | updated: EndMission records the run in the game instance; ApplyObjectiveTable and ApplyRow read DT_Objectives at BeginPlay |
| `/Game/Facility/UI/WBP_Overlay` | updated: the results screen shows the saved best score and New best! (ShowBestScore) |
| `/Game/Facility/Blueprints/BP_FacilityPlayerController` | updated: the Delete key deletes the save (a testing aid) |

Assets from earlier chapters are included too. Starting this chapter without the previous one? Use [TrainingFacility_Chapter10_End.zip](https://github.com/PacktPublishing/Unreal-Engine-5-Blueprint-Scripting-for-Beginners/releases/download/chapter-10/TrainingFacility_Chapter10_End.zip) from the [Chapter10](../Chapter10) folder.

## Testing checklist (from the book)

Run through these checks:

1. Delete `Saved/SaveGames/Facility58.sav` if it exists. Play and complete the mission. The results screen shows your score as the best score, with *New best!*.
2. Click **Restart** and complete a slower run. The results screen shows the lower final score and the earlier best score, with no *New best!*.
3. Restart and complete a faster run. The best score updates, with *New best!*.
4. Get caught by Kismet (or let the time run out). The run still counts, and the best score is unchanged.
5. Stop playing, and play again. The best score from step 3 is still there.
6. Press **Delete** during play. The message `Save deleted. The facility starts fresh.` appears, and the next result is a new best.
7. Close and reopen the editor, and play once more. The best score from the last run is still there.

## Challenge

A high score rewards collecting everything. Reward speed too: save the most time ever left on the clock at the end of a successful run, and show it on the results screen.

**Hints:**

- Add an **Integer** variable named `BestTimeLeft` to `SG_FacilityProgress`.
- Add a function `RecordTime` to the game instance with an **Integer** input named `TimeLeft`. Use **Max (Integer)** to keep the larger of `TimeLeft` and the saved value, then call **Save Progress**.
- In the Supervisor's `EndMission`, after **Record Run**, check whether **Result** equals **Succeeded**, and only then call **Record Time** with **Get Remaining Time**. Only a successful run counts as a fast one.
- In `ShowBestScore`, change the pattern to `Best score: {Best}{New}`, followed by **Shift** + **Enter** and `Most time left: {Time} s`, and connect the saved `BestTimeLeft` to **Time**.

**About the solution:** `SG_FacilityProgress` gains `BestTimeLeft`. The game instance's `RecordTime(TimeLeft)` keeps the larger value with **Max (Integer)** and saves; `EndMission` calls it only when the result is **Succeeded**. The results screen adds a *Most time left* line.

## Figures in this chapter

- Figure 11.1 – SG_FacilityProgress holds the three saved values
- Figure 11.2 – The project's Game Instance Class
- Figure 11.3 – Event Init loads the progress once, when the game starts
- Figure 11.4 – LoadProgress loads the save if there is one, or starts fresh
- Figure 11.5 – LoadFromSlot loads the file and checks that it's the right kind of save
- Figure 11.6 – StartFreshProgress creates a new, empty save and writes it straight away
- Figure 11.7 – SaveProgress writes the progress to the slot and reports a failure
- Figure 11.8 – RecordRun counts the run, keeps the higher score, and saves
- Figure 11.9 – EndMission records the run in the game instance before it announces the result
- Figure 11.10 – BestScoreText becomes a variable
- Figure 11.11 – ShowBestScore reads the saved best score and adds New best! when it applies
- Figure 11.12 – HandleMissionState shows the final score, then the best one
- Figure 11.13 – The results screen with the saved best score
- Figure 11.14 – UpgradeSave brings an old save up to the current version
- Figure 11.15 – The Delete key deletes the save file while you test
- Figure 11.16 – S_ObjectiveRow defines the table's columns
- Figure 11.17 – DT_Objectives, imported from the CSV file
- Figure 11.18 – ApplyRow copies one row's title and points into an objective
- Figure 11.19 – ApplyObjectiveTable applies every row, in order
- Figure 11.20 – The HUD shows the objective titles from DT_Objectives

---
[All chapters](../README.md)
