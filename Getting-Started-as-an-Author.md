# Finding Assessments
## Folders vs. Assessments
Assessments are organized in catalogs, much like how on your computer, files are organized in folders. The catalogs are indicated by the following icon: ![catalog folder icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/md_folder.svg?sanitize=true).

The assessments have a different icon: ![assessment document icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/md_description.svg?sanitize=true)

You can navigate into / out of the catalogs to place your assessment in a place you can remember. Currently, the folders are organized by `Subject -> Sub-subject (optional) -> Unit -> Lesson`, like `English -> Basic English -> Unit X -> Lesson Y`. 

![Root catalog view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/root_catalog_view.png)

**NOTE: currently there is no way for you to create new catalogs.**

## Breadcrumbs
To navigate back up the catalog structure, you can use your browser's `Back` button, or the breadcrumbs in the navigation bar.

![Breadcrumbs navigational aid, showing the home and English folders](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/breadcrumbs.png)

# Creating a new Assessment
## "New" button
To create a new assessment, first navigate to the desired catalog in the UI.

**NOTE: You cannot create assessments in the first, root catalog. You must always navigate to a specific catalog to create an assessment.**

Then, click the `New` button on the upper-right of the screen.

![Button to create a new assessment](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/new_assessment_button.png)

## Title
Enter a title for your assessment. You can edit this later, but it is what will show up in the list-view screen, so make sure that the title is specific to the content (i.e. `Quiz 1 on animal types` would be better than `My assessment`). Note that all instructors will see the same list of assessments.

![Input field for setting the assessment title](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/assessment_title_input_field.png)

Click the `Next` button to create the assessment and start adding questions.

![Next button to create the assessment](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/save_assessmnet_button.png)

## Questions (link to new page)
Once created, you can add new questions to your assessment via the `Add Question` button at the bottom of the screen:

![Assessment editing view, with one question already added](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/new_assessment.png)

**NOTE: the first question is automatically added for you.**

For detailed information about the options for each question type, please see [this other page about authoring question types](#).

## Assessment Options
Once created, each assessment activity has two options that you can set, `N of M` and `Unlock Previous`. They show up below the title field, and are described in more detail below.

![N of M and unlock previous selectors](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/assessment_options_selectors.png)

### N of M
`N of M` controls how many questions the students must answer correctly for the given assessment.

![N of M select dropdown](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/n_of_m_dropdown.png)

By default, students must answer all questions correctly. If you set `N of M` to any number other than all the questions, students will be able to click on the `Next` and `Previous` buttons to select which questions they will answer.

![Next button appears on the bottom-right of the player](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/next_button.png)

![Previous button appears on the bottom-left of the player](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/previous_button.png)

For students, they will see an `N of M` heading that indicates how many questions they need to answer correctly, and how many they have already completed.

![N of M header that indicates how many more questions a student has to answer (i.e. Answer 1 of 2 more)](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/n_of_m_header.png)

### Unlock Previous
`Unlock Previous` allows the author to show the `Previous` button to students, whether `always` or `never`.

![Unlock previous select drop down](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/unlock_previous_dropdown.png)

By default it is set to `never`, which means that for non-`N of M` questions, the students must answer each question correctly, in sequence. When this setting is set to `always`, students can skip around the assessment and answer the questions in any order.

![Next button appears on the bottom-right of the player](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/next_button.png)

![Previous button appears on the bottom-left of the player](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/previous_button.png)

# Assessment Actions
From the list of assessments and catalogs, you can perform four actions on each assessment. By default, clicking on the assessment row itself causes the page to load either the 1) Edit Assessment page (if the assessment is unpublished), or the 2) Preview Assessment page (if the assessment is published).

The row itself contains the assessment title -- this is why it's important to give each assessment a meaningful name. Once you identify your assessment, you'll see that there is an icon in the middle of the row.

![Icon in middle of an assessment row, which is always visible and indicates the published state of the assessment](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/icon_in_middle_of_row.png)

This indicates the published / unpublished state of the assessment, which will be described in detail in the next section. When the icon appears as a cloud with a green checkmark in it, that means the assessment has already been published, so clicking on the row will take you to the assessment preview.

![Published assessment icon is a cloud with a checkmark in it](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/md_cloud_done.svg?sanitize=true)

If the image is a gray cloud with an up arrow in it, then the assessment is unpublished, and clicking on the row takes you to the edit assessment page.

![Unpublished assessment icon is a cloud with an up arrow in it](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/md_cloud_upload.svg?sanitize=true)

When you hover over the row, you can see three or four more icons appear on the right (depending on the published state of the assessment. These additional icons give you access to more assessment functionality.

For unpublished assessments, there are three additional icons:
![On hover of an unpublished assessment, you see three icons: edit, preview, and delete](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/unpublished_assessment_row_hover.png)

For published assessments, there are four additional icons:
![On hover of a published assessment, you see four icons: embed code, edit, preview, and delete](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/published_assessment_row_hover.png)

## Publish / Unpublish (link to new page)
More details about publishing / unpublishing and the implications are provided on [this other page about the publish / unpublish process](#).

While this icon is used to indicate the published / unpublished state of the assessment, it is also a toggle button you can use to change the published state. If the assessment is currently published, clicking on the icon will convert the assessment to an unpublished state, meaning that you can edit the assessment. If the assessment is currently unpublished, you can publish it by clicking on the icon, which means that you can then preview the assessment / generate an embed code for your students.

## Edit
The edit icon is only enabled (a bright color) when the assessment is unpublished. Clicking on it lets you edit the assessment and its questions.

![Active edit icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/edit_icon_active.png)

When the assessment is published, the edit icon will be disabled / grayed out. Clicking on it takes you to the assessment preview.

![Disabled edit icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/edit_icon_disabled.png)

## Preview
The preview icon is only enabled (a bright color) when the assessment is published. Clicking on it lets you preview the assessment and interact with its questions.

![Active preview icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/preview_icon_active.png)

When the assessment is unpublished, the preview icon will be disabled / grayed out. Clicking on it takes you to the assessment editor.

![Disabled preview icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/preview_icon_disabled.png)

## Delete
Deleting an assessment is permanent -- so you will get an alert confirming that you want to delete the assessment, when you click this button. 

![Delete assessment icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/delete_icon.png)

![Delete assessment alert confirming the action](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/delete_assessment_alert.png)

Currently, deleting an assessment does not delete its questions; however, since there is no "search and add existing questions" interface, you cannot find old questions and re-use them. So, deleting an assessment effectively removes the questions from your access.

## Generate embed code
![Embed code button that generates the iframe code you need for gstudio](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/embed_code_icon.png)

This action allows you to generate an `iframe` embed code that you copy / paste and put into your `gstudio` activity. The `iframe` code appears where the button was:

![iframe code input field with copy button](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/getting_started/embed_code_field.png)

You can copy this code by clicking the `copy` icon, or manually via the keyboard shortcut `control-c`. Once you paste it (`control-v`) in `gstudio`, students will then be able to take the assessment in `gstudio`.