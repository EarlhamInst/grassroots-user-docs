# Tutorial: Submitting a Field Trial from Start to Finish

This tutorial walks through adding a complete set of field trial data to Grassroots, in the order the system needs it:

1. [Before you start](#before-you-start)
2. [Submit a Programme](#step-1-submit-a-programme)
3. [Submit a Field Trial](#step-2-submit-a-field-trial)
4. [Submit a Location](#step-3-submit-a-location)
5. [Check your Measured Variables](#step-4-check-your-measured-variables)
6. [Submit a Study](#step-5-submit-a-study)
7. [Submit the Plots](#step-6-submit-the-plots)
8. [Check your data](#step-7-check-your-data)

Each level belongs to the one above it: a **Programme** contains **Field Trials**, a Field Trial contains **Studies**, and a Study contains **Plots**. A Study also needs a **Location**. You must create each level before the one below it, because every form asks you to pick its parent from a list.

```
Programme  ──▶  Field Trial  ──▶  Study  ──▶  Plots
                                   ▲
                    Location  ─────┘
```

If something you need already exists, for example your group's Programme, skip that step and pick the existing entry from the list in the next form.

Throughout this tutorial we will use the following example. Replace the names and values with your own.

| Level | Example value |
| --- | --- |
| Programme | *Tutorial Wheat Programme* |
| Field Trial | *Tutorial Nitrogen Trial* |
| Location | *Tutorial Field, Norwich* |
| Study | *Tutorial Nitrogen Trial, Harvest 2026* |
| Plots | 6 plots in 2 rows and 3 columns |

> **Just practising?** These forms write to the live Grassroots system. If you are only trying them out, use names that are clearly marked as tests and let the Grassroots team know, so that the test entries can be removed.

## Before you start

You need:

 * **An ORCID.** All of the submission forms are behind a login and Grassroots uses ORCID to sign you in. If you don't have one, follow the [instructions for getting an ORCID](orcid.md) first; it takes a couple of minutes.
 * **Your plot data in a spreadsheet**, either an Excel or a CSV file, with one row per plot. You can start from the [example spreadsheet](example_plots.csv) used in this tutorial.
 * **The details of the experiment**: the field location, sowing and harvest dates, the plot layout and the phenotypes you measured.

## Step 1: Submit a Programme

A Programme is the top level, usually a funded research programme or a group's overall area of work.

1. Go to the [Submit Programme](https://grassroots.tools/private/service/field_trial-submit_programme) form and sign in with your ORCID if asked.
2. Leave **Load Programme** empty, since you are creating a new one.
3. Fill in the required fields, which are marked with *:
    * **Name**: *Tutorial Wheat Programme*
    * **Principal Investigator Name** and **Principal Investigator Email**: the lead person for the Programme.
4. Optionally add an **Abbreviation**, the **Crop**, an **Objective** and a **Web address**.
5. Click **Submit**.

![The form for submitting a Programme](images/submit_programme.png "Submit Programme")

Every field is described in [Submitting a Programme](submit_programme.md).

## Step 2: Submit a Field Trial

A Field Trial groups together related Studies, for instance the same experiment repeated over several years or sites.

1. Go to the [Submit Field Trial](https://grassroots.tools/private/service/field_trial-submit_trial) form.
2. Leave **Load Field Trial** empty.
3. Fill in:
    * **Name** *: *Tutorial Nitrogen Trial*
    * **Programme** *: choose *Tutorial Wheat Programme*, which you created in Step 1.
    * **Team**: optionally, the team or group running the trial.
4. If other people lead or contribute to the trial, such as a co-Principal Investigator, add them in the people section.
5. Click **Submit**.

<img src="images/8_submit_trial.png" alt="Submit Field Trial" style="width: 100%;">

Every field is described in [Submitting a Trial](submit_trial.md).

## Step 3: Submit a Location

A Location is the field where a Study takes place. Locations can be shared by many Studies, so check the **Location** list in the Study form first: if your field is already there, skip this step.

1. Go to the [Submit Location](https://grassroots.tools/private/service/field_trial-submit_location) form.
2. Enter a **Name** *, for example *Tutorial Field, Norwich*.
3. Enter as much of the address as you know: **Street**, **Town**, **County**, **Country** and **Postal code**. Grassroots works out the GPS coordinates from the address, and the more you give, the more accurate they will be.
4. If you know the exact coordinates, tick **Supply your own GPS coordinates** and enter the **Latitude** and **Longitude** in decimal degrees, and optionally the **Altitude** in metres.
5. Click **Submit**.

Every field is described in [Submitting a Location](submit_location.md).

## Step 4: Check your Measured Variables

Each phenotype column in your plots spreadsheet must be headed with the name of a **Measured Variable** that already exists in Grassroots. Do this check now, before you build your spreadsheet.

1. Go to [Search Measured Phenotype Variables](https://grassroots.tools/service/field_trial-search_measured_variables).
2. Type the phenotype you measured, for example *plant height*.
3. Find the matching row and copy its **Variable Name**. In this tutorial we use `PH_M_cm`, plant height measured in centimetres.

If a phenotype you measured isn't there, it needs adding first. See [Submitting Measured Variables](submit_measured_variables.md), or contact the Grassroots team.

If your experiment applied treatments, such as different levels of nitrogen fertiliser, find them in the same way using [Search Treatments](search_treatments.md) and note their **Treatment Ontology** value. In this tutorial we use `PECO:0007102`, *nitrogen fertilizer exposure*.

## Step 5: Submit a Study

A Study is a single experiment: one sowing of the trial at one Location, in one season.

1. Go to the [Submit Study](https://grassroots.tools/private/service/field_trial-submit_study) form.
2. Leave **Load Study** empty.
3. Fill in the required fields:
    * **Name** *: *Tutorial Nitrogen Trial, Harvest 2026*
    * **Field Trial** *: choose *Tutorial Nitrogen Trial* from Step 2.
    * **Location** *: choose *Tutorial Field, Norwich* from Step 3.
4. Fill in as many of the optional fields as you can, such as **Sowing date**, **Harvest date**, **Crop**, **Description** and **Design**. They make the data much more useful to others later.
5. Under **Default plot data**, set **Number of plot rows** to *2* and **Number of plot columns** to *3*. You can also set the **Plot width** and **Plot length** here, which saves entering them for every plot.
6. If you have treatments, add them under **Treatment Factors**. Put the treatment's name, *PECO:0007102*, in the **Treatment name** box, then add a row for each level used in the experiment:

    | Label | Value |
    | :---: | :---: |
    | N1 | 0-20 mg/L |
    | N2 | 21-50 mg/L |

    The labels, *N1* and *N2*, are what you will type into the plots spreadsheet.

7. Optionally add a **Plots GPS** GeoJSON file with the shapes of the plots, and anyone else who worked on the Study under **Contributors**.
8. Click **Submit**.

![Add Treatment Factors](images/submit_study_treatment_factors.png)

Every field, including the layout and GeoJSON options, is described in [Submitting a Study](submit_study.md).

## Step 6: Submit the Plots

The last step is to upload the plot data.

### Prepare the spreadsheet

Your spreadsheet needs one row per plot. Download the [example spreadsheet](example_plots.csv) to see the layout this tutorial uses:

| Plot ID | Row | Column | Rack | Accession | Replicate | PECO:0007102 | PH_M_cm 2026-07-01 | discard | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 1 | ACC-001 | 1 | N1 | 82 | | |
| 2 | 1 | 2 | 2 | ACC-002 | 1 | N2 | 91 | | |
| 3 | 1 | 3 | 3 | ACC-003 | 1 | N1 | | 1 | Plot flooded |
| 4 | 2 | 1 | 4 | ACC-001 | 2 | N2 | 88 | | |
| 5 | 2 | 2 | 5 | ACC-002 | 2 | N1 | 79 | | |
| 6 | 2 | 3 | 6 | ACC-003 | 2 | N2 | 95 | | |

The columns are:

 * **Plot ID**, **Row** and **Column**: required for every plot. The Plot ID must be unique within the Study.
 * **Rack** and **Accession**: required for every standard plot. The Accession is the name of the seed material; if it is found in the Germplasm Resource Unit its cell turns green, otherwise it turns blue. The values here, *ACC-001* and so on, are placeholders for your own accession names.
 * **Replicate**: optional. The replicate number, or *control* for a control sample.
 * **PECO:0007102**: the treatment, using the labels defined in Step 5.
 * **PH_M_cm 2026-07-01**: the plant heights. The header starts with the Measured Variable name from Step 4, followed by the date the measurements were taken.
 * **discard**: a *1* marks a plot whose data should be ignored, like plot 3 here. Use a **blank** column in the same way to mark plots that don't exist.
 * **Comment**: optional notes about the plot.

You can add a column for each extra phenotype or measurement date. The column headers can also record a date range, a time, corrected values and multiple samples per plot; see [Submitting Plots](submit_plots.md#measured-variables) for the full format.

### Upload it

1. Go to the [Submit Plots](https://grassroots.tools/private/service/field_trial-submit_plots) form.
2. Choose *Tutorial Nitrogen Trial, Harvest 2026* from the study drop-down menu. Any plots that already exist for the Study are loaded into the table.
3. Drag and drop your spreadsheet, as an Excel or CSV file, onto the form. The table fills with the rows that will be submitted.
4. Check the table. Make sure each phenotype and treatment column has been recognised and the accession colours are as you expect.
5. Click **Submit**.

![The plots table ready to submit](images/7_submit_plot_table.png)

If the submission reports errors, the most common causes are:

 * a phenotype column header that doesn't start with an existing Measured Variable name,
 * a missing **Plot ID**, **Row**, **Column**, **Rack** or **Accession** value on a standard plot,
 * two rows with the same row, column and rack values.

Fix the spreadsheet and upload it again. You can resubmit the plots for a Study as many times as you need, for example to add new measurements later in the season.

## Step 7: Check your data

Your Study is now available in the [Field Trial Portal](https://grassroots.tools/fieldtrial/). From there you can:

 * view the Study details and its [plot data](fieldtrials_study_table.md),
 * explore each phenotype on the [interactive heatmap](heatmaps.md),
 * download everything as a [CSV file](download_study_CSV.md) or a [Frictionless Data Package](download_study_fd.md).

New observations and photos can also be added to the Study from the field using the [Grassroots mobile app](../../mobile_app/index.md).

If you have any questions, please contact the Grassroots team.
