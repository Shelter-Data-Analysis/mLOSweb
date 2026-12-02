# mLOSweb User Guide

## Overview

mLOSweb is a free web page that measures how long animals stay in a shelter, at [shelter-data-analysis.github.io/mLOSweb](https://shelter-data-analysis.github.io/mLOSweb/). A shelter loads a spreadsheet exported from its records software, answers questions about it, and gets charts, tables, an Excel workbook, and a PowerPoint slide deck. Nothing needs to be installed, and the records do not leave the computer.

The page answers questions such as these:

- Are animals staying longer or shorter than they used to, for example since a new program or policy?
- Which animals stay longest: strays, owner surrenders, or transfers in? Large dogs or small ones?
- Once an animal has been in care for 20 days, how much longer is it likely to stay, and are its likely outcomes different from a new arrival's?
- How do the animals seen on kennel rounds differ from the animals arriving at intake?

A simple average of length of stay (LOS) misleads when some animals are still in care, because their stays have not ended yet. mLOSweb uses survival analysis, the method medicine uses for the time until an event, which counts the animals still in care correctly. The analysis is best run on one species at a time, such as dogs or cats.

The page walks through ten numbered steps and an optional eleventh. Each step opens once the one before it is done. Most of the time goes to answering questions about the shelter's own categories, such as what each outcome type means.

## How it works

The page runs two programs, unchanged, inside the browser tab. ShelterDataPrep (written in Python) cleans and standardizes the export. mLOS (written in R) analyzes the cleaned data. A deck builder that comes with mLOS then writes the slide deck. The browser runs Python and R through WebAssembly, so no server does any computing.

The work flows in three stages:

1. **Prepare.** Steps 1 to 7 load the export, say which column holds what, choose the animals and dates to study, and produce the prepared data.
2. **Analyze.** Step 8 asks what the shelter's outcome and intake types mean and how to group animals, then runs mLOS.
3. **Report and save.** Step 9 builds the slide deck and its workbook. Step 10 saves every file in one zip.

The records stay private. Everything runs in the browser tab, and the page sends nothing anywhere. The email in the optional step 11 holds no results and no animal records, and the user decides whether to send it.

The page keeps nothing once its tab is closed or reloaded. Save the zip in step 10 before leaving; the page asks for confirmation when files have not been downloaded.

Every run writes two small files that record its answers: a ShelterDataPrep configuration (the answers in steps 2 to 6) and an mLOS settings file (the choices in step 8). Loading them on a later visit, with the same records, fills in the same answers again.

## Before you start

An export of the shelter's stays is all that is needed. Export it from the shelter's records software as an Excel workbook (.xlsx or .xlsm) or a CSV file, with one row per stay and a row of column names at the top. An animal that came in twice has two rows.

The export needs these columns. Their names do not matter; step 2 matches them.

| Item | What it holds | Needed? |
| --- | --- | --- |
| Animal ID | One identifier per animal | Yes |
| Intake date | The day the animal arrived | Yes |
| Outcome date | The day it left; blank while still in care | Yes |
| Intake type | Stray, owner surrender, transfer in, and so on | Yes |
| Outcome type | Adoption, return to owner, transfer, euthanasia, and so on | Yes |
| Species | Dog, cat, and so on | Yes |
| Size | Small, medium, large | Optional |
| Date of birth | For age groups | Optional |

Other columns, such as sex or intake condition, can be used to compare animals.

**Include the animals still in care.** Export every animal that arrived in the date range, including those with no outcome yet. An export limited to the animals that left misses the longest stays. Ask for a range that starts at least a year before the period of interest, so the animals already in care at its start are present.

Have these at hand:

- The shelter's outcome types, and what each one means: adoption, transfer, euthanasia, and so on.
- Any record types that are not real shelter stays, such as dead on arrival, quarantine holds, or animals boarded for another agency.
- Dates of real events worth comparing before and after, such as a new program or a policy change.

Use a recent desktop browser on a computer with plenty of memory. The page starts Python and R in the background when it opens; the line under its introduction says when they are ready. To learn the page before using the shelter's own records, use a demo file in step 1.

## Step-by-step instructions

Each part below matches a numbered step on the page. While the page works, the button pressed turns into a turning ring with a label such as "Preparing the data..."; wait for it to finish.

### Step 1: Load your shelter's records

1. Open the page and wait for the line under the introduction to say that Python and R are ready.
2. Beside "or choose your own file", click the file button and pick the export. To practice first, pick a file from the demo list and click **Use this demo file** instead. Each demo file is a real shelter's records, published for research, with its source named beside the button.
3. For a workbook with several sheets, check the **Sheet** the page picked: it picks the sheet whose column names match the most needed items. Pick another if it is wrong.
4. Look over the first rows the page shows. They should look like the export.

The page says what it repaired in a workbook, such as a heading merged across columns. Empty columns and empty rows are left out.

**Back with files from an earlier run?** Open the section of that name under step 1 and load the ShelterDataPrep configuration, the mLOS settings file, or both. The page fills in the earlier answers to check or change, and lists any change it makes to a file.

### Step 2: Say which column is which

Each shelter's software names its columns its own way. For each item (animal ID, intake date, outcome date, intake type, outcome type, and optionally size and date of birth), pick the column that holds it. The page fills in its best guesses; check each one against the first rows shown in step 1.

### Step 3: Choose the animals to study

1. Pick the **Species column**, then tick each species to study under **Species to study**. Tick more than one when the shelter records one kind of animal under several names, such as DOG and PUPPY. When more than one is ticked, a box advises analyzing each animal type separately: types usually differ in how long they stay and how they leave, and one analysis blends them. To study each type, tick one at a time and run the page again for each.
2. Under **Records that are not shelter stays**, pick a column, then tick its values that mark records to set aside, such as dead on arrival, quarantine holds, or boarding for another agency. **Add another column** adds a second rule.
3. Under **Ways to compare animals**, tick each column that might be worth comparing animals by, such as size or sex. The list holds the age group and the columns with 2 to 100 different values. While two or more species are ticked, it also holds the species column, so a combined study can still compare the species. Step 8 compares by one of them at a time.

Leave unticked any column recorded when an animal leaves, such as an outcome subtype or the condition at outcome. Comparing stays by how they ended mixes the outcome into the comparison.

### Step 4: Choose the date format

The same date can be written several ways: 3/4/2024 is March 4 in one file and April 3 in another. The page tries each format it knows on every date and lists those that read at least one. Select the format that reads all of them. When two formats both read every date, check a date whose true value is known. A time written beside a date is left out.

### Step 5: Set the study window

Set the **First day** and the **Stop date** of the span of time to study. The stop date is the day after the last day studied. Every stay that overlaps the window is kept, including the animals already in care on its first day.

The page proposes a window from the dates in the export. It also guesses how the export was cut: by intake date, by outcome date, or both. When the window reaches past what that cut covers, the page says so and what the analysis would miss. A window that starts at least a horizon's length (365 days to start with; set in step 8) after the export's first intake avoids most of these warnings.

### Step 6: Define the age groups

The page works out each animal's age on its intake day from its date of birth and places it in an age group. Each group runs up to and including its upper age, in years. Edit the names and ages to match the shelter's own groups; leave a name blank to remove that group. An animal older than the last group is left out; one with no date of birth goes in a group named `_UNKNOWN_`. With no date-of-birth column, there are no age groups.

### Step 7: Prepare the data

Click **Prepare the data**. The page applies the answers from steps 2 to 6 and shows a table of what was done and how many rows each rule changed or removed. Look it over: a rule that removed far more rows than expected points to a wrong answer in an earlier step. Change it and prepare again.

A few fixed rules apply to every file, such as standardizing size labels. Outcome and intake types stay as the export writes them; step 8 asks what each means.

### Step 8: Run the analysis

Step 8 holds the choices that shape the analysis. Work through its parts in order.

1. **Classify the outcomes.** Each outcome type is listed with its number of stays. Choose what each means: community live (adoption, return to owner), other live (transfer, rescue partner, foster, return to field), non-live (euthanasia, died, lost), still in care, or not a stay (the row is removed). The page guesses common types; check each guess. Every type needs a choice.
2. **Group the intake types.** Give each intake type a group name, up to six groups. Types with the same name are combined, such as all kinds of stray. Tick **Leave out** to drop a type's stays.
3. **Set the periods.** The analysis compares up to four periods of the study window, divided by up to three dates. The page suggests dates at New Year. Choose them before looking at results: at real events where there are any, otherwise at calendar years. Aim for at least 100 outcomes per period, and name each period.
4. **Group the animals.** Pick one of the columns ticked in step 3, such as size or age group, or no comparison of animal groups. Give its values group names, up to six groups, as for intake types. Changing this column later needs no new preparation.
5. **Set the analysis horizon.** The horizon is the longest stay followed, in days. Start at 365. Too low cuts real long stays short; too high lets a few mistaken records dominate. **Plots show days up to** sets how far the plots reach; 58 shows about the first two months in detail.
6. **Choose the reference groups.** The other groups are compared with the reference group. The largest group is usually the right choice. If the ratios in the results come out extreme, or their ranges of uncertainty very wide, choose another large group.

Then click **Run the analysis**. **Stay on this tab until the results appear.** Browsers slow down, and can pause, a tab that is out of sight. When the run ends, the results appear below the button (see "Reading the results"). Any choice can be changed and the analysis run again.

### Step 9: Build the slide deck and its tables

Click **Build the deck**. The page writes a PowerPoint deck of the findings and an Excel workbook of the tables behind the slides, then shows the tables picked under **Choose which tables to show**. The tables call the horizon the stay cap. If building the slides fails or is slow, tick **Tables only** and build again.

### Step 10: Save everything

Click **Download everything** to save one zip file holding every file the page made: the prepared data, the analysis results, and the deck and its workbook. The ShelterDataPrep configuration and the mLOS settings file sit at the top of the zip; keep them to repeat the study later. If a choice changed after the last run, the page warns that the zip holds the earlier run's files; run the analysis again first.

### Step 11 (optional): Send comments to the mLOS team

This step is open from the start, so comments can be sent even after stopping partway. Type comments in the box: what worked, what was confusing, slow, or wrong, and what the page should do. The page shows a summary of how it was used and how the study was set up: counts, dates, choices, and group names, with no results and no animal records. Click **Write the email** to open a new email to the team in the computer's email program. Delete any line not to be shared, then decide whether to send it. If the email program cuts a long message short, use **Copy the summary** and paste it in.

## Reading the results

The results of step 8 open with **Checks on these results**, then the plots. Read the checks first.

**The checks.** Each check is marked as fine, worth attention, or a problem:

- **Still in care at the horizon.** The share of arrivals still in care when the horizon is reached. The mLOS User Guide treats 0.5% as worth attention and 1% as a reason for a second run at a different horizon.
- **Fewer than 100 outcomes in a group.** Curves and ratios for that group are imprecise. Longer periods or merged groups help.
- **Animals possibly missing at the window's start.** For an export cut by intake date, the share of the animals in care that may be missing because they arrived before the export begins.
- **Overlapping stays.** Stays of the same animal that overlap; the shorter of each pair is left out.

**The plots.** The page shows the most useful plots first, each captioned with its file name and title:

- The overall length-of-stay curve and the in-care tenure curve, with summary statistics drawn on the plot.
- Length of stay by period, by intake group, and by animal group.
- The remaining stay, and the mix of outcomes, by days already in care.
- The animals in care by days already in care, by animal group (or by intake group when no animal groups are compared).

**Choose which plots to show** offers every other plot. Each plot has links to download its picture and, where one exists, a CSV file of its numbers.

Terms in the plots and tables:

| Term | Meaning |
| --- | --- |
| LOS | Length of stay: the days from intake to outcome |
| Kaplan-Meier curve | The share of animals still in care after each number of days, counting the animals still in care when the records end |
| Tenure | How long an animal in care on a given day has been there so far |
| Census | The number of animals in care |
| Hazard ratio | How fast a group leaves compared with the reference group. Above 1, it leaves faster, so its stays are shorter; below 1, slower |
| Stay cap | The horizon set in step 8 |

The tenure curve answers a different question from the length-of-stay curve. Long-staying animals are a small share of arrivals but a large share of the animals in the kennels on a given day.

The results also include an Excel workbook of the results, the tables of the data preparation, and a log. Step 9 adds the slide deck and its workbook of tables.

## Limits

mLOSweb runs a subset of mLOS. Compared with the full program, it:

- leaves out the Weibull regression and the confidence bounds of the conditional outcome curves;
- compares at most four periods, six intake groups, and six animal groups, drawn from one column at a time;
- builds the slide deck with its default settings.

For any of these, run the full mLOS on a computer with R. It is archived at Zenodo, [doi:10.5281/zenodo.22083814](https://doi.org/10.5281/zenodo.22083814), and developed on [GitHub](https://github.com/Shelter-Data-Analysis/mLOS). The mLOS settings file the page writes runs there as is. The ShelterDataPrep configuration runs there once its folders point to the computer's own.

The analysis is as good as the export. Wrong column choices, outcome types classified wrongly, or an export missing the animals still in care all move the results. The checks shown with the results catch some of these problems, not all.

To cite results, cite mLOSweb ([doi:10.5281/zenodo.24124646](https://doi.org/10.5281/zenodo.24124646)) with the version in the page's footer, together with mLOS and ShelterDataPrep at the versions the footer reports.
