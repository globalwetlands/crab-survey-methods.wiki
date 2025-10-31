# Current Objective:

Our current objective is to train a crab vs. no-crab detector. This model will aim to identify whether an image/frame contains any crab(s). All crabs, regardless of species or size, will be annotated under a single class named "crabs". 

# What are annotations, and why do they matter?

## Overview

AI models learn from examples we provide. The accuracy, consistency, and completeness of these examples directly determine how well the model performs.

In other words:

High-quality annotations → High-quality model predictions.

Inconsistent or inaccurate annotations → Confused and unreliable model.
 
Every bounding box you draw helps the model learn what a crab looks like. The clearer and more consistent your annotations, the better the AI will generalize to new images.

## Core Principles of Annotation

Please keep the following principles in mind throughout your work: 

<img width="455" height="199" alt="image" src="https://github.com/user-attachments/assets/dc953150-6bd5-4d37-bad2-1d9a01b9e8d2" />

# Annotation procedures

## General Rules

1. **Label name:** use only one label: **crabs**
2. **Bounding Boxes:** 
    - Enclose the visible area of the crab as tightly as possible.
    - If a crab is partially hidden, estimate its full extent.
3. **Overlapping crabs:**
    - Draw separate boxes for each crab, even if they overlap. 
4. **Unclear cases:**
    - If you're not confident that an object is a crab, leave it unlabelled and make a note for review. 
5. **No multiple labels:** 
    - For the current stage of crab annotation, please do _not_ label species or any other category. 
6. **Image quality:**
    - Skip labelling if the _entire_ image is too blurry, dark, or noisy to confidently identify crabs. 
7. **Questions and support:**
    - If you are unsure about a case, please note the image filename and briefly describe the issue (e.g "possible crab shadow"). We will review these during quality control sessions, or you can send the case to us and we can work together to find a solution. 

## Annotation Workflow

1. **Batch assignment:** You will receive batches of images for annotation.
2. **Initial review:** Your first batch will be reviewed together to ensure consistent interpretation. 
3. **Independent work:** Once consistent, you will proceed independently. 
4. **Quality checks:** Periodic reviews will ensure that annotation quality remains high.
5. **Feedback loop:** If uncertain, mark the image or note your question down for discussion. Feel free to reach out with questions or concerns. 

## Attention to Detail

Each annotation helps the AI "see" crabs the way humans do. Attention to detail ensures that the model:
    - Detects crabs accurately in new environments, lighting, and camera angles.
    - Differentiates between crabs and background textures (e.g rocks, shells, shadows)
    - Builds a reliable foundation for later species-level detection models.

Remember: this is the foundation layer of our entire detection pipeline. Consistency now saves countless hours of rework later.

## Common Mistakes to Avoid:

    - Labelling objects that "look like" crabs but are not.
    - Using boxes that are too large or cut off parts of the crab.
    - Forgetting small or partially visible crabs.
    - Inconsistent handling of partially hidden individuals.
    - Using more than one label (e.g using species names at this stage, when we're only labelling them as "crabs")

## Summary

<img width="361" height="101" alt="image" src="https://github.com/user-attachments/assets/81bf53ec-b5a0-4829-a8da-2c922d9f5a92" />

Consistent and detailed annotation today means a smarter and more reliable AI tomorrow. 

# Frequently Asked Questions (FAQs)

**Q:** I see a blurry image that could be a crab but is not clear in the current image. I checked the following frames and saw that it IS a crab. Do I annotate it as a crab in the current image where it is unclear? 

**A:** Yes, please annotate it as a crab if you have positively identified it as one from the other frames.  

**Q:** There are some frames where I cannot see a crab at first glance – it is only obvious when I zoom into the photo (see image below). Should I still annotate it?

<img width="140" height="150" alt="Picture1" src="https://github.com/user-attachments/assets/295ccb1b-3176-4626-893f-b75f948bbf9d" />

**A:** Yes! As long as you can confirm that it is a crab (via zoom or adjusting the photo settings), please annotate it as one.  

**Q:** There is a crab that is in its burrow but still visible. Should I annotate it? 

**A:** Yes, please annotate all visible crabs, including those that are partially visible (e.g claws, carapace, body) in their burrows. The only exception to this would be if you can only see its legs – in that case, do not annotate it.

**Q:** I’m looking at a frame that doesn’t seem to have any crabs! What do I do?

**A:** This is completely normal and is still important data. If you are sure that there are no crabs visible in that frame, please mark it as “null” (hotkey N). This will tell Roboflow (and us) that you have looked at the frame and found that there is nothing to annotate. 



