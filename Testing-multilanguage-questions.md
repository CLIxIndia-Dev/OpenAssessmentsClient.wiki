# Introduction
Once you author a multilanguage question, you can also preview it in each language. By default, it will come back as the English language, but this tool (with `qbank`) also supports Hindi and Telugu.

# Accessing the assessment preview
After the assessment is published, you can grab the `Embed Code` by hovering over the row and clicking on the button:

![How to generate the embed code for a published assessment](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/get_embed_code.png)

You can then copy the `iframe` code from the window that appears:

![How to copy the preview iframe link for a published assessment](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/get_iframe_tag.png)

It should look like the following:

```
<iframe src="https://clix-authoring-dev.mit.edu/index.html?unlock_next=ON_CORRECT&bank=assessment.Bank%3A577fcf7cc89cd90cbd5616fa%40ODL.MIT.EDU&assessment_offered_id=assessment.AssessmentOffered%3A5913609cc89cd9707bf08337%40ODL.MIT.EDU#/assessment"/>
```

Grab the part within the `src` attribute:

```
https://clix-authoring-dev.mit.edu/index.html?unlock_next=ON_CORRECT&bank=assessment.Bank%3A577fcf7cc89cd90cbd5616fa%40ODL.MIT.EDU&assessment_offered_id=assessment.AssessmentOffered%3A5913609cc89cd9707bf08337%40ODL.MIT.EDU
```

And paste that into a new browser tab. You'll see the assessment in English.

![English version of moveable word sentence question](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/mw_sentence_en.png)

# Modifying the language
The OEA player supports a `locale` setting that accepts `en`, `hi`, or `te` as parameters (`en` is default). We can modify the URL from above with `&locale=hi` to request the question in Hindi.

```
https://clix-authoring-dev.mit.edu/index.html?unlock_next=ON_CORRECT&bank=assessment.Bank%3A577fcf7cc89cd90cbd5616fa%40ODL.MIT.EDU&assessment_offered_id=assessment.AssessmentOffered%3A5913609cc89cd9707bf08337%40ODL.MIT.EDU&locale=hi#/assessment
```

![Hindi version of moveable word sentence question](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/mw_sentence_hi.png)

Setting `&locale=te` requests the question in Telugu.

```
https://clix-authoring-dev.mit.edu/index.html?unlock_next=ON_CORRECT&bank=assessment.Bank%3A577fcf7cc89cd90cbd5616fa%40ODL.MIT.EDU&assessment_offered_id=assessment.AssessmentOffered%3A5913609cc89cd9707bf08337%40ODL.MIT.EDU&locale=te#/assessment
```

![Telugu version of moveable word sentence question](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/mw_sentence_te.png)

Note that feedbacks are also returned in the requested language, when available.

![Telugu version of moveable word sentence question with feedback](https://raw.githubusercontent.com/wiki/CLIxIndia-Dev/OpenAssessmentsClient/imgs/mw_sentence_te_feedback.png)
