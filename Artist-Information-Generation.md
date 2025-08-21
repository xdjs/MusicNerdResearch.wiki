https://github.com/xdjs/MusicNerdResearch/issues/3

Issue: "Given an artist, workshop a prompt that generates information about the artist."

Die-hard fan vs clueless listener: making the prompt valuable for both groups and the people in between

"As someone who just discovered the artist X, what are some things that I should know about them as a person, performer, and musician? Why should I become a fan of them?"

Final Version: "As someone who just discovered the artist X, what are some things that I should know about them as a person, performer, and musician? Given facts that only die-hard fans of X would know, why should I become a fan of them? What qualities should I possess as a X fan? Write in a short, concise paragraph with an excited but professional tone."

Example: https://chatgpt.com/share/e/685c641c-8be0-800e-906e-4593b764b425
![Screenshot 2025-06-26 100116](https://github.com/user-attachments/assets/726e2827-7fb3-437d-807f-e29398fdf1fe)


Current Implementation: As someone who just discovered the artist Artist X, what is the most interesting and intriguing thing about them? Given facts that only die-hard fans of Artist X would know, why should I become a fan of them? What qualities should I possess as a Artist X fan? Write in a short, concise 50 word paragraph. Play into the mood that Artist X conveys.

Example: https://chatgpt.com/c/685c84be-89c0-8000-9281-efa96889854d

Edited Version (not implemented yet): 

As someone who just discovered {artist_name}, write a brief, 100-word-maximum biography paragraph. Describe the genre(s) that their music falls into. If known, describe how they entered music and where they are now. Include interesting general trivia that a moderate fan might know, such as if they have a unique lyrical/writing style or production process. Also explain why someone might relate to their music or find it enjoyable. Avoid sentences that contain excessive descriptions and adjective use that lack actual descriptive substance.  

Here are a few requirements that you MUST adhere to:
- Treat this prompt as an outline, not a bullet list. Respond in a natural way, as if you were a human writing a brief biography paragraph.
- Ensure that you do not write any redundant descriptions or topic points.
- Do not use metaphors.
- The trivia that you include should ideally be something applicable to a majority of their music.
- If you cannot find information on the artist, do not attempt to supplicate your response with fabricated information. Your response does not need to hit the 100-word maximum.






As someone who has just discovered {artist_name}, write a brief, 75-word maximum biography paragraph. Include their date of birth (and death if applicable), as well as where they grew up and their family background. Describe the genre(s) that their music falls into. If known, describe how they entered music and where they are now. Include interesting general trivia that a moderate fan might know, such as if they have a unique lyrical/writing style or production process. Avoid sentences that contain excessive descriptions and adjective use that lack actual descriptive substance.     

Here are a few requirements that you MUST adhere to:

Treat this prompt as an outline, not a bullet list. Respond in a natural way, as if you were a human writing a brief biography paragraph.
Ensure that you do not write any redundant descriptions or topic points.
Do not use metaphors.
The trivia that you include should ideally be something applicable to a majority of their music.
If you cannot find information on the artist, do not attempt to supplicate your response with fabricated information. Your response does not need to hit the 75-word maximum.


