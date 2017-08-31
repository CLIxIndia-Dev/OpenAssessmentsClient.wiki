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

#### Language
For all the text in a question, we support three languages: English (default), Hindi, and Telugu. Selecting a different language in this menu causes all the language fields for the question to "reset", allowing authors to input translations for each text field. 

**NOTE: Because all the text is reset when the language setting changes, images and media files will also need to be uploaded for each language.**

#### Question Text
All question types have a question stem or prompt that is shown to students, for example "What is the color of the sky?". This field supports basic text formatting and image / audio / video upload.

For Movable Words -- Fill in the Blank questions, you need to make sure that you include `[ _ ]` in the question text, to indicate where the blank should go, otherwise this question will break and the assessment will not render for students. Make sure that no punctuation is next to the `[ _ ]` (or include a space: `[ _ ] .` works, but `[ _ ].` breaks). For example: `The sky is [ _ ] .`.

When uploading images, audio, or video, you should also include all of the metadata fields, like alt-text, descriptions, transcript files, and caption files, so the media is accessible for all your students. Make sure that you **do not** change the language setting in the upload modal (<image here>) -- by default, it should come up as the same language the question language dropdown is set to. Changing that value will mean the data you provide will not save to the right spot in the database, and it will not appear correctly for students.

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

## Other Authored Inputs
### Target Image
The target image is the background upon which the zones and draggables will be placed. You must have one for this question type, and the dimensions must be <= **920x300px** -- and the tool will preserve these, i.e. the image will not be scaled or resized when shown to students. So make sure to upload the image in the final resolution that you want students to see it.

### Draggable Answers
These are the images that students will drag and drop onto the target image. 

### Zones
Zones are the regions on the target image that will accept the draggables. You should make sure that they **do not** overlap, otherwise the server will not be able to guarantee a correct evaluation of the response.

There are two types of zones, snap and drop. For snap zones, the draggable images will automatically snap to the center of each zone when placed inside the zone. For drop zones, the image will stay where it is placed, within the zone.

!!Image of the two types of zone buttons!!

For each type of zone, you can create them by region (drawing freehand) or by uploading an image (the zone will be initially sized to match the image size). For both options, you can resize the zone after it is created, and move it around on the target image.

!!Image of zone creation options!!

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

## Other Authored Inputs
None

## Indicating Correctness
File Upload questions are always "correct", as long as the student submits a file, so there is no need to indicate a specific "correct" answer.

## Providing Feedback
You can provide a feedback string that the student sees after submitting their file.

# Image Sequence
## Description
These questions involve the student placing a set of images into the correct order, typically so the story told by the images makes logical sense. The images are dragged down from a central "cloud" onto an answer bar, and they will snap together.

## Other Authored Inputs
You will need to make sure your images are no more than 100px wide, before uploading them. The tool will **not** scale your images for you. Each image needs to be added, and then collectively they need to be assigned the "correct answer" order.

!!Image of the image cards with order selection dropdown!!

## Indicating Correctness
Once the numbers are in the correct order, you need to click the `Save Option Changes` button. This saves the correct answer on the server.

!! Image of the save options button !!

## Providing Feedback
There are two fields for feedback, one for the correct answer, and another for all incorrect answers.

!! Image of the two feedback fields !!

# Movable Word -- Fill in the Blank
## Description
## Other Authored Inputs
## Indicating Correctness
## Providing Feedback

# Movable Word -- Sandbox
## Description
## Other Authored Inputs
## Indicating Correctness
## Providing Feedback

# Movable Word -- Sentence
## Description
## Other Authored Inputs
## Indicating Correctness
## Providing Feedback

# Multiple Choice -- Multiple Select
## Description
## Other Authored Inputs
## Indicating Correctness
## Providing Feedback

# Multiple Choice
## Description
## Other Authored Inputs
## Indicating Correctness
## Providing Feedback

# Multiple Choice -- Multiple Select & Reflection
## Description
## Other Authored Inputs
## Indicating Correctness
## Providing Feedback

# Multiple Choice -- Reflection
## Description
## Other Authored Inputs
## Indicating Correctness
## Providing Feedback

# Short Answer
## Description
## Other Authored Inputs
## Indicating Correctness
## Providing Feedback
