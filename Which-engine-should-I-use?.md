A fair warning - this is going to get very biased very soon. Also, I'm certainly not proficient with every single game engine out there. There are many great options outside my recommendations, but I'm only gonna talk about those ones I'm most familiar with (and I'm stretching even there) I also try to communicate which engines I find best suited for beginners and which for more experienced folks.

So, the recommendations...

***

# [TIC-80](https://tic.computer/)

TIC is a fantasy console, or in other words an [all-in-one software development kit with artificial retro constraints](https://medium.com/@G05P3L/fantasy-console-wars-a-guide-to-the-biggest-players-in-retrogamings-newest-trend-56bbe948474d).

What it really means is that with a fantasy console, you can make games that look something like this:



It’s a cute little thing - but also a great tool especially for learning game development! I seriously recommend this for everyone, because in my experience it's just a _delight_ to make games with it. You know how just _opening_ an overwhelming do-it-all kitchen sink software can fill one with dread? Well, TIC-80 takes the opposite route - by limiting options, you don't have to spend time making decisions, and you get to the meat of the game development process very quickly. **Also, if you have never programmed before, it is a great tool for learning programming, too.** It has a built-in code editor, sprite editor, map editor, sound effect editor and music editor! It has it all! No other tools needed! Let's go!

## How to learn?
* [Learn Lua](http://tylerneylon.com/a/learn-lua/) in 15 minutes, it’s a bit like Python, arrays start from 1 (sorry)
* I’ve written a [getting started guide](https://github.com/nesbox/TIC-80/wiki/A-step-by-step-introduction-to-TIC-80,-Part-1:-The-Default-Cart) which is now hosted on the TIC wiki! Go read it!
  * more parts coming soon tm
* And read the rest of [TIC wiki](https://github.com/nesbox/TIC-80/wiki)
  * There are [multiple TIC tutorials](https://github.com/nesbox/TIC-80/wiki/tutorials) available!
  * Especially this [vector tutorial](https://github.com/nesbox/TIC-80/wiki/Fun-With-Vectors) which gets you familiar with game maths.
* Join the Fantasy Console Discord!


***


But what if the retro feel of TIC-80 isn’t your cup of tea?
What if you want to make something beyond its limitations?
What if you want to make a game with a team and easily collaborate?

Then my next recommendation is...

# [Godot](https://godotengine.org/)

So why Godot, instead of all the other, [perhaps more popular](https://80.lv/articles/unity-dominates-game-engine-market/) options?

Well, there are [many reasons](https://medium.com/rock-milk/why-godot-engine-e0d4736d6eb0)! It is designed in a way that all the game elements are modular and able to be infinitely nested (actually, it might be better I just link the Godot’s [design philosophy page](http://docs.godotengine.org/en/3.0/getting_started/step_by_step/godot_design_philosophy.html) from the docs. They explain it better than I ever could.)

Yes, even though it’s open source, it’s a really cohesively-designed engine and has an easy-to-use graphical user interface. I really really would like you to try it out, it also makes a great tool for teamwork!

Also, because it’s open source, when you reach the level where nobody can answer your questions anymore (and it WILL happen), you can actually look under the hood and even understand what’s going on there - because [the Godot editor is a Godot game](http://docs.godotengine.org/en/3.0/getting_started/step_by_step/godot_design_philosophy.html).

## Languages? 
Godot has an own Python-like scripting language, `gdscript`, and it’s probably the best choice as the whole Godot is made with gdscript in mind - and vice versa. But if you’d like to learn c# while using Godot, it’s also available!

If you want to use C# with Godot, you have to download the Mono version of Godot - and for that to work you will need to also install Mono version xx (right i'm gonna update that version number ever).

## How to learn it?
* [DOCS](http://docs.godotengine.org/en/3.0/index.html). READ THE DOCS. They’re good.
* Specifically, go do the [Step by step tutorial](http://docs.godotengine.org/en/3.0/getting_started/step_by_step/index.html) to get yourself acquainted with Godot.
* [GDquest's Youtube channel](https://www.youtube.com/channel/UCxboW7x0jZqFdvMdCFKTMsQ) has many video tutorials! [Here’s a playlist](https://www.youtube.com/playlist?list=PLhqJJNjsQ7KF0o0ke_CA2QlqK8BxQNSFS)
  * 6-part series on [shader programming](https://www.youtube.com/watch?v=xoyk_A0RSpI)
* Join the [Godot Discord](https://godotengine.org/community)!


***


# [Love2D](https://love2d.org/)

But what if you think Godot’s graphical user interface does too much for you? Would you rather express yourself by code alone?

Then I can point you towards Love2D. It’s not really a game engine, but more of a framework, really. That means it’s for people who want to make games from scratch but not "spend hours writing a function to draw a triangle on screen" scratch. You will get your hands dirty, and you'll learn under the hood game programming stuffs so that your understanding becomes deeper than with ready-to-wear engines - this helps even if, or rather ESPECIALLY if you realise you'd rather switch to Unity or other gui-based engines!

## How to learn it?
* As with TIC-80, [learn Lua in 15 minutes](http://tylerneylon.com/a/learn-lua/)
* All important stuff is found on the [Love2D wiki](https://love2d.org/wiki/Main_Page).
* Sheepolution has a great step-by-step [tutorial website](http://sheepolution.com/learn)! There are two versions; written and video.
* [Harvard's video series on game programming](https://www.youtube.com/playlist?list=PLhQjrBD2T383Vx9-4vJYFsJbvZ_D17Qzh) with Love2D, i literally just this week found out this exists and it’s awesome.
* Join the Love2D discord!


***


In this age of Unities and Unreals and whatnot, you might easily forgot that it is a viable option to \*gasp\* _make your own engine_. It’s definitely not for the faint of the heart, but you will learn much, much more about video game programming along the way. I’m not an expert on the subject, but if this option intrigues you, i suggest you to consider

# SDL2

SDL2 uses C++ and is a [cross-platform development
library designed to provide low level access to audio, keyboard, mouse,
joystick, and graphics hardware via OpenGL and
Direct3D](https://www.libsdl.org/).

## How to learn it?

*   Lazyfoo's [tutorial website](http://lazyfoo.net/tutorials/SDL/) (don't let the looks deceive: **Last Updated 8/19/18**)
*   [This tutorial](https://caveofprogramming.com/guest-posts/creating-a-window-with-sdl.html) teaches you SDL basics and [setting it up](https://www.caveofprogramming.com/c-for-complete-beginners/setting-up-sdl-windows.html) on Windows.
*   [C++ cheat sheet](https://imgur.com/gallery/TA8tFvo)

***

Hmm, running out of stuff to recommend…. I guess I have to address the elephant in the room, or the question that is

# Why not just use Unity like everyone else?

Of course, you might already have decided to use Unity. I won’t judge, it’s (and C# is) so ubiquitous that if you want to e.g. land a job in a video game company, or more pressingly find a team to make games together, there’s a good chance being fluent in Unity could be useful to you. 

On the surface it might seem that Unity’s also quite become a common language for game developers: most jam games are made with Unity, most game making tutorials are for Unity, etc, etc. And this might give you an impression that Unity is the OBVIOUS choice to start from!


Well, I don't think it's necessarily a good idea. (And [I'm not
alone!](https://www.reddit.com/r/gamedev/comments/9c9qln/unpopular_opinion_unityunreal_are_not/)) As stated in the post behind the link, most Unity tutorials are shallow and don’t really teach you to understand Unity: they are mostly cookbooks in a fashion of do-this-and-this-will-happen. And it won’t help in the long run! I believe that in order to truly understand the underlying game development principles, it’s better to first make games with frameworks that don’t “get in the way” as much as Unity might do. In other words,

Unity shouldn’t be your first choice.

And I’m not saying this because Unity can be confusing to a newcomer - even though it can be - but because it can give a limited view into what game development is.

Let me elaborate...

You can tell by looking at a video games which engine it was made with - not because what is possible to do with that engine, but because what is easy to do with it. For example in Unity, it’s extremely easy to make a generic first-person shooter or a floaty box2d physics platformer. And it’s even easier to install an asset from asset store, modify it a bit and publish a game. Well, that might be a bit harsh - you can definitely be aware of Unity’s restrictions and make great stuff with it. 

But I still don’t think it should be your first choice.

For a newcomer, it can be difficult, even impossible to see what Unity decides for you. Should my character jump like this? Should the camera move like this? Should the character controller be shaped like a pill? Hell, should I be doing a game like this in the first place? There are millions of questions like this big and small, and you don’t necessarily even know those are questions Unity is already answering for you!

That’s why it’s better to start coding things from scratch with engines that don’t make that many decisions for you - or make nevertheless but those decisions are so general they actually make the development progress easier.

That’s why I’d recommend you to start with either TIC-80, Löve or Godot.

BUT if you still want to use Unity, i’m glad to help you with it - I’ve also made some games with it!

## How to learn it?

*  [Here's](https://drive.google.com/open?id=1Jcp18_jsN8bYIAtiiw8dPvQogXjxEHjP) a Buutti-approved Unity tutorial! It's done for Buutcamp 2017, but it's definitely still valid today.
*  It's good to start by looking at the [Manual](https://docs.unity3d.com/Manual/index.html).
*  [Unity\'s own tutorials](https://unity3d.com/learn/tutorials) are more or less okay, try to shy away from the ones that advertise themselves as "no coding needed" *it's better to learn code right away, because you WILL have to learn it, sooner or later.
*  [Makin' stuff look good on Unity](https://www.youtube.com/channel/UCEklP9iLcpExB8vp_fWQseg)  is good when you want to start making, well, good-looking stuff...  on... unity...
*  [A portal clone](https://www.youtube.com/watch?v=6twjdQJ1uSU&list=PLhQjrBD2T383Vx9-4vJYFsJbvZ_D17Qzh&index=11) video tutorial
*  Join literally any of gamedev discord communities, there will be unity users present

***


# What about the others?

This isn’t the whole story. The answer to “What is the optimal engine for me?” depends greatly on the task at hand. Not only that, but the engine you choose will shape your game throughout the making process. The engines listed before are more or less general-purpose engines, and they can be used for a wide spectrum of video games. But sometimes, it’s better to use an engine that is specifically fine-tuned for well-established genres. Here’s some great tools listed that are best suited for very specific video game types!

* Do you want to make an interactive story? Twine is great for that! 
* Do you want to make a visual novel? Use Renpy!
* For small puzzles -> Puzzlescript!
* For very small adventures -> Bitsy is a very easy-to-use tool!
* Want to make a JRPG? -> RPG Maker still exists!
* There’s also romhacking and level editing 