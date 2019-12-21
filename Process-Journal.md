# 10/21/2019
![](https://i.imgur.com/Bc1d0sF.gif)
* I made this gif as a sort of proof of concept or mood piece. This uses plain old particle effects from Unity's particle sample pack. https://assetstore.unity.com/packages/essentials/tutorial-projects/unity-particle-pack-127325
* Sadly this won't work in LWRP without fixing the shaders by hand, as far as I know.
* Also, I investigated fluid simulation in Unity. This seems to be the best bet: https://assetstore.unity.com/packages/tools/physics/obi-fluid-63067
  * Unfortunately, this will not work in LWRP either :(
* So it's looking like built-in renderer for this project. The downside to this, in theory, is worse performance and no shader graph.

# 10/23/2019
* I'm curious about the design problem of a game that uses six degrees of freedom 1:1 motion tracking exclusively for player locomotion and camera control needing to block the player from physically moving their real body through collision in the virtual world. Do you stop them and sever the 1:1 connection? Does this disorient people or make them sick? A colleague suggested possibly turning off rendering the world until they stop "cheating."
* I also think this idea of peering into/through/behind opaque surfaces could be pretty terrifying. You don't know when you're going to pierce the threshold and see what's beyond, and it creates a suspenseful moment. 
* A game idea could be about peering through portals. 
* I also think you could make a game about walking through walls, like Nightcrawler from Marvel, for example.

# 10/24/2019
* Was able to get Unity samples working on the Oculus Quest. Turns out Android dev is much easier post Unity 2019, as the JDK / Android SDK can be automatically downloaded and configured in Unity Hub. That's great!

# 10/25/2019
* Created initial [gameplay walkthrough plan](https://github.com/dantogno/tp/wiki/Gameplay-Walkthrough)

# 10/26/2019
* Initial project repo creation. I have a bit of a backlog of design conversation I can fill in, mainly reflecting conversation I posted on a Slack server to get feedback from trusted collaborators.
* I got hung up a bit on deciding on a template / Unity version. Android prereqs are much easier to install on 2019, so I went with 2019.2 instead of 2018.4 LTS (which is a recommended version for Oculus). 
* While I'd like to try LWRP for performance on Quest (Android mobile), a lot of stuff still doesn't work for it, including assets I may want to use such as the fluid sim (and most things on the asset store, really).
* Also, it turns out post-processing doesn't work as expected on Oculus. Seems to cause tearing issues and some effects just don't work. This is a result of the multi-camera setup for VR. There may be workarounds, but I was sinking too much time into and needed to start prototyping. So I just went with the plain "3D" template for max compatibility with so much tech I've never used.
* I had to use a prototype toilet model made in probuilder from the Unity Snaps series (got it in a Humble Bundle!) to get a toilet that I could separate the lid from the toilet body. This is important for the liftable toilet lid gameplay. Downside is I lost my nice dirty toilet asset, because that got all screwed up if I "probuilderized" it. This may have implications on the art direction of the game, as I need the assets to appear consistent. I may be able to accomplish a lot of the dirty look and feel through lighting, we'll see. At this point I just want to prioritize gameplay prototyping.
* Turns out hinge joints don't work with the Oculus SDK grabbables (they just turn the object into a kinematic rigidbody which dislodges the hinge). This is important for my toilet lid gameplay. 
# 10/27/2019
* Trying to avoid writing a complex physics solution for the hinge. Going to try and see about NewtonVR, an open source VR physics SDK. If that doesn't work, I may have to redesign around the problem. I don't think I have time to solve it on my own, which could take a week.
* NewtonVR didn't work. I discovered a new SDK called VRTK which seems to have the most community behind it. I tried to get the "stable" v3.3 to work, couldn't figure out an input issue, moved on to the new v4, which I was actually able to get working. Perhaps this is a way forward.
* Big breakthrough with VRTK v4. Got the hinged toilet lid working. Swinging door works. I have renewed faith this game can get done in time for the November 10 contest submission.
* I think I'll write some backstory to put maybe on an itch.io page but I don't think it needs to be so much in the game. Something about being on a road trip on spring break driving through the night to New Orleans, trying to make it in one stretch without stopping for the night. Drinking lots of energy drinks to stay awake. This is something I did in undergrad and I remember some creepy bathrooms with seemingly no one else present at the gas station, lots of bugs flying around outside, and no other buildings or cars in sight. 
* Spent some time thinking about how the experience should start. Maybe you start inside the bathroom, that's the easiest route for a minimum viable product. Then the door out could lead to a black (or white?) expanse that isn't fully defined to make dev easier but still give the player a functional door and exit from the bathroom for closure.

# 10/29/2019
* I've got a greybox bathroom built, but I'm still working on the scale. I'm used to making things too big for first person games (relative to real scale), so it's interesting to now need to make scale pretty physically accurate with 6DOF VR. I also need the bathroom to be as small as possible so that I can show the game at a crowded event without roping off a huge area of the floorplan for my play area.
* I do need the toilet to be perhaps a bit unrealistically high, to make it a bit easier to plunge your head into. We'll see how that shapes out down the road...
* Realized I'm going to have to build my own flusher lever / button. We'll see how that goes! Lever could just work like the other "RotationalDriveFacades" in my game (door, toilet lid). Have to make sure it's easy enough to grab though. Perhaps button is more usable?
* I need to add the sink and hand dryer to the greybox (or at least just block it out) to settle on scale. If I'm going to include these things, I feel like I ought to use them for something in gameplay... We'll see. There was an idea of the hand dryer coming on as a scare. I think it would be funny to check if the player washes their hands as an after action review element, but that's probably out of scope. Could just be mis-en-scene for now...
* I also had a thought today about the rules for peeing:
  1. Door has to be closed
  1. Toilet lid has to be up

# 10/30/2019
* Doing some thinking about how peeing should work. I think ideally the particle stream should emit from an area around the player's groin (fixed in this position relative to the player), and the player should not need to have a controller in the emitter area to trigger the emission. Ideally, if the player turns their head past some sort of bounding box, the emitter will rotate to stay with the bounding box, kind of like how turning the camera worked with the Wii-mote in first person Wii games. 
* I'm not sure what button should trigger the emission. Perhaps a face button as opposed to a trigger. I want to reserve the trigger and grip buttons for grabbing and hand movements.
* Trying to decide if I should take the plunge on this [fluid simulation asset](https://assetstore.unity.com/packages/tools/physics/obi-fluid-63067). It could enhance the interactivity and immersion of the experience (you can pee on stuff more convincingly), but there are big questions on performance in VR / mobile. Plus the particles will literally accumulate in the toilet bowl. I guess I'd have to set a limit so old ones disappear before the bowl starts overflowing (though overflowing could be a neat, gross effect). I also want to avoid trying to create a real drainage system in my toilet and environment models. We'll see. I think it might be neat to create a real drainage system in the floor with a grade leading down to a drain. We'll see. I guess the peeing is the central feature of the game (at least ostensibly), so maybe it makes sense to invest in it. For now I'm going to use the Unity Particle Pack "Goop stream" prefab and see how that works.
* Also thinking about the visual look of the game. I think I'm going to have a hard time finding a better toilet with the lid detached like the game requires than my current low poly probuilder prototype one. I've found some fancier looking assets, which are desirable to enhance immersion / visual appeal, but I don't want an inconsistent visual style. For now, I will keep working with probuilder / greybox models and materials until the gameplay is there.
* Going to work on triggering the particle effect based on input, so putting this link here for quick reference: https://docs.unity3d.com/Manual/OculusControllers.html
* I guess I'll make any face button trigger the particle effect for now. I don't think I'll need to use more than one face button, so in order to minimize chances of player hitting the wrong button, I will make them all do the one thing you can do (pee).
* Working on reducing size of the room as much as possible to make the game easier to play in a tight space (e.g. crowded show floor, my office, etc.). Realized I could move the dryer to the back wall where the doorway is and buy myself more room to reduce the length of the room itself. ![](https://i.imgur.com/6RFtaSI.png)
* I might need to let the player adjust the force of the peeing based on an analog axis rather than a binary on/off button.
* https://youtu.be/DPXzGoOt0ZI

# 11/04/2019
* Had to visit grandma's house, didn't get any work done over the weekend!
* Discovered newly released Death Stranding has a pee mechanic. Could be a good UI reference: https://youtu.be/pId-kE2Eui8
* I'm trying to decide on how to handle UI for peeing. Do I need a limit to how much you can pee? Do you need to finish peeing before you can trigger the end / next step in the game?
* Trying to decide the next thing to work on. Went through the [gameplay walkthrough](https://github.com/dantogno/tp/wiki/Gameplay-Walkthrough). Trying to identify what is absolutely mandatory. I think I should work on getting the toilet seat to fall down since I've already invested in making it on a functional hinge. Hopefully it just involves adding a force, we'll see!
* I need a way to have the player's physical presence trigger events. The player setup doesn't have a collider for its body, so I'm going to have to add one. It will be marked as a trigger so it doesn't actually bump things I think. I will make it a separate game object that follows the camera with an offset (so it can be lower than the camera), that way the camera's rotation won't rotate the player's body collider.
* I added gamepad support for axis-controlled pee testing in editor, and experimented with low power pee streams to see if I can get the pee to not appear to swivel around at low power. I think moving the source of the pee stream behind the player a bit could help disguise the issue. The issue I believe stems from noise in the particle system, which is kind of a cool effect so I'm going to try and preserve it if possible.
* Got the lid falling mechanic working. Now, when to trigger it? I'll test triggering it when the player walks next to the toilet.
* I need a way to know when the player opens or closes the lid, so I'm going to try using a trigger. The trigger will only detect stuff on a specific layer that the toilet lid is on. I think I'll make another one to tell when the lid is fully open.
* Working on my poop demon. He has to pop out when the player starts opening the toilet lid. Needs to be gross and kind of funny. Small enough to fit into toilet. And free!
  * https://assetstore.unity.com/packages/3d/true-horror-crawler-70609
  * https://assetstore.unity.com/packages/3d/characters/creatures/pbr-orc-pig-109248
  * The pig is pretty damn funny but the crawler guy has better animations so I think I'll go with it for now.
* Got the demon working with some good scale and animations. How do I deal with him popping open the lid when the player still has it grabbed? That could cause some physics issues. Will explore what happens when I add a force to the lid while the player is grabbing it... Maybe I temporarily change the limits of the hinge so it can't close too far while the demon is there?
* I could also try putting the demon as a child of an object with a collider and a spring joint and having him try to force up the toilet lid.
* Got the demon working with the spring joint technique. Next I need to add a flush lever and make him defeatable by flushing. I'd love to have the player be able to beat him back by peeing on him, but that's probably out of scope. I'd want a "hit" animation, and he'd have to get pushed down a bit each time a particle hit him.

# 11/5/2019
* For the flush, I'm going to use the same VRTK rotator thing as my door and toilet lid. I believe it has a feature where it can broadcast events if it reaches certain points in it's range of motion. When it gets pushed far enough, I'll have a flush function that turns off my constant force component that is lifting my monster up, which will cause him to drop down. I'll also turn off the spring joint, which is keeping him bound to a limited area, like a jack in the box. Then I'll play a little swirling and scaling animation on him :) 
* After that, I'll need to work on the gate crashing down around the door. For the gate, I'd love it too look a bit ethereal or magical, as that is it's nature. We'll see. 

# 11/6/2019
* Working on the flusher. I'm thinking of using a Mirror's Edge type color coding where all the interactive stuff is red, and the other stuff is more muted or white.
* The size and position of the flush lever is a bit of an issue. I need to make it easy to grab, but yet make it somewhat realistic. Will look for a good compromise, but in the end I will make a stupid looking, easier to grab lever if I have to.
* Another possibility is making the hit box for the lever artificially large relative to the art. This could have other issues, we'll see.
* The flusher is working! Now I will work on getting a portcullis style gate to crash down if the player tries to escape. The intent is to force the player to solve the toilet bowl portal puzzle.
* I'd like the gate to appear spectral / supernatural. It would be cool if I could use shader graph :( Maybe just making it slightly transparent, with some fire particle effects from the same Unity Particle Pack thing I got the goop stream from.
* The way the gate works is that once the demon is summoned, if you try to "escape" (i.e. look at the door) the gate slams down. I should probably actually disable the door handle too now that I think about it. Technically you can probably walk through the wall as well. I may need to add a thick obstacle behind the door to make sure the screen stays black and you can't just walk all the way through the wall and appear outside.
* Trying to figure out how to do the portal visuals. Going to try this volumetric lighting asset I got from Humble Bundle a while ago: https://assetstore.unity.com/packages/tools/particles-effects/aura-2-volumetric-lighting-fog-137148

# 11/7/2019
* My goal is to get the project done for the [Logan Theatre Playtest Party event](http://www.thelogantheatre.com/content/A+Community+Playtesting+Event). I am running out of time to work before submissions are due, so I am going to review the form and see how to prioritize my work ahead of submission. Then I can return and work on other things before the event, which is six days after submissions are due.
* It seems like that translates to focusing on art for a bit to get some nice looking screen shots and video.
* [hand dryer model](https://sketchfab.com/3d-models/hand-dryer-3b2e04748c694792b716b28fba6740ef)
* This is a good [emergency light / exit sign](https://sketchfab.com/3d-models/exit-the-bulding-in-an-oderly-fashion-9d3eef640f53408abe78e49eb728ad06). This way if I let the player turn the overhead light off / on, there will always be some light source.
* [Ceiling light](https://sketchfab.com/3d-models/light-fixture-ceiling-recessed-269fd427629548a8a0949a6493c5b223). There are more choices, could go for a single light dangling from a cord, or a fluorescent light bank.
* [Street light](https://sketchfab.com/3d-models/street-light-277ddb28304643feb49fed7889db570f)
* [Door](https://sketchfab.com/3d-models/metal-door-mobile-586e8287df5f4155be1b295359dc6b23). Pretty good. Might need bathroom sign for it.
* [dumpster](https://sketchfab.com/3d-models/dumpster-879-b4ba3370e0d54eaca099ffc59cff528d). Nice prop to block view past one side of building. Would like something to block the other side of the building.
* https://youtu.be/gx3-9zGUBfE
* I tweaked the lights: moved dumpster and streetlight to better see them from inside the bathroom when you peer out the open the door.Reduced lights in bathroom to make outside seem more like a beacon of hope / light.
* Did a quick playtest with Jessica. 
  * She commented that the bathroom almost looks too nice. I agree.
  * Discovered a bug where if you flush the toilet before the demon spawns, he dies before he spawns and never spawns.
  * Also she wanted to press the face buttons and the grip / trigger to grab. So I need to remember to turn the debug lid close function off for the face buttons.
  * Also she thought the toilet lid was too hard to stay open.

# 11/8/2019
 * In my pursuit of fancier visuals, I'm trying to turn on linear color space. It was incompatible with my current graphics API. Trying to remove OPENGLES2 and use OPENGLES3.
* Of course, now I need to start looking at performance :( https://youtu.be/N7UfYFq2Xq4
* On Medium settings I get 72. On Very High I get 45. Need to stay at 72 per Oculus guidelines.
* Another thing I want to test, now that I'm not using the Oculus integration camera, I wonder if post processing works...
* I spent a lot of time trying to get post processing working. It didn't render in the left eye. I was able to fix this by switching to single pass rendering in the XR settings. Now the question is, what is the performance impact? In theory, single pass is more efficient from what I've read.
* Also, I have an idea to make the scene appear dirtier and grimey. I can possibly use Polybrush to blend a dirt texture into my wall, or maybe even paint vertex colors to create darker shades.

# 11/9/2019
* Found a helpful article on mobile VR settings for oculus. I'm not sure if it was written for the quest, but maybe I'll use it as a baseline: https://developer.oculus.com/blog/tech-note-unity-settings-for-mobile-vr/
* Used all of those settings from the article and switched to baked lighting. Looks ok. It will be a problem if I want a light to turn on and off, but that can wait.
* Added the flythrough cam from the default Unity project templates for facilitating screen shots.
* Added some of Aaron's sound effects, they really add to the experience. The demon jump scare is awesome now. I'll need to add some events in the animation to trigger sounds for the demon attack. I might need to ask for a demon screaming in pain sound while he gets flushed down :)

# 11/10/2019
* Today's the submission deadline! The game is looking good, I want to get the portal and better hands in for a video.
* Then I'll think about creating a branch with post processing to get some nice screen shots.
* The outside looks a little weak too. Would be great to have like a fog mask the parts of the level you shouldn't see past, not sure how that effects performance. I think it could add a nice dreamlike element.
* Also, the cement slab is too plain and uniform. I could maybe touch it up with polybrush to break up the uniformity and help it appear more natural.
* For the hands, I'm thinking the Mickey Mouse gloved hands from the Oculus integration make sense. Otherwise I'd consider the hands of a black person if I could find them. If I'm making women experience a bit of disphoria from peeing like a man, perhaps I should make myself feel a bit in another body through race.
* Another option is to use the controller models to represent the hands. But this is less immersive. It does allow me to print the function of the buttons in VR to help guide the player. But that is extra work and it's probably hard to show the grip and trigger buttons as clearly as the face buttons anyway (I'm not using the face buttons!).
* There's a lot of baggage in that Oculus integration Unity package that I don't need, I'm nervous about it.
* I noticed there's no collision on my merged bathroom geometry. I tried adding a mesh collider, it works, but I think I can get the fade to black effect to work better if I make custom collision geometry that is thicker than the walls, extending out into the out of bounds area.
* I found some good resources for getting the Oculus integration setup with VRTK 4: 
  * https://www.youtube.com/watch?v=uZ1VBWSlOnc
  * https://www.youtube.com/watch?v=b6wDNOQy3rg
* I had a former student working at a VR company ask me why VRTK as opposed to SteamVR. My answer: that's just what I found first! I think I assumed SteamVR wouldn't work on the Quest / Oculus, but I think that assumption may have been wrong. I imagine SteamVR is well documented and feature-rich. I do like the event driven and generic setup of VRTK, and I think it may be useful for cross platform development. But it is very new and undocumented, so that's tough. I think next time I will look more into SteamVR just to see how it works.
* This video has useful info for getting the note to orient a specific way when it's grabbed, which will be important to make sure it's always readable when the player grabs it. https://youtu.be/WnM-VrIdyMM?t=1887
* I have confirmed that if you put an OVR Local Avatar prefab in, you need to enter the app ID from Oculus dev dashboard to get the hands to show up (Presumably in the Oculus Avatar Settings, but possibly also in the Oculus Settings).
* Maybe the joystick should control pee? Otherwise the index finger on the hand will move when you pee if it's bound to tigger as it is currently. We'll see.
* The portal from [Realistic Effects Pack 4](https://assetstore.unity.com/packages/vfx/particles/spells/realistic-effects-pack-4-85675) actually worked. I had to set it up to loop by adjusting a curve, and delete a bunch of elements I didn't want to use. Then I had to delete a bloom shader to get it to build.
* I wanted to get flies hovering around the street light to add a bit to the atmosphere. I was able to repurpose the "dust motes" effect from the Unity Particle Pack and it worked pretty well. Have to see how visible they are.
* I also found a "ground fog" effect in the Unity Particle Pack that I want to try in use to obscure the edge of the world and add a less abrupt transition to the background. I also think this will help create a nice dream-like effect, which makes sense for the experience.
* I have the portal spawning once the demon has flushed and the gate has come down and the player looks at the toilet. It's pretty cool. 
* I might need to add something to make sure the lid is open when the portal is open.
* I'm also concerned people won't instinctively stick their heads into the toilet portal (not surprising). Maybe a note could fly out of the toilet with instructions to peer in?
* I also like the idea of a note flying out saying "Stop peeing in our dimension." I think the Simpsons had a joke like that in the first Treehouse of Horror [episode about the haunted house](https://youtu.be/HeahNI-EW_4). 

# 11/11/19
* I submitted the game info and [website](http://tp.nightcitygames.com/) that Mike made for the game yesterday. I have until Saturday the 16th to finish the game itself. I hope they select us to compete in the contest!
* Today I am working on getting the "peer into the portal" behavior to work. 
  * The idea is to use the VRTK collision fader behavior to fade the world to black when you peer into the toilet portal, then reveal a new scene to the player representing what's inside the new dimension they are viewing into.
* By far the worse part of this is having to make a build anytime I want to test on the device. It makes iteration painfully slow. Supposedly the Oculus Link feature will fix this. Too bad it's not out yet. At least it gives me time to grade during all the builds!
* Thinking about how to accomplish throwing a note out of the portal. It seems weird to just have a page of paper fly out, and the physics of it would be tough. But if it were a balled up page or a paper airplane, I'd have to have at least a model swap to have it switch to an unfolded page with text the player could read when they grab it. That could be easy or hard, I'm not sure with the whole VRTK stuff. Another idea is to have a clipboard fly out. That makes sense to be able to be tossed and doesn't need to be unfolded. Just in case, here's a [clipboard model](https://sketchfab.com/3d-models/clipboard-a37158f20ccf436483029e8295629738)
* While I'm waiting for builds, I found a (seemingly low poly?) [key model](https://sketchfab.com/3d-models/rust-key-dbba2fadae1b48adb03c62123a4babcf). I really need to learn more about 3D art and what's reasonable specs for performance in terms of polys, verts, tris, etc.

* Thinking about the dimension change. There are two approaches I can think of. 
  1. I can have distinct portals with specific contents. Each time you flush, you move to the next active portal. This is more realistic, but could result in skipping content.
  1. Only change the facade of the portal (color change), but don't actually switch what the portal leads to until the player has accomplished the objective within that portal. This forces players through the content in order, but is less realistic. 
* I think I should go with whichever will be easier. I'll have to decide about that...
* Alright, I have gotten through number 15 on this list: https://github.com/dantogno/tp/wiki/Gameplay-Walkthrough Almost there!
* There is bug where the rigidbody becomes kinematic if I take it from the portal and back in. I am also worried about the player tossing it out of the portal before their head is out, and it falls through the floor while the floor is turned off. I need to wait to turn gravity on until the floor turns back on.

# 11/12/2019
* We got accepted to the show! I asked for 8' x 8' to show the game, which would allow us to walk outside and inside. They said that's too much. I get it, it does get crazy crowded. We'll see how much room we can steal. I think worse case scenario you never go outside. If that's the case, I might start the door open and the player a bit in front of in the doorway.
* Refactored all the portal dimension stuff to use events and support multiple dimensions. It seems to be working! I need to test adding a new dimension, but I might not have time today because of teaching / office hours.
* Deciding colors for portals. 
  * Note dimension is first. I'll make it red because it's the most demonic and ominous.
  * Jump scare dimension is second. I'll make it green because I think it's still ominous and cool looking but probably the least demonic (to disarm the player).
  * Last is the key dimension. I'll make it purple. Purple looks neat, too.

# 11/13/2019
* Charlie has delivered some music stingers. Have to figure out how to play them with the right timing and volume to sound right with other concurrent sound effects from the demon.
* There is a bad bug where the collider on the note can jam against my other rigidbodies while being grabbed and mess them up forever (such as the toilet seat). I either need to make the toilet seat always up forever after the portal opens, or probably better, just turn collision on the note and key off while they are grabbed. Or I could put the note and key on physics layers that don't collide with the rotating joints.
* I also need to bring the fade out the world trigger for the portal up higher so that the world fades out before the player camera clips through the portal visual effect and shows the inside of the toilet bowl (and not the gateway to hell).
* I am going to use state machine behaviours for playing the demon audio clips. I can't really use events because the animations are read only. I guess that has to do with how they were exported by whomever made the asset. SMBs will work.
* I think I'm at the point where it will be useful to start logging issues / bugs. I'm noticing things to adjust but don't want to lose focus on completing the critical path.

# 11/14/2019
* I think I have finished the critical path gameplay!
* The question is, polish (sound design, frame rate, bugs), or add the credits and ending screens?
* I think the gate open sound effect is essential feedback, so that's a priority.
* I also think an ending of some sort is essential feedback.
* The logo and title track are strong assets, I'd love to incorporate them into the title screen. People do judge a book by the cover and I don't have a ton of content, so using this helps pad the experience a bit and presents it through a favorable lens.
* I'd also like to an intro scene between title and gameplay where I load the Oculus touch controllers hand avatars and have the player practice the grip and trigger buttons.
* On that note, I still suspect the grip button is tough for players so I would like to make it so that the trigger AND grip do the same thing, and the joystick pees. We'll see if I have time to get that figured out.
* The judges don't play the game. Also I don't want to have a monitor with gameplay casted to it for the public to see because I'd like to keep the jump scares and experience in general mysterious and surprising. It would be amazing if I could mask the play area behind curtains or a fake bathroom facade. If we had a bigger show, I'd do it. I think that would build intrigue and block spoilers. It would allow us to use some physical props for environmental storytelling, which is cool.
* I'll try and handle the ending like this: once the gate is unlocked, you have to open the door past a certain threshold and the screen fades to black. roll credits. I'd like to make them walk outside, but we might not have room? Maybe I should try with a physical player body trigger first, that's easier...
* I think I need to work on the manifest some, make sure I'm prepared for the "misogyny" criticism that may come from only peeing standing up (it's mainly a budget / schedule constraint, but I think there's interesting observations to make about dysphoria in VR), and prepare a good elevator pitch for the show. Not my strong suit!

# 11/15/2019
* Crunch time. Pokemon is dying to be played but I need to get this done! I have time to work today before and after work, and tomorrow before the show. Priorities are the ending, title screen, progression stopping bugs (not sure if there are any?) and making the bathroom as small as possibly to work in the show, then probably performance / optimization, any other sounds I can implement, and lighting / visual polish. Yikes!
* Just so I don't forget for the credits, here is the font we are using: https://fonts.google.com/specimen/PT+Serif?selection.family=PT+Serif
* My understanding is that UI has to be world space in VR. That means my world space credits UI won't show up over my camera overlay that fades out to black. I'll have to either delete all of my gameobjects in the scene or load in a new scene with the credits asynchronously, unload the old scene, keep the music and player with don't destroy on load. Then kill the overlay and the player should effectively see the credits only at that point. I think I'll attach them to the player's head so their always front and center. 
* On second thought, attaching it to the head feels not so good. We'll see. I need to at least set the Y based on the head Y because of the variable camera height depending on the player height.
* It would be incredible if you could pee on the letters and knock them down like in Smash Bros. Not happening today!
* There is a devastating period after of unresponsiveness in Unity after making (or cancelling!) a build. Not sure what the problem is. Maybe it's ILC2PP. I shouldn't have turned that on so early. I'm scared to switch back now.
* Credits is working ok. I'd love to have a title screen where it had an establishing shot of the gas station and gave people a chance to get oriented. I'd love to show the oculus controller avatars and teach the controls before players start the real level and the controllers are replaced by the hand avatars. No time :(
* After playtesting, I went ahead and made the index trigger and the grip/hand triggers both grab, and moved pee to analog stick. I think people will just naturally use those triggers to grab, despite what oculus might wish.
* There are still bugs and plenty of sound design to add, but I think the biggest concern is to shrink the level as small as possible. The venue has warned me we will have very little space. I think I might have to sacrifice roomscale and make sure it works with stationary :(

# 11/16/2019
* Day of the Logan Theatre Playtest Party show. I am working on reducing the playable space as much as possible in anticipation of not having much space at the show. I made a build and a release on GitHub in case I bork the whole game by making this type of large-scale change so late... 
* It basically works. I think I can eek out more room if I delete the exit sign. The sign was originally there to provide a light source so I could have a minimal amount of light and play with turning off the lights to creep people out. But I didn't have time for that. So if I get rid of the sign / emergency lights, I have more room to move the gate back without clipping through the emergency lights. The gate is the only thing that feels cramped right now, once it crashes down. Plus you can't see it nearly as well so close up. So I'm going to get rid of the lights and move the gate back a bit. While I'm not doing the lighting off / on functionality, the sign / lights did help break up my sparsely decorated walls. So it is a bummer to lose. But that's game dev!

# 11/17/2019
* Playtest notes from the show
  1. People had trouble lifting the toilet lid. I can make the hitbox a bit larger than the artwork and hopefully that helps, but at a certain point I am reluctant to artificially increase the scale of the toilet as I feel the 1:1 physical nature of the game is part of the point of virtual reality. I want people to physically lift the seat and I want that to map to the real motion closely. I wouldn't want, for example, "press A to open toilet lid."
  1. The wifi didn't hold up for casting, so we were flying blind. But you could tell what was going on most of the time because I knew the game so well and you could watch people miming the motions of the interactions in the game, which was fun.
  1. Some people noticed the green dimension demon bug where it gets higher and higher, but most didn't. I'd still like to fix it. I think maybe I should make it a feature where each time you look in it gets higher and then suddenly the third time it's not there and when you turn around it's huge and behind you in the bathroom.
  1. Lots of people were braced for a jump scare upon opening the door at the end, and I think that's a great idea!
  1. Unsurprisingly, audio was a big factor in people's reaction to the jump scares. The built-in audio wasn't loud enough to cut through the loud show. My clunky Sony headphones were, but they would fall off people with smaller heads. I'll need a better solution if we were to show it again.
  1. We had to coach people through a lot of the critical path. I honestly think they would figure it out if we left them alone, but we had a line all night and unfortunately I felt like we needed to keep things moving. I hope we can get the game in the hands of some youtubers to see how they play and if they figure things out without any help.
  1. Many players struggled with the basic literacy of interactions in VR. For example, grabbing and tossing the blocks in the first tutorial room. People want to point at them and not actually reach out and grab. On the other hand, those with experience playing VR games had no issues. It's interesting. It's true we don't *need* interactions to map closely to reality in VR, but for this game, as a horror game about peeing in a bathroom, I feel that the more realistic physical simulation helps the themes of the game. You feel more immersed, the act of actually physically putting your head in a toilet is much more immersive than "press A to dip head in toilet."
  1. Many women played. I think we got a handful of folks who were actually just there to see a movie. Much more diverse players than any of our previous games we've showed there! It could be the VR, it could be the awesome poster, it could be that we were in the front by the concession stand and not in the back room. 
  1. Many people (everyone?) wanted to pee on the demon. I'd love to add that. It would be neat to beat him back and then flush him, but that's a much more complicated sequence than just flushing. Perhaps it would be enough just to have him react to being peed on.
  1. One tester noticed the dumb red valve under the toilet that was part of the toilet art. I had thought about trying to change the material but postponed it for higher priority stuff and then forgot about it. It would be good to have a consistent visual language for all of the interactive objects. 
  1. Some folks wanted to try the sink. Many made comments about what happens if you don't wash your hands. I think that's a great idea, I had thought previously about somehow judging the player for not washing :) I think it could tie into the jump scare at the end when you open the door. Maybe good and bad endings based on that, lol.
  1. I think the roll of toilet paper business cards were a success, but more people took photos than toilet paper squares.
  1. I think the judges had some criticism that it was more of an "experience" than a game. It reminds me of an early conversation I had with Vic where he was thinking about "how to make it a game." I understand, but I don't really want it to be much more of a game than it is. I think it's more of an escape room / simulation than a mechanics / system heavy replayable game. I think it's OK because I have no need to make 10 hours of content for any commercial reason. I'm fine with 5-10 minutes.
  1. There was also some feedback about the face to black upon entering the portal. I think some didn't understand that once the world faded black you had to keep going deeper into the toilet to get to the inner world. I like the idea of a transition, but maybe, usability-wise (which I do think is #1 in most cases), it's better to just instantly pop into the portal inner world.
  1. People also wanted to aim the pee. I think the easiest solution is the analog stick, which is part of why I moved the feature to that control. But I didn't have the time to add good aiming. It would be something to add if I revisit the project.
  1. I had a couple of people talk about using render textures and cameras to get a fancier portal effect, like in the game Portal. I agree this would be cool. But I was concerned about trying it in VR on mobile (performance, etc.). In the end, it is a bell and whistle that I didn't want to sink a bunch of time into chasing if it wasn't certain to pay off, especially since I literally finished the game about 10 minutes before the show 😉 

# 12/7/2019
* I decided to do some revisions / additions based on playtest feedback, even though I wanted to be done with the project after the show. Essentially, I want to add more interactivity (the things that look interactive should be interactive). I'd love to get the demon interactive with the pee, but that one is going to be hard.
* The other big thing is that everyone wanted to aim the pee, so I'm going to take a stab at that.
* Finally, I got the obi fluid thing on sale, so I'm going to try incorporating it. I'm very concerned about performance, plus I think I'll have to rework the way that collision is detected with particles. But I do believe it will enhance immersion quite a bit to have realistic fluid physics.
* Another idea I have is a "score."
  1. Did you remember to shut the bathroom door before peeing?
  1. How much pee went in the toilet vs not in the toilet
  1. Time to solve the puzzle / beat the game (playtime)
  1. Did you wash your hands?
  1. Did you turn the sink back off?
* Based on the score, I could have an alternative ending (jump scare when you open the door or not). 
* I could show the user their score and possibly let them share it somehow. Maybe create a leaderboard. This is a lot of work so I don't know if I'll ever get there. But I think the game has a lot of potential for people to want to stream it and share it. So devices to play that up would be good.

# 12/14/19
* I got the sink and hand dryer working, and made the dumb valve everyone tried to mess with just come off in your hand and start spewing gunk.
* I spent a few hours on the obi fluid physics stuff, but I don't think I can get the performance to where it needs to be for quest. Sadly, I'm going to have to drop this premise for now at least.

# 12/21/19
* I have some time to work on the game before I show it to some friends and family over the holidays.
* I also want to try and get it hosted on side quest before break is over. There may be a lot of new quest owners looking for a dumb free game.
* I still think the last piece of the puzzle is scoring / achievements to add some replayability and more cause to share playthroughs.
* I was thinking about the [awards in Goldeneye](https://goldeneye.fandom.com/wiki/Awards). That was always fun, in that some of them were not necessarily related to winning, and it gave all the players a bit of suspense and mystery and reward at the end of a match.
 * I'd also like to work on improving the visuals and allowing you to interact more with the demon. I won't have time for all of that now.
* Oh the other easy thing I want to do is make the hitboxes on some of the interactive objects larger. Or perhaps just make the hitbox on the player's hands larger (that way I don't need to worry about things looking weird when interacting with a hitbox larger than the physical representation of the object. For example, pee hitting six inches above the visual of the toilet, etc.).