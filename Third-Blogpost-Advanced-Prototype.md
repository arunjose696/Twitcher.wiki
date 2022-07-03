

<center> <h1  align="center">                    Advanced Prototype </h1></center> 
<div align="center"> 
<img   width="50" height="50" src="https://user-images.githubusercontent.com/104304610/167716925-faea6f08-ab3f-4ba2-87f3-109c0548af0c.png" />
</div>


# Introduction
Any milestone is one less than the final one, or at the very least one closer to it. As we inch closer to our final release, Team Twitcher welcomes you back to our blog. By the end of our third blog post, the four of us had come to the realization that spotting birds and following them using an app is no laughing matter.   On a more positive note, a significant portion of our application is ready to be released as an Advanced Prototype. Please read on to learn about the progress we've achieved and the obstacles we've overcome in order to produce the prototype and, for that matter, this blog.


The following sections make up this blog entry:
* Motivation
* Additional Features
* Challenges and Learnings
* Code Review Cycle
* Code Review Status
* Activity Diagram
* Application Screenshots


# Motivation 
The Bird tracking application that was being built with AI capabilities was demonstrated in the initial presentation but a major flaw   could arise as we would scale up the number of users and  number of birds stored. We can explain the flaw with an example of popular American puzzle for kids

<img   align="right" width="80" height="80" src="https://user-images.githubusercontent.com/104304610/173244283-faf09c44-9d1b-4765-a593-fe0a5d870e91.jpeg" />
Some of you among readers might have come across a popular game called where is waldo in your early childhood. Waldo distinctively dressed man, as he sets off on "a world-wide hike". Waldo travels to everyday places – such as the beach, the ski slopes and the zoo. The objective of the game is to find the waldo in a puzzle.
As shown in the images below, finding this man in this crowd would be difficult, but if we have the option of searching his name (Waldo) from the list, we can find him quickly. This was the same problem that our users would face if we did not provide them with the search bar option; they would have to find the name of the bird from the list, just as we would need to find Waldo from the crowd.




![Search Bar](https://user-images.githubusercontent.com/104304610/173244307-1d72d1da-f150-478f-9747-eaaa9a2a440b.jpeg)


We know that when our consumers need to search any bird from their previously searched or watched list of birds, they will have a lot of issues. This circumstance is depicted in the diagram below, which is why we attempted to answer our users' difficulty by providing the ability to search for the names of birds they want to look up again. 


# Additional Features

* A customizable category option for our clients' convenience, allowing them to write the category of their bird according to their preferences and keep information in their diaries.
* A clickable Wiki link has been added to the application, allowing users to get all of the information from Wikipedia about a certain bird by just clicking on the wiki link from the application.
* Wiki link populates the right wiki page for the bird.
* user can search for the name of a bird from his previously searched bird list by going to the application's viewed bird list.

# Challenges and Learnings
 <img   align="right" width="250" height="250" src="https://user-images.githubusercontent.com/40291569/173249257-a1a9b5a2-3b8b-42bb-99d6-c716b78b0357.png" />

The features looked simple in the functionality but we could realize there were a lot of intricate issues on how the code was structured. Implementing a feature to make the wiki link clickable was difficult as by design of the app. As per clients requirement we used a folding cell in the app which would close when clicked but this would create a future conflict with the app and we tried out multiple options but all of them meant we  would need to change the app drastically to make links clickable. And we would need to edit the adapter class of foldable cell to not fold when clicking on certain region


<img  align="left"  width="200" height="200" src="https://user-images.githubusercontent.com/40291569/173249423-48b90aa4-6a14-4160-ab08-e99061581091.png" /> 
We assumed this should have a simpler solution so we kept on looking for options that wouldn't break our app. We could find some of the options that  were simple but sadly most of them did not work.We explored further and could finally  figure  out ways to have separate onclick methods on each item of the listview and have listview redirect and open a browser. Though this was not the perfect way we initially thought of this was well and good to manage the functionality we intended to achieve. Afterall this was a good learning for the team on the process of software development on how design decisions could  complicate the working of the app in multiple levels. The changing requirements which might seem simpler on the outside might turn into something that would be of great pain on implementation.



   
  
  
   

                                                                                                                                                                                     
              
            

# Code Review Cycle
Enforcing coding norms was (and continues to be) a difficult endeavor. As developers, we aim to code in accordance with the guidelines and complete a thorough Self Review before committing. This piece of code is then sent for Peer Review, where one of our peers attempts to review it manually and make suggestions for improvements. After that, a group QA review is conducted prior to the delivery of milestones. This final assessment will assist us in identifying code that does not follow the coding principles as revealed by the Self and Peer Reviews.


<p align="center">
  <img src="https://user-images.githubusercontent.com/104303875/173229931-743576d5-3603-4159-b951-cb20a9678775.png" />
</p>
 # Code Review Status
We are doing our best to follow the criteria, however there are some stumbling blocks that we are confident will be resolved during the course of the project. The following is the current status of code reviews:

![image](https://user-images.githubusercontent.com/104304610/173230890-3b72c12f-24fa-4889-94ef-fb85c8d60db5.png)

# Activity Diagram

![WhatsApp Image 2022-06-12 at 10 52 38 AM](https://user-images.githubusercontent.com/104303875/173250837-c70c26c5-59f9-40a8-bc78-ecf76e998f5a.jpeg)





# Application Screenshots

A few screenshots from our Advanced Prototype are shown below.

![image](https://user-images.githubusercontent.com/104304610/173252385-32dd6d79-0292-46d1-82ef-2c9ac2a27bad.png)
![image](https://user-images.githubusercontent.com/104303875/173247857-195d6132-c835-4e36-9281-c9bdd57fc8cd.png)




In coming weeks, our final application will be launched. Goodbye until next time

**Team - Twitcher**

