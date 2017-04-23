# Welcome to the PaintProcess wiki!

_This page is under contruction_

This set of scripts needs to be used in Unity 5.x.

I use them to create my games with graphics made with Microsoft Paint© and a Mouse.
You can play most of them on my itch.io page : [https://rmshr.itch.io/](https://rmshr.itch.io/)

It's a basic Behaviour Tree for narrative games.

# Parts
1. Principles of PaintProcess
2. Example

# Principles of PaintProcess
## Main concepts
Paint Process has been designed to speed up my game making. So it can't handle 3D or to much complexe interactions. Most of my paint games use two main concepts : **condition **and **effects**. 
I don't use a complexe game design or strange user interactions. Most of the time I use Spacebar, arrows or a mouse. And most of the time, I don't use more than one key per action. So, my games are designed like : If i push this, something happen. Ok, very simple. I spend most of the time drawing my weird stuffs and I think about how to surprise the player with my narrative design.

A Condition is everything begining with "if... then...". There's some categories : 
- Input Condition : If I push a key
- Timer Condition : If a delay has ended
- Animator condition : If an animator reach a state
- Space condition : If a Transform has reach a destination

An Effect is everything that's happening on screen or headphones : 
- Visual effects : A new objet, a new sprite, a particle
- Sound effect : a new sound, a pitch modulation
- Animator effect : change the state

Basicely, all the Paint Process is about thinking with conditions and effects. But all of this is structured in a precise way.

## Structuration
The game is composed of Unity Scenes. For example, in Trump's Talk, there's 3 scenes : introduction, game and ending.

All my paint games have some precise scripts : 
1 "Director main" : it's the main script.
X "Director part" : a Scene is composed of many parts. For example, in Trump's Talk, there's 6 parts. 1 for the guy comming, 1 for the guy go away and 4 for each state.
Each part is a set of conditions and effects. Only one part can be active a time.

Another thing usefull for condition is SuperConditions. It let me have more than one condition in a direction part. For example, in Trump's Talk, I have a condition "if I press left key" AND "if a variable is under 60". It show the guy talking. SuperCondition let me verify more than one condition.

I can use as many effects i need.

## Variables
I use a speciale script to keep variables in runtime : Store.

It's a class that just have one integer value. I have a lot of scripts to add, substract, multiply, divide. I also have conditions to check all theses values.

# Example
A Basic Hierarchy in Unity for a condition and an effect is : 

Direction Main
- Direction Part 1
    Condition 1 (Input Keyboard left)
        Branch 1
            Effect 1 (Create sound)
            Effect 2 (Change sprite)
        Branch 2
            Effect 1 (Create sound)
            Effect 2 (Change sprite)
    Condition 2 (Input Keyboard right)
        Branch 
            Effect 1 (Change Animator State Trigger)
            Effect 2 (Create sound)
            Effect 3 (Change Part to Next)
- Direction Part 2
    Condition (delay 1s)
        Branch
            Effect (Change Scene)