# Why does this exist?
I wish to fill a hole in this area of Fabric modding. I'm going to make a list outlining why all the other main config libraries don't really achieve anything.

- [Cloth Config](https://github.com/shedaniel/cloth-config) - **It's stale.** Shedaniel (dev of cloth), has clarified that they are likely not going to add any more features. They don't want to touch it.
- [SpruceUI](https://github.com/LambdAurora/SpruceUI) - **It isn't designed for configuration.** In this essence the design feels cluttered. Further details available in [this issue](https://github.com/isXander/Zoomify/issues/85)
- [MidnightLib](https://github.com/TeamMidnightDust/MidnightLib) - **It's mostly bloat and doesn't have a focus on config.** This library includes other unwanted features such as cosmetics.
- [OwoLib](https://github.com/wisp-forest/owo-lib) - **It's content focused.** Like MidnightLib, it does a lot of other things as well, adding to the size.

As you can see, there is a drawback with all of them, this is where YetAnotherConfigLib comes in...

# How is this better?
YACL has the favour of hindsight. Whilst developing this fresh library, I can make sure that it does everything right:

- **It's just a config library.** YACL contains no other features, just config screen generation.
- **It's lightweight.** YACL leaves managing your config up to you, it doesn't contain an alternative to [AutoConfig](https://shedaniel.gitbook.io/cloth-config/auto-config) or similar. (Can be paired with my other library, [Settxi](https://github.com/isXander/Settxi), for this feature)
- **Easy API.** YACL takes inspiration from [Sodium](https://github.com/CaffeineMC/sodium-fabric)'s internal configuration library.
- **It is styled to fit in Minecraft.** Unlike [Sodium](https://github.com/CaffeineMC/sodium-fabric)'s configuration screen, YACL's GUI is designed to fit right in.
