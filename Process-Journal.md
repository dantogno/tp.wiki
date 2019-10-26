# 10/21/2019
![](https://i.imgur.com/Bc1d0sF.gif)
* I made this gif as a sort of proof of concept or mood piece. This uses plain old particle effects from Unity's particle sample pack. https://assetstore.unity.com/packages/essentials/tutorial-projects/unity-particle-pack-127325
* Sadly this won't work in LWRP without fixing the shaders by hand, as far as I know.
* Also, I investigated fluid simulation in Unity. This seems to be the best bet: https://assetstore.unity.com/packages/tools/physics/obi-fluid-63067
  * Unfortunately, this will not work in LWRP either :(
* So it's looking like built-in renderer for this project. The downside to this, in theory, is worse performance and no shader graph.
# 10/24/2019
* Was able to get Unity samples working on the Oculus Quest. Turns out Android dev is much easier post Unity 2019, as the JDK / Android SDK can be automatically downloaded and configured in Unity Hub. That's great!
# 10/26/2019
* Initial project repo creation. I have a bit of a backlog of design conversation I can fill in, mainly reflecting conversation I posted on a Slack server to get feedback from trusted collaborators.