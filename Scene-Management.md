# Scene management
The architecture of my game sees a main scene called MainScene, loaded at startup, which contains all the components that need to stay alive during the entire game lifecycle, like a GameObject called GameManager.

GameManager is responsible to orchestrate all the interaction of different scenes, like menus and game levels.
The GameManager receives events from the menus, like user selection, and takes the appropriate actions, like starting a level or quitting.

***Insert here image 'GameManager statemachine.png'***

The first issue I found trying to realize this architecture was that exchanging messages and information among scenes is not at all straightforward.
I spent quite some time googling for a ready-made solution but i couldn't find any that suited my needs.

First of all, consider that I have a considerable experience in Software development, but I'm not an expert on Unity. I've been studying the Editor for a few months, and so far I've only made one game in a one-week hackathon with other colleagues.

That said, the main point was: how can I make my GameObject class live forever, collect information from scenes and take actions on scenes?

I found two workarounds to that:
* Static variables: we all know that static variables are instantiated at the very beginning and live for the entire life of the game. However, static variables present a few problems, they are very hard to test, not object oriented, and more. I normally prefer to avoid static variable, whenever it's possible.
* Singleton pattern: this is however an abuse of this pattern, whose scope is to guarantee that only one instance of a class exists, not to extend the visibility of an object across different contexts (or scenes). This is (one of) the reason why Singleton is considered an anti-pattern.

Perhaps there are other solutions to this problem out there, but this is basically what I found out.

## Interesting hint
I then found this video on YouTube [How to work with multiple scenes in Unity](https://www.youtube.com/watch?v=zObWVOv1GlE&t=501s) and its related blog post [Achieve better Scene workflow with ScriptableObjects](https://blog.unity.com/technology/achieve-better-scene-workflow-with-scriptableobjects), which describes how to use multiple scenes at the same time. 

Video and blog post are very insightful and they show how to create a game with portions of the game level loaded dynamically during gameplay.
The game starts with one main scene. The various portions of the level live in separate scenes and these scenes are continuously loaded and unloaded by the main scene, based on where the player is and what the player sees.
What I basically see there, is one main scene that orchestrate other scenes at runtime.

That sounds great, as I thought only one scene at a time could be loaded, and it is exactly what I was after.

What id doesn't show, is how to make the loaded scenes send notification messages to the main scene.

After a few hours of work, I came up with two possible solutions.

## C# event based

## Unity messaging system



