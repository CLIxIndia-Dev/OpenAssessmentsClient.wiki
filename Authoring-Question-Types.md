# Common / Shared Question Fields and Options
Some of the question fields are shared across all or multiple question types, so we will describe them here. Typically how to specify the "correct answer" and how to populate the feedback fields are what differentiate the different types of questions, and will be described later in this document.

## Shared Across All Question Types
### Actions
On the top-right of each question, you'll see three icons for preview, move, and delete:

![Question icons: preview, move, and delete](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/question_action_icons.png)

#### Preview
![preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/md_visibility.svg?sanitize=true)

When clicking the `preview` icon, you will see how the question stem and options would render for the student, though you will not be able to interact with the question. For example, for Movable Words -- Fill in the Blank, the preview will turn the authoring UI:

![Fill-in-the-blank authoring form](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/fitb.png)

Into this:

![Fill-in-the-blank preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/fitb.png)

Clicking the "Close Preview" button returns you to authoring view.

#### Move
![move](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/md_swap_vert.svg?sanitize=true)

For students, questions will appear in the order that they appear in the assessment authoring page. To change the order of questions, authors need to use this `move` button. Clicking `move` changes the question header and shows three options: Move up, Move down, and Close.

![Updated move header for changing question order](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/move_question_header.png)

Clicking the `move up` arrow will swap the current question with the previous one. Clicking the `move down` arrow will swap the current question with the next one, and clicking `close` will keep the question in the same location and return the user to the normal question header.

#### Delete
![delete](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/md_delete.svg?sanitize=true)

This permanently deletes the question from the assessment and the system -- there is **no** way to recover the question. An alert window will appear, confirming that you wish to permanently delete the question.

![Alert window for deleting a question from an assessment](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/delete_question_alert.png)

Subsequent questions are moved up in terms of sequence order.

### Input Fields
#### Question Name
This field is used to help identify the question. Currently it is not shown anywhere other than when editing the question, but should be populated with a name that will help you easily identify the question (i.e. `Forces on a  ball rolling down ramp` would be better than `Question 1`). Future iterations of this tool may allow authors to search the question bank, and this name will be helpful in finding the question.

![Question title input field](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/question_title_field.png)

#### Language
For all the text in a question, we support three languages: English (default), Hindi, and Telugu. Selecting a different language in this menu causes all the language fields for the question to "reset", allowing authors to input translations for each text field. 

**NOTE: Because all the text is reset when the language setting changes, images and media files will also need to be uploaded for each language.**

![Question language select menu](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/question_language_select.png)

#### Question Text
All question types have a question stem or prompt that is shown to students, for example "What is the color of the sky?". This field supports basic text formatting and image / audio / video upload.

For Movable Words -- Fill in the Blank questions, you need to make sure that you include one (and only one) `[ _ ]` in the question text, to indicate where the blank should go, otherwise this question will break and the assessment will not render for students. Make sure that no punctuation is next to the `[ _ ]` (or include a space: `[ _ ] .` works, but `[ _ ].` breaks). For example: `The sky is [ _ ] .`. We currently do **not** support more than one blank space.

![Fill-in-the-blank question text input field](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/question_text_field.png)

## Text Fields and Media
All text fields that use this editor allow you to upload image / audio / video media:

![Rich-text editor activated, around a text input field](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/wysiwyg_editor.png)

This means that for the question text (non-fill-in-the-blank), options (non-fill-in-the-blank), or feedback, you can include media elements.

![Three media upload buttons, in the rich-text editor](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/wysiwyg_editor_upload_media.png)

A modal will appear, allowing you to select from an existing media asset of the same type, or uploading a new one.

![New image modal. Top-half lets you select from existing content, bottom half lets you upload a new image.](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/upload_image_modal.png)

When uploading images, audio, or video, you should also include all of the metadata fields, like alt-text, descriptions, transcript files, and caption files, so the media is accessible for all your students.

![Upload image modal, metadata fields.](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/upload_image_metadata.png)

Make sure that you **do not** change the language setting at the upload modal -- by default, it should come up as the same language the question language dropdown is set to. Changing that value will mean the data you provide will not save to the right spot in the database, and it will not appear correctly for students.

![Upload image modal, language select dropdown.](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/upload_image_modal_language_selector.png)

## Shared Options for Multiple Choice & Reflection Questions
There are a set of three option checkboxes for the multiple choice and reflection questions.

![Three checkboxes for multiple choice type questions](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/mc_option_checkboxes.png)

### Maintain Choice Order
When this box is checked, all students see the choice order in the order that they are authored. When this box is unchecked, each student will see the choices in a randomly shuffled order.

### Multiple Answer
This checkbox is a shortcut for changing the question type between Multiple Choice and Multiple Choice -- Multiple Select (or Multiple Choice -- Reflection and Multiple Choice -- Multiple Select & Reflection). The single select question shows radio buttons next to each choice, and students can only select one of the given choices.

![Single select choices will render as radio buttons](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/single_select_radio_buttons.png)

Multiple select questions show check boxes next to each choice, and students can select one or more of the given choices.

![Multiple select options will render as checkboxes](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/multi_select_options.png)

### Reflection
This checkbox is a shortcut for changing the question type between Multiple Choice and Multiple Choice -- Reflection (or Multiple Choice -- Multiple Select and Multiple Choice -- Multiple Select & Reflection). The non-reflection questions need to have a specific right-answer specified while authoring, and provide both correct feedback and incorrect feedback (for each incorrect choice). All the reflection questions accept any response as a valid / correct response, and only provide a generic feedback on submission.

# Audio Record
## Description
You will use this question when you want students to record their voices and submit a recording. Students can record and playback the audio as many times as they wish before submitting the final recording to the server. There is no way to "recover" previously recorded audio -- each recording over-writes previous recordings.

### Author View
![Audio record tool authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/art.png)

### Student View
![Audio record tool preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/art.png)

## Other Authored Inputs
You can set the time-limit for the audio recording, to adjust to the expected length of audio. The default (and maximum allowable) is 240 seconds (4 minutes), and can be as low as 1 second (though this is unrealistic and will not capture any audio).

![Audio record tool, input field for setting the maximum audio recording time](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/art_time_limit.png)

## Indicating Correctness
Audio Record questions are always "correct", as long as the student submits an audio recording, so there is no need to indicate a specific "correct" answer.

## Providing Feedback
You can provide a feedback string that the student sees after submitting their audio recording.

![Audio record tool, input field for submission feedback](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/art_feedback.png)

# Drag and Drop
## Description
Drag and drop allows authors to define a background image, draggable answers, and drop zones. The idea is for students to drag the draggable answers and place them in the correct locations on top of the background image.

### Author View
![Drag and drop authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop.png)

### Student View
![Drag and drop preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/drag_and_drop.png)

## Other Authored Inputs
### Target Image
The target image is the background upon which the zones and draggables will be placed. You must have one for this question type, and the dimensions must be <= **920x300px** -- and the tool will preserve these, i.e. the image will not be scaled or resized when shown to students. So make sure to upload the image in the final resolution that you want students to see it.

![Drag and drop, add new target image](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_add_image.png)

![Drag and drop, replace existing target image](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_replace_image.png)

### Draggable Answers
These are the images that students will drag and drop onto the target image. 

![Drag and drop, draggable answers area](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_draggables.png)

### Zones
Zones are the regions on the target image that will accept the draggables. You should make sure that they **do not** overlap, otherwise the server will not be able to guarantee a correct evaluation of the response.

There are two types of zones, snap and drop. For snap zones, the draggable images will automatically snap to the center of each zone when placed inside the zone. For drop zones, the image will stay where it is placed, within the zone.

![Drag and drop, two buttons that create two different types of zones](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_zone_buttons.png)

For each type of zone, you can create them by region (drawing freehand) or by uploading an image (the zone will be initially sized to match the image size). For both options, you can resize the zone after it is created, and move it around on the target image.

![Drag and drop, drop-down menu to create a snap zone by region or image](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_zone_dropdown.png)

For accessibility, you should add a label to each zone that can be read out loud by a screenreader. To do this, click on the zone, and a tooltip should appear with a `label` field. Once you've typed into the `label` field, **make sure you tab out** to save your changes. Clicking elsewhere without tabbing out of the field causes the tooltip to disappear and **not save** your `label` text.

![Drag and drop, the label input field appears in a tooltip when you click on a zone](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_zone_label.png)

Do delete a zone, click on it, and then the trash can icon on the right of the tooltip.

![Drag and drop, the delete zone button appears in a tooltip when you click on a zone](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_zone_delete.png)

#### Visibility
![Drag and drop, zone visibility checkbox](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_show_zones.png)

A check box is provided to either show or hide the zones for the student. Hiding the zones can make the question more challenging.

![Drag and drop, with zones visible](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/drag_and_drop_zones_visible.png)

![Drag and drop, with zones hidden](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/drag_and_drop_zones_hidden.png)

## Indicating Correctness
To indicate correctness, you need to select the matching zone for each droppable. Each zone has a label, like `Zone A` -- these appear in the dropdown list in each draggable. Picking the zone label indicates that the draggable needs to be dropped in that zone to be `correct`. Multiple draggables can be assigned to the same zone, and all the draggables must be in their correct zone for the entire answer to be correct. For draggables that are not part of the correctness calculation, you can leave the dropdown as `Select Answer`. 

![Drag and drop, zone dropdown for draggable answers](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_answer_selector.png)

## Providing Feedback
The bottom of the authoring view gives you input for the correct feedback and the incorrect feedback. The incorrect feedback will be shown to the student for every incorrect combination submitted as a response.

![Drag and drop feedback fields](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/drag_and_drop_feedback.png)

# File Upload
## Description
This question type is meant to be used mostly with other tools. For example, your students might create a model in Turtle Blocks, which they can submit as their solution to a File Upload question.

### Author View
![File upload authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/file_upload.png)

### Student View
![File upload preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/file_upload.png)

## Other Authored Inputs
None

## Indicating Correctness
File Upload questions are always "correct", as long as the student submits a file, so there is no need to indicate a specific "correct" answer.

## Providing Feedback
You can provide a feedback string that the student sees after submitting their file.

# Image Sequence
## Description
These questions involve the student placing a set of images into the correct order, typically so the story told by the images makes logical sense. The images are dragged down from a central "cloud" onto an answer bar, and they will snap together.

### Author View
![Image sequence authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/image_sequence.png)

### Student View
![Image sequence preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/image_sequence.png)

## Other Authored Inputs
You will need to make sure your images are no more than 100px wide, before uploading them. The tool will **not** scale your images for you. Each image needs to be added, and then collectively they need to be assigned the "correct answer" order.

![Image sequence, image option order dropdown](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/image_sequence_order_dropdown.png)

Note that adding a new option automatically adds the option to the question, but in order to save the image or sequence number, you need to click the `Save Changes` button.

![Image sequence, save changes button for image options](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/image_sequence_save_changes_button.png)

You can also delete the image with the `X` icon on the upper-right.

![Image sequence, delete option button](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/image_sequence_delete_x.png)

## Indicating Correctness
Once the numbers are in the correct order, you need to click the `Save Option Changes` button. This saves the correct answer on the server.

![Image sequence, save changes button for image options](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/image_sequence_save_changes_button.png)

## Providing Feedback
There are two fields for feedback, one for the correct answer, and another for all incorrect responses.

![Image sequence, feedback fields](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/image_sequence_feedback.png)

# Movable Word -- Fill in the Blank
## Description
In this question type, students are presented with a word cloud and a sentence with a blank space in it (currently we only support one blank space). Students must drag the correct word from the cloud down into the space. They can drag the current word back and replace it with another one, as often as they want, before submitting.

### Author View
![Fill-in-the-blank authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/fitb.png)

### Student View
![Fill-in-the-blank preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/fitb.png)

## Other Authored Inputs
Each word or phrase that you want to appear in the word cloud must be entered as a separate option.

![Fill-in-the-blank option bar](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/fitb_option_bar.png)

Each option has several controls inside. The radio button on the left indicates the correct option (more in the next section), and the dropdown menu on the right lets you select a word type for this option.

![Fill-in-the-blank option word type selector](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/fitb_word_type_selector.png)

Each word type shows up as a different color when the question is rendered for the student.

![Fill-in-the-blank word cloud](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/fitb_word_cloud.png)

You can also delete the option with the `X` icon on the right.

![Fill-in-the-blank delete option icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/fitb_delete_option.png)

## Indicating Correctness
To indicate which of the word choices is the correct one, you need to select the radio button in that option. Doing so will turn it solid green.

![Fill-in-the-blank green, filled radio button that indicates the correct option](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/fitb_correct_selection.png)

## Providing Feedback
At the bottom of the question, there are two feedback fields. One is for the correct answer, and the other is provided for all incorrect responses.

![Fill-in-the-blank feedback fields](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/fitb_feedback.png)

# Movable Word -- Sandbox
## Description
This version of Movable Word is meant for the students to practice reading the words out loud. As in other versions, the words appear in a word cloud. Students can drag the words down to an answer region, where they will snap together. A recording tool is present to record the students speaking the sentence they formed; each recording overwrites previous recordings. To complete the question, students submit one of their audio recordings.

### Author View
![Movable words sandbox, authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sandbox.png)

### Student View
![Movable words sandbox, preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/mw_sandbox.png)

## Other Authored Inputs
Each word or phrase that you want to appear in the word cloud must be entered as a separate option.

![Movable words sandbox, option bar](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sandbox_option_bar.png)

Each option has several controls inside. The dropdown menu on the right lets you select a word type for this option.

![Movable words sandbox, option word type selector](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sandbox_word_type_selector.png)

Each word type shows up as a different color when the question is rendered for the student.

![Movable words sandbox, word cloud](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/mw_sandbox_word_cloud.png)

You can also delete the option with the `X` icon on the right.

![Movable words sandbox, delete option button](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sandbox_delete_option.png)

You can set the time-limit for the audio recording, to adjust to the expected length of audio. The default (and maximum allowable) is 240 seconds (4 minutes), and can be as low as 1 second (though this is unrealistic and will not capture any audio).

![Movable words sandbox, input field for setting the audio record time limit](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sandbox_time_limit.png)

## Indicating Correctness
All audio submissions are considered correct, so no special indicator is required.

## Providing Feedback
A single feedback input allows authors to show students a message after submitting their audio recording.

![Movable words sandbox, feedback field](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sandbox_feedback.png)

# Movable Word -- Sentence
## Description
This version of Movable Word is an assessment tool for joining words or symbols, and student responses will be evaluated for correctness. As in other versions, the words appear in a word cloud. Students can drag the words down to an answer region, where they will snap together. Students can unsnap their current answer at any word in the chain, and start over. When they feel like they have constructed the entire word chain correctly, they can submit it.

### Author View

![Movable words sentence authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sentence.png)

### Student View

![Movable words sentence preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/mw_sentence.png)

## Other Authored Inputs
Each word or phrase that you want to appear in the word cloud must be entered as a separate option.


![Movable words sentence, option bar](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sentence_option_bar.png)

Each option has several controls inside. On the left is a dropdown menu with a set of numbers, used to indicate correctness (see next section). The dropdown menu on the right lets you select a word type for this option.

![Movable words sentence, option word type selector](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sentence_word_type_selector.png)

Each word type shows up as a different color when the question is rendered for the student.

![Movable words sentence, word cloud](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/mw_sentence_word_cloud.png)

You can also delete the option with the `X` icon on the right.

![Movable words sentence, delete word option button](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sentence_delete_option.png)

## Indicating Correctness
Correctness is evaluated as getting the words in the right order -- the order specified by the numbers on the left of each option box. Currently, all options must have a number associated with them, i.e. there can be **no** unused word choices. Leaving an option box at `N/A` means the authoring tool will automatically insert that option into the correct sequence.

Note that adding a new option automatically adds the option to the question, but in order to save the text, word type, or sequence number, you need to click the `Save Changes` button.

![Movable words sentence, button for saving option changes](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sentence_save_changes_button.png)

## Providing Feedback
Two feedback fields at the bottom of the question allow you to enter a correct feedback response, or an incorrect feedback response (shown for all incorrect word combinations).

![Movable words sentence, feedback input fields](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mw_sentence_feedback_fields.png)

# Multiple Choice -- Multiple Select
## Description
This question type presents a set of choices to the student, and they have to select one or more as the correct answer.

### Author View
![Authoring view of a multiple-select, multiple-choice question](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_ms.png)

### Student View
![Preview of a multiple-select, multiple-choice question](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/mc_ms.png)

## Other Authored Inputs
Each choice will appear as a separate option bar.

![Multiple-select, multiple-choice question option bar](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_ms_option_bar.png)

Each option has a checkbox on the left, used to indicate correctness (see next section). You can also delete the option with the `X` icon on the right.

![Multiple-select, multiple-choice question delete option icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_ms_delete_option.png)

## Indicating Correctness
To indicate which set of choices is correct, you need to check the boxes on the left of each choice:

![Multiple-select, multiple-choice question's correct options render with a green, checked box on the left](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_ms_correct_choice.png)

Students must select **all** of the same boxes that you check. A subset of the correct choices will be evaluated as **incorrect**, i.e. the checkboxes indicate `AND`, not `OR` (both `a` AND `c` are required to be correct, **not** either `a` OR `c` are correct).

## Providing Feedback
Two feedback fields are provided for you, one for the correct answer feedback, and the other for all incorrect responses.

![Multiple-select, multiple-choice question feedback input fields](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_ms_feedback_fields.png)

# Multiple Choice
## Description
This question type presents a set of choices to the student, and they have to select one, and only one, as the correct answer.

### Author View
![Single-select, multiple-choice question authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc.png)

### Student View
![Single-select, multiple-choice question preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/mc.png)

## Other Authored Inputs
Each choice will appear as a separate option bar.

![Single-select, multiple-choice question option view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_option_bar.png)

Each option has a radio button on the left, used to indicate correctness (see next section). You can also delete the option with the `X` icon on the right.

![Single-select, multiple-choice question delete option icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_delete_option.png)

## Indicating Correctness
To indicate which set of choices is correct, you need to check the radio button on the left of the correct choice:

![Single-select, multiple-choice question shows the correct option with a green, filled-in radio button](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_correct_option.png)

## Providing Feedback
For these questions, each choice has its own feedback field.

![Single-select, multiple-choice question feedback fields within each option bar](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_feedback_field.png)

You can type in individual, per-choice feedback. The feedback associated with the submitted response will be returned and displayed to the student. This means that you can provide choice-specific incorrect feedback, which is unique to this question type.

# Multiple Choice -- Multiple Select & Reflection
## Description
This question type presents a set of choices to the student, and they have to select one or more and submit them with no evaluation of correctness. This is typically used for a survey-type situation, i.e. `What did you learn in  this lesson?`.

### Author View
![Multiple-select, multiple-choice reflection question authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_msr.png)

### Student View
![Multiple-select, multiple-choice reflection question preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/mc_msr.png)

## Other Authored Inputs
Each choice will appear as a separate option bar.

![Multiple-select, multiple-choice reflection question option bar](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_msr_option_bar.png)

You can also delete the option with the `X` icon on the right.

![Multiple-select, multiple-choice reflection question delete option icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_msr_delete_option.png)

## Indicating Correctness
Since all submissions are acceptable, there is no way to indicate or evaluate correctness.

## Providing Feedback
A single feedback field is at the bottom of the question, which is shown to the student upon submission of their response.

![Multiple-select, multiple-choice reflection question feedback field](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_msr_feedback_field.png)

# Multiple Choice -- Reflection
## Description
This question type presents a set of choices to the student, and they have to select one and submit it with no evaluation of correctness. This is typically used for a survey-type situation, i.e. `How easily did you understand this lesson?`.

### Author View
![Single-select, multiple-choice reflection question authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_r.png)

### Student View
![Single-select, multiple-choice reflection question preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/mc_r.png)

## Other Authored Inputs
Each choice will appear as a separate option bar.

![Single-select, multiple-choice reflection question option bar](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_r_option_bar.png)

You can also delete the option with the `X` icon on the right.

![Single-select, multiple-choice reflection question delete option icon](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_r_delete_option.png)

## Indicating Correctness
Since all submissions are acceptable, there is no way to indicate or evaluate correctness.

## Providing Feedback
A single feedback field is at the bottom of the question, which is shown to the student upon submission of their response.

![Single-select, multiple-choice reflection question feedback input field](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/mc_r_feedback_field.png)

# Short Answer
## Description
This question type shows a text entry box to the student and accepts text input.

### Author View
![Short answer text response, authoring view](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/short_answer.png)

### Student View
![Short answer text response, preview](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/student_previews/short_answer.png)

## Other Authored Inputs
You can select the size of the displayed text box (small, medium, or large). While the assessment player does not enforce any text limitations, the box size is supposed to indicate to the student how much to type. For example, a small box will accept a couple of words, while a large box will accept a paragraph. So depending on what you are asking the students to type out, you can select an appropriately sized text entry box.

![Short answer text response, response box selector](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/short_answer_box_selector.png)

## Indicating Correctness
All text entries are accepted, so there is no way to indicate correctness.

## Providing Feedback
A single feedback field is provided at the bottom of the question. This is shown to the student upon submission of their response.

![Short answer text response, feedback input field](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/authoring_views/short_answer_feedback_field.png)