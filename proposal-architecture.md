# Architecture

I have distilled next big parts of a project that can be thought more or less individually, so we can choose what we want and don't stall on one thing a lot:

1. Compiler (Parser?) for IF source
1. Engine for IF game
1. Virtual Machine 
1. Parser for player's input
1. Registration and user management subsystem
1. Balancer

I will explain every part a little, so you can best understand what I mean.

## Compiler (Parser?)

TADS, Inform and other IF engines usually use some end-user format to represent IF source that is most easy and useful for IF writers.
I like TADS approach to write IF game, maybe because I'm more programmer than writer, I've heard that Inform was the most popular engine in mid 2000.
So we should discuss what approach to forming game source we should chose, I've found three that are more or less popular:

#### Declarative 

This approach use some declarative language with procedural insertion. 
Actually it's the most easy for us to implement, we can just mimic language that TADS uses and use tengo as procedural language for insetion.
So we will need take tengo parser and just expand it a bit to support declarative parts.

I like this approach, it's easy and natural-language independent, see more in next section.

#### Natural language

Inform describe game in English! It looks like:

> "Ruins Remixed" by Brandon Felger
> 
> When play begins:
> say "[italic type]You are once again lost in a jungle far from home. You are ready to give up and go home, disappointed in yet another failed archaeological expedition. Just as you decide to turn back to camp, you suddenly stumble upon something...[roman type]".
> 
> The Forest is a room. "You stand in a clearing in the deep jungle. Obscured by centuries of overgrowth and dim sunlight is a ruined temple of some sort. Whatever details there may have been on the stone blocks have long since been worn away. There is a single, solitary entryway leading downward."

It's tricky to implement, not very flexible, and useful only for English speaker. So I don't very like it, but it seems to be very popular among writers.

#### GUI based approach

Twine use visual approach to write IF game. Game in twine is just a graph with some special connections between objects.
It's must very intuitive to users, but it's also hard to implement, because we need to make some GUI.

Actually I think we can combine declarative and GUI based approach if we want. 
First we implement declarative approach, then if we need, we can make GUI that will compile declarative sources.

## Engine

TADS written in C, but not entirely. Actually there is base of TADS that is written in C, most of it written in TADS itself! 
So we can do the same thing to make our lives easier, we can write base in Go and then implement most of the logic in Tengo.
But there is a lot to think: what is the balance, how do we tie output from compiler and engine. 
I don't know now, because we need to chose our approach to compiler first.

## Virtual Machine

I was planned to use tengo, because it can alleviate us to concurrently run a lot of games at the same time.
The main idea is to avoid global state in game at all, make it immutable. 
If we do this, we can use one tengo VM per game to handle all players of this game at the same time.

Each player at each game have their state in storage. 
We take input from player, it's state and put it in engine. After this we should get new state and output.
We will save new state (maybe with history, it's easy!) and send output to player.

Because VM state is immutable it's safe to run it's code concurrently.

## Parser for player input

It's also a tricky part because it involves dealing with natural language. 
The most popular approach here is to carefully chose subset of natural language and parse it. 
There is A LOT of thing that should be done carefully, just think about that every input should be parsed in presence of context, so it must depend on current player state!

If someone is interested in ML, we can experiment here, I have never heard about this approach, but we can use something like Word2Vec to infer what player wants todo.
For each situation developer of IF game writes sentence that describes actions and ML compares to which sentence player input is most close. Something like this.

## Registration subsystem

Our project should or shouldn't care about actual user management. I think it should. This will significantly simplify users of our project.

## Balancer

If we imagine our project in scalable environment we should handle this case too.

Discussion:https://github.com/retrogen/pirate/issues/18