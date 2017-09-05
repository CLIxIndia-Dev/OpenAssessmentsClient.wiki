# Common / Shared Question Fields and Options
Some of the question fields are shared across all or multiple question types, so we will describe them here. Typically how to specify the "correct answer" and how to populate the feedback fields are what differentiate the different types of questions, and will be described later in this document.

## Shared Across All Question Types
### Actions
On the top-right of each question, you'll see three icons:

!!Image of the question action icons!!

These correspond to:
* Preview (screenshot of the preview icon)
* Move (screenshot of the move icon)
* Delete (screenshot of the delete icon)

#### Preview
When clicking the `preview` icon, you will see how the question stem and options would render for the student, though you will not be able to interact with the question. For example, for Movable Words -- Fill in the Blank, the preview will turn the authoring UI:

!!image of fill-in-the-blank authoring view!!

Into this:

!!image of fill-in-the-blank student view!!

Clicking the "Close Preview" button returns you to authoring view.

#### Move
For students, questions will appear in the order that they appear in the assessment authoring page. To change the order of questions, authors need to use this `move` button. Clicking `move` changes the question header and shows three options: Move up, Move down, and Close.

!!Image of the move header!!

Clicking the `move up` arrow will swap the current question with the previous one. Clicking the `move down` arrow will swap the current question with the next one, and clicking `close` will keep the question in the same location and return the user to the normal question header.

#### Delete
This permanently deletes the question from the assessment and the system -- there is **no** way to recover the question. An alert window will appear, confirming that you wish to permanently delete the question.

!!Image of the delete alert window!!

Subsequent questions are moved up in terms of sequence order.

### Input Fields
#### Question Name
This field is used to help identify the question. Currently it is not shown anywhere other than when editing the question, but should be populated with a name that will help you easily identify the question (i.e. `Forces on a  ball rolling down ramp` would be better than `Question 1`). Future iterations of this tool may allow authors to search the question bank, and this name will be helpful in finding the question.

!! Image of the name !!

#### Language
For all the text in a question, we support three languages: English (default), Hindi, and Telugu. Selecting a different language in this menu causes all the language fields for the question to "reset", allowing authors to input translations for each text field. 

**NOTE: Because all the text is reset when the language setting changes, images and media files will also need to be uploaded for each language.**

!! Image of the dropdown !!

#### Question Text
All question types have a question stem or prompt that is shown to students, for example "What is the color of the sky?". This field supports basic text formatting and image / audio / video upload.

For Movable Words -- Fill in the Blank questions, you need to make sure that you include one (and only one) `[ _ ]` in the question text, to indicate where the blank should go, otherwise this question will break and the assessment will not render for students. Make sure that no punctuation is next to the `[ _ ]` (or include a space: `[ _ ] .` works, but `[ _ ].` breaks). For example: `The sky is [ _ ] .`. We currently do **not** support more than one blank space.

!! Image of the question text field !!

## Text Fields and Media
All text fields that use this editor allow you to upload image / audio / video media:

!! Image of WYSIWYG editor !!

This means that for the question text (non-fill-in-the-blank), options (non-fill-in-the-blank), or feedback, you can include media elements.

When uploading images, audio, or video, you should also include all of the metadata fields, like alt-text, descriptions, transcript files, and caption files, so the media is accessible for all your students. Make sure that you **do not** change the language setting at the upload modal (<image here>) -- by default, it should come up as the same language the question language dropdown is set to. Changing that value will mean the data you provide will not save to the right spot in the database, and it will not appear correctly for students.

## Shared Options for Multiple Choice & Reflection Questions
There are a set of three option checkboxes for the multiple choice and reflection questions.

!!Image of the option checkboxes!!

### Maintain Choice Order
When this box is checked, all students see the choice order in the order that they are authored. When this box is unchecked, each student will see the choices in a randomly shuffled order.

### Multiple Answer
This checkbox is a shortcut for changing the question type between Multiple Choice and Multiple Choice -- Multiple Select (or Multiple Choice -- Reflection and Multiple Choice -- Multiple Select & Reflection). The single select question shows radio buttons next to each choice, and students can only select one of the given choices.

!!Image of single-select choices!!

Multiple select questions show check boxes next to each choice, and students can select one or more of the given choices.

!!Image of multi-select choices!!

### Reflection
This checkbox is a shortcut for changing the question type between Multiple Choice and Multiple Choice -- Reflection (or Multiple Choice -- Multiple Select and Multiple Choice -- Multiple Select & Reflection). The non-reflection questions need to have a specific right-answer specified while authoring, and provide both correct feedback and incorrect feedback (for each incorrect choice). All the reflection questions accept any response as a valid / correct response, and only provide a generic feedback on submission.

# Audio Record
## Description
You will use this question when you want students to record their voices and submit a recording. Students can record and playback the audio as many times as they wish before submitting the final recording to the server. There is no way to "recover" previously recorded audio -- each recording over-writes previous recordings.

### Author View
!! Image of audio record tool authoring !!

### Student View
!! Image of audio record tool !!

## Other Authored Inputs
You can set the time-limit for the audio recording, to adjust to the expected length of audio. The default (and maximum allowable) is 240 seconds (4 minutes), and can be as low as 1 second (though this is unrealistic and will not capture any audio).

!!Image of the time limit setting!!

## Indicating Correctness
Audio Record questions are always "correct", as long as the student submits an audio recording, so there is no need to indicate a specific "correct" answer.

## Providing Feedback
You can provide a feedback string that the student sees after submitting their audio recording.

!!Image of the feedback field for ART!!

# Drag and Drop
## Description
Drag and drop allows authors to define a background image, draggable answers, and drop zones. The idea is for students to drag the draggable answers and place them in the correct locations on top of the background image.

### Author View
!! Image of drag and drop authoring !!

### Student View
!! Image of drag and drop !!

## Other Authored Inputs
### Target Image
The target image is the background upon which the zones and draggables will be placed. You must have one for this question type, and the dimensions must be <= **920x300px** -- and the tool will preserve these, i.e. the image will not be scaled or resized when shown to students. So make sure to upload the image in the final resolution that you want students to see it.

!! Image of target image add button !!

!! Image of target image replace button !!

### Draggable Answers
These are the images that students will drag and drop onto the target image. 

!! Image of the draggable answers region !!

### Zones
Zones are the regions on the target image that will accept the draggables. You should make sure that they **do not** overlap, otherwise the server will not be able to guarantee a correct evaluation of the response.

There are two types of zones, snap and drop. For snap zones, the draggable images will automatically snap to the center of each zone when placed inside the zone. For drop zones, the image will stay where it is placed, within the zone.

!!Image of the two types of zone buttons!!

For each type of zone, you can create them by region (drawing freehand) or by uploading an image (the zone will be initially sized to match the image size). For both options, you can resize the zone after it is created, and move it around on the target image.

!!Image of zone creation options!!

For accessibility, you should add a label to each zone that can be read out loud by a screenreader. To do this, click on the zone, and a tooltip should appear with a `label` field. Once you've typed into the `label` field, **make sure you tab out** to save your changes. Clicking elsewhere without tabbing out of the field causes the tooltip to disappear and **not save** your `label` text.

!! Image of zone label tooltip !!

Do delete a zone, click on it, and then the trash can icon on the right of the tooltip.

!! Image of delete zone icon !!

#### Visibility
!!Image of check box!!

A check box is provided to either show or hide the zones for the student. Hiding the zones can make the question more challenging.

!!Image of hidden zones!!

!!Image of shown zones!!

## Indicating Correctness
To indicate correctness, you need to select the matching zone for each droppable. Each zone has a label, like `Zone A` -- these appear in the dropdown list in each draggable. Picking the zone label indicates that the draggable needs to be dropped in that zone to be `correct`. Multiple draggables can be assigned to the same zone, and all the draggables must be in their correct zone for the entire answer to be correct. For draggables that are not part of the correctness calculation, you can leave the dropdown as `Select Answer`. 

!!Image of zones with answers selected!!

## Providing Feedback
The bottom of the authoring view gives you input for the correct feedback and the incorrect feedback. The incorrect feedback will be shown to the student for every incorrect combination submitted as a response.

# File Upload
## Description
This question type is meant to be used mostly with other tools. For example, your students might create a model in Turtle Blocks, which they can submit as their solution to a File Upload question.

### Author View
!! Image of file upload author !!

### Student View
!! Image of file upload !!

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
!! Image of Image Sequence author !!

### Student View
!! Image of Image Sequence !!

## Other Authored Inputs
You will need to make sure your images are no more than 100px wide, before uploading them. The tool will **not** scale your images for you. Each image needs to be added, and then collectively they need to be assigned the "correct answer" order.

!!Image of the image cards with order selection dropdown!!

Note that adding a new option automatically adds the option to the question, but in order to save the image or sequence number, you need to click the `Save Changes` button.

!!! Image of save changes button !!!

You can also delete the image with the `X` icon on the upper-right.

!! Image of the delete icon !!

## Indicating Correctness
Once the numbers are in the correct order, you need to click the `Save Option Changes` button. This saves the correct answer on the server.

!! Image of the save options button !!

## Providing Feedback
There are two fields for feedback, one for the correct answer, and another for all incorrect responses.

!! Image of the two feedback fields !!

# Movable Word -- Fill in the Blank
## Description
In this question type, students are presented with a word cloud and a sentence with a blank space in it (currently we only support one blank space). Students must drag the correct word from the cloud down into the space. They can drag the current word back and replace it with another one, as often as they want, before submitting.

### Author View
!! Image of FITB Author !!

### Student View
!! Image of FITB !!

## Other Authored Inputs
Each word or phrase that you want to appear in the word cloud must be entered as a separate option.

!! Image of an option bar. !!

Each option has several controls inside. The radio button on the left indicates the correct option (more in the next section), and the dropdown menu on the right lets you select a word type for this option.

!! Image of word type selector !!

Each word type shows up as a different color when the question is rendered for the student.

!! Image of the rendered word cloud !!

You can also delete the option with the `X` icon on the right.

!! Image of the delete icon !!

## Indicating Correctness
To indicate which of the word choices is the correct one, you need to select the radio button in that option. Doing so will turn it solid green.

!! Image of a selected option radio button !!

## Providing Feedback
At the bottom of the question, there are two feedback fields. One is for the correct answer, and the other is provided for all incorrect responses.

!! Image of the two feedback fields !!

# Movable Word -- Sandbox
## Description
This version of Movable Word is meant for the students to practice reading the words out loud. As in other versions, the words appear in a word cloud. Students can drag the words down to an answer region, where they will snap together. A recording tool is present to record the students speaking the sentence they formed; each recording overwrites previous recordings. To complete the question, students submit one of their audio recordings.

### Author View
!! Image of MW Sandbox Author !!

### Student View
!! Image of MW Sandbox Student !!

## Other Authored Inputs
Each word or phrase that you want to appear in the word cloud must be entered as a separate option.

!! Image of an option bar. !!

Each option has several controls inside. The dropdown menu on the right lets you select a word type for this option.

!! Image of word type selector !!

Each word type shows up as a different color when the question is rendered for the student.

!! Image of the rendered word cloud !!

You can also delete the option with the `X` icon on the right.

!! Image of the delete icon !!

You can set the time-limit for the audio recording, to adjust to the expected length of audio. The default (and maximum allowable) is 240 seconds (4 minutes), and can be as low as 1 second (though this is unrealistic and will not capture any audio).

!! Image of the time length input !!

## Indicating Correctness
All audio submissions are considered correct, so no special indicator is required.

## Providing Feedback
A single feedback input allows authors to show students a message after submitting their audio recording.

!! Image of the feedback field !!

# Movable Word -- Sentence
## Description
This version of Movable Word is an assessment tool for joining words or symbols, and student responses will be evaluated for correctness. As in other versions, the words appear in a word cloud. Students can drag the words down to an answer region, where they will snap together. Students can unsnap their current answer at any word in the chain, and start over. When they feel like they have constructed the entire word chain correctly, they can submit it.

### Author View
!! Image of MW Sentence Author !!

### Student View
!! Image of MW Sentence Student !!

## Other Authored Inputs
Each word or phrase that you want to appear in the word cloud must be entered as a separate option.

!! Image of an option bar. !!

Each option has several controls inside. On the left is a dropdown menu with a set of numbers, used to indicate correctness (see next section). The dropdown menu on the right lets you select a word type for this option.

!! Image of word type selector !!

Each word type shows up as a different color when the question is rendered for the student.

!! Image of the rendered word cloud !!

You can also delete the option with the `X` icon on the right.

!! Image of the delete icon !!

## Indicating Correctness
Correctness is evaluated as getting the words in the right order -- the order specified by the numbers on the left of each option box. Currently, all options must have a number associated with them, i.e. there can be **no** unused word choices. Leaving an option box at `N/A` means the authoring tool will automatically insert that option into the correct sequence.

Note that adding a new option automatically adds the option to the question, but in order to save the text, word type, or sequence number, you need to click the `Save Changes` button.

!!! Image of save changes button !!!

## Providing Feedback
Two feedback fields at the bottom of the question allow you to enter a correct feedback response, or an incorrect feedback response (shown for all incorrect word combinations).

!! Image of feedback fields !!

# Multiple Choice -- Multiple Select
## Description
This question type presents a set of choices to the student, and they have to select one or more as the correct answer.

### Author View
!! Image of MC MS author !!

### Student View
!! Image of MC MS !!

## Other Authored Inputs
Each choice will appear as a separate option bar.

!! Image of an option bar. !!

Each option has a checkbox on the left, used to indicate correctness (see next section). You can also delete the option with the `X` icon on the right.

!! Image of the delete icon !!

## Indicating Correctness
To indicate which set of choices is correct, you need to check the boxes on the left of each choice:

!! Image of a checked choice !!

Students must select **all** of the same boxes that you check. A subset of the correct choices will be evaluated as **incorrect**, i.e. the checkboxes indicate `AND`, not `OR` (both `a` AND `c` are required to be correct, **not** either `a` OR `c` are correct).

## Providing Feedback
Two feedback fields are provided for you, one for the correct answer feedback, and the other for all incorrect responses.

!! Image of two feedback fields !!

# Multiple Choice
## Description
This question type presents a set of choices to the student, and they have to select one, and only one, as the correct answer.

### Author View
!! Image of MC author !!

### Student View
!! Image of MC !!

## Other Authored Inputs
Each choice will appear as a separate option bar.

!! Image of an option bar. !!

Each option has a radio button on the left, used to indicate correctness (see next section). You can also delete the option with the `X` icon on the right.

!! Image of the delete icon !!

## Indicating Correctness
To indicate which set of choices is correct, you need to check the radio button on the left of the correct choice:

!! Image of a checked choice !!

## Providing Feedback
For these questions, each choice has its own feedback field.

!! Image of the feedback field inside the option bar !!

You can type in individual, per-choice feedback. The feedback associated with the submitted response will be returned and displayed to the student. This means that you can provide choice-specific incorrect feedback, which is unique to this question type.

# Multiple Choice -- Multiple Select & Reflection
## Description
This question type presents a set of choices to the student, and they have to select one or more and submit them with no evaluation of correctness. This is typically used for a survey-type situation, i.e. `What did you learn in  this lesson?`.

### Author View
!! Image of MC MSR author !!

### Student View
!! Image of MC MSR !!

## Other Authored Inputs
Each choice will appear as a separate option bar.

!! Image of an option bar. !!

You can also delete the option with the `X` icon on the right.

!! Image of the delete icon !!

## Indicating Correctness
Since all submissions are acceptable, there is no way to indicate or evaluate correctness.

## Providing Feedback
A single feedback field is at the bottom of the question, which is shown to the student upon submission of their response.

!! Image of feedback field !!

# Multiple Choice -- Reflection
## Description
This question type presents a set of choices to the student, and they have to select one and submit it with no evaluation of correctness. This is typically used for a survey-type situation, i.e. `How easily did you understand this lesson?`.

### Author View
!! Image of MC R author !!

### Student View
!! Image of MC R !!

## Other Authored Inputs
Each choice will appear as a separate option bar.

!! Image of an option bar. !!

You can also delete the option with the `X` icon on the right.

!! Image of the delete icon !!

## Indicating Correctness
Since all submissions are acceptable, there is no way to indicate or evaluate correctness.

## Providing Feedback
A single feedback field is at the bottom of the question, which is shown to the student upon submission of their response.

# Short Answer
## Description
This question type shows a text entry box to the student and accepts text input.

### Author View
!! Image of author view !!

### Student View
!! Image of student view !!

## Other Authored Inputs
You can select the size of the displayed text box (small, medium, or large). While the assessment player does not enforce any text limitations, the box size is supposed to indicate to the student how much to type. For example, a small box will accept a couple of words, while a large box will accept a paragraph. So depending on what you are asking the students to type out, you can select an appropriately sized text entry box.

!! Image of box size selector !!

!! Image of rendered box size in player !! 

## Indicating Correctness
All text entries are accepted, so there is no way to indicate correctness.

## Providing Feedback
A single feedback field is provided at the bottom of the question. This is shown to the student upon submission of their response.

!! Image of feedback field !!