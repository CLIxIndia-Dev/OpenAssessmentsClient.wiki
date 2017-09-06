# Publishing
## What Published Means
A published assessment means...
* It is ready for use by your students.
* You can generate an `iframe` code to put into your gstudio activities, and students can interact with the questions you created.
* You **cannot** edit the assessment.
* You **can** preview the assessment.

## Previewing
To preview a published assessment, you can click on the assessment row or the `preview` icon.

![Published assessment row, in the list view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/publishing/published_assessment_row.png)

![Active published icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/preview_icon_active.png)

Note how there is a navigation bar at the top of the preview, allowing you to return to the list view:

![Assessment preview with navigation bar](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/publishing/assessment_preview.png)

Note that currently, you can only preview the English version of an assessment. If you have authored the assessment questions in another language, it will come up in `gstudio`, but not in the authoring preview. If you did not include English text, then the question text may appear blank, but other fields (like choices) may appear in the other language. This is because the preview tries to pull English text for all fields first, and question text always has a default empty English value.

![Multiple choice question with Hindi choices, but no question text](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/publishing/hindi_choices_preview.png)

## From the Edit Assessment Page
In addition to publishing from the assessment list page, you can also publish an assessment from the edit assessment page, using the green `Publish` button in the upper-right.

![Green publish button in upper-right of screen](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/publishing/publish_button.png)

## From the List View Page
In addition to publishing from the edit assessment page, you can publish an assessment directly from the assessment list page by clicking on the "unpublished" icon in the middle of the row.

![The unpublished icon in the middle of the assessment row toggles the published state](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/icon_in_middle_of_row.png)

# Unpublishing
## What Unpublished Means
An unpublished assessment means...
* You **cannot** preview the assessment.
* You **can** edit the assessment and its questions.
* Any old `iframe` embed codes that you put into a `gstudio` activity are **NO LONGER VALID**, and students **WILL NOT** be able to take the old assessments. You must re-publish the assessment and generate / update the `iframe` codes, if you want students to be able to take the new assessment.

## From the List View Page
From the assessment list page, you can unpublish an assessment by clicking on the "published" icon in the middle of the row.

![The published icon in the middle of the assessment row will toggle the state to unpublished](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/publishing/published_assessment_row.png)
