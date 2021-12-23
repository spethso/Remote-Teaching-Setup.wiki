# Used Software

We have two settings for remote teaching: (1) asynchronous pre-recorded videos in a learning module for self-study, and (2) live streams via YouTube as an asynchronous part of the lecture exercise for discussions and questions.

We used [Open Broadcast System](https://obsproject.com/) (OBS) for recording our content videos and as streaming software for YouTube. In OBS, we have multiple scenes for specific purposes. Usually, the scene shows the speaker and the content to share, e.g., the slides or the virtual whiteboard. Our slides were created in Microsoft PowerPoint. Furthermore, we used [Vittle](https://apps.apple.com/us/app/vittle-free/id637822848?ign-mpt=uo%3D4) as a virtual whiteboard on our iPad as it offers decent pen support. You can find more details of our OBS setup in the OBS section below.

We used [Adobe Premiere](https://www.adobe.com/products/premiere.html) and [Adobe After Effects](https://www.adobe.com/products/aftereffects.html) to post-processing the pre-recorded videos. While Adobe Premiere and Adobe After Effects are quite powerful, they come with a high hurdle to entry due to their difficulty. Furthermore, the license containing both tools is rather expensive. It is not required to use Adobe's video tools for good results. We also had an excellent experience with Techsmith's [Camtasia](https://www.techsmith.com/video-editor.html) and [Snagit](https://www.techsmith.com/screen-capture.html). With Camtasia, you can easily record and post-process videos. Snagit offers easy and powerful screen capturing.

# Open Broadcast System (OBS)

In OBS, you can create different scenes for your recording. For example, we created scenes for recording Microsoft PowerPoint slides, our virtual whiteboard vittle, an IDE, the browser, etc. In most scenes, we added the speaker with an active chroma key filter to remove the background (i.e. wearing green clothes result in a flying head for Halloween 🎃). In addition, OBS has a studio mode where two scenes are opened simultaneously. The following figure shows an example of two scenes in OBS' studio mode. The right scene is the currently active one, and in the left scene, the speaker can prepare and preview the next scene before switching to it. We use the studio mode for streaming to YouTube.

![OBS in studio mode.](https://github.com/spethso/Remote-Teaching-Setup/blob/main/figures/OBS.png)

We open OBS in its normal mode to reduce distractions for recording videos. An example is depicted in the following figure.

![OBS in normal mode and PowerPoint scene.](https://github.com/spethso/Remote-Teaching-Setup/blob/main/figures/OBS%20PowerPoint.png)