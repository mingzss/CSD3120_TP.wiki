# Welcome to the User Evaluation Wiki for our CSD3120 Team Project!

Here, we will discuss our user evaluation tools and the results of our user testing and evaluation.

# Questionnaires and Post-Experience Interviews

To garner responses quickly, we let several users from different backgrounds try our project in a real virtual world setting with the Oculus Quest. The questionnaire strives to garner valuable feedback with different aspects of immersion in virtual reality.

However, we also asked a few questions in a short interview once their experience with the application was over, before letting them fill up the previously mentioned questionnaire. This is because we wanted the most genuine feedback without interrupting their experiences. In total, we asked the users 3 different questions, stemming from the same particular aspects that the questionnaire wanted to tackle.

## These aspects include 3 dimensions:
 **- Presence**

 **- Flow**

 **- Cyber-Sickness**

The users rate their experiences based on a set of fixed questions, and with this data, we can determine how well our project fares across each dimension of creating an immersive experience for our users. We selectively chose the questions, that stem mostly from the IPQ, FSS and VRSQ, that best evaluate the project we have created.

We decided to showcase one question from each dimension in this wiki for evaluation here, but the full list of questions can be found in the excel sheet "UserEvaluation.xlsx". [UserEvaluationExcel](../blob/master/UserEvaluation.xlsx)


## The first section of the questionnaire is on Presence.

This section aims to evaluate how real the environment feels to the user and how much they feel like they are truly a part of the created environment.
Below shows 1 of the questions with regard to presence and its results:

### In the computer-generated world I had a sense of "being there".

![image](https://user-images.githubusercontent.com/10241023/229513134-7f87731e-1b4c-4ffd-9a8c-203b7afe6550.png)

For this question, most users agree that they felt the sense of "being there" in the virtual space we have created. This means that in terms of presence, we can say that our web application provides a good sense of realness that ties the users to the virtual environment.

## Post-Interview Question

For presence, the post-interview question we asked the users were:

### What were some features or interactions that were not realistic and broke immersion in the virtual world?

One particular response for this was:

"While the meshes in the environment had a realistic shape, they were also pretty much also completely untextured. This definitely would not occur in the real world and hence it made me feel like I was not really there".

This answer was very valid in our case, as we did not have the time to find free and usable realistic models with textures for our environment and props. However, it gave us a good insight into why they might have rated presence on a lower scale overall.

## Adjustments Made after Evaluation
Following up on the feedback, we definitely could not provide any textured versions of the environmental models that we had. Instead, we double-checked the scale of objects to make sure they look as realistic as possible, for eg. Tray, Beaker. We also made sure that the environment had the correct bounding boxes for physics objects, this made interactables collide with the environment accurately, to provide more realism.


## The second section of the questionnaire is on Flow.

This section aims to evaluate how involved they feel in the virtual world, and how in control and enjoyable their experience in the virtual world is.
Below depicts 1 of the questions with regard to flow and its results:

### I made the correct movements without thinking about trying to do so.

![image](https://user-images.githubusercontent.com/10241023/229517630-8442f07e-139c-46e2-a5f9-f5eb2a9b5971.png)

This question was quite an important one for our application, as we did not really have very detailed tutorials on what they should be doing in the scene, and let users figure out as per in real life. As shown, half of the users agreed that they felt like the movements we had in the application were intuitively understood and there was not much trouble figuring it out. However, there was definitely quite a significant portion of users who disagreed and felt that they had to think before figuring out the movements within the application. This means that several interactions such as spawning molecules or placing them in the beaker might not come across as very intuitive at first glance, and we should give them an easier time picking this knowledge up.

## Post-Interview Question

For flow, the post-interview question we asked the users were:

### What was the most enjoyable about your experiences in the virtual world?

One particular response for this was:

"The most enjoyable experience for me was spawning many molecules and just throwing them around. Sometimes I accidentally threw it into the beaker and it just went in. I did not know that I could do that and I was like 'Woah wait!'".

This answer gave us insight that this user generally loves the physics involved when throwing molecules around, and having that indispensable tray to spawn all the play toy molecules to mess around with. Although it may not have been the goal feature that our team was striving for in the application, we still felt that it contributed significantly for users to forget about the real world and just immerse themselves in the fun aspect of our application.

## Adjustments Made after Evaluation
To follow up on the feedback and questionnaire results, we tried to provide more guidance for users with GUI elements placed on objects of interest and hint at the user on what they could do in the virtual world. For eg. adding a text plane to the research computer to tell them how this feature works.


## The third and final section of the questionnaire is on Cyber-Sickness

This section aims to evaluate how the virtual space we have created physically affects the user's experiences. Ideally, we try to aim for as few cyber-sickness symptoms as we can and check with them about what may be the cause of these issues.
Below shows 1 of the questions with regard to Cyber-Sickness and its results:

### My eyes feel tired and I have difficulty focusing on the tasks at hand.

![image](https://user-images.githubusercontent.com/10241023/229521151-123dde7f-a2b5-4727-88d8-9373114fc61f.png)

This question tackles eye strain in general and how hard it is for users to complete their tasks like grabbing and moving around. The results of this question show that our application mostly does not cause any eye strain nor difficulty in focusing in general. This means our interactions do not cause any negative physical experiences with regard to eye strain or focusing on their tasks.

## Post Interview Question

For cyber-sickness, the post-interview question we asked was:

### Did you feel physically unwell in any particular way, and if so can you describe what you felt?

One particularly interesting response to this was:

"My eyes felt a little tired after teleporting around the room many times, but I think it was just because some places I teleported to were places I was not supposed to go to."
This feedback we gathered was valuable as we realized that users could easily teleport to areas in between meshes and the ground, and it instantly made them feel physically sick most likely due to the sudden change of space. Other than this feedback, most of the negative feedback we managed to gather was were users who mentioned that they were generally not comfortable being in virtual spaces for too long.

## Adjustments Made after Evaluation
One adjustment we had to make was to make sure the teleportation feature only teleported to places that made sense for the users, or basically fixing the locomotion bug that users had pointed out.