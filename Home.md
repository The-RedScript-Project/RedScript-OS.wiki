Welcome to the RedScript-OS wiki!

# **Development Rules**
---------------------
> # Use the latest build
> 1a. Make sure that everyone knows that you are working on the next build So that we don’t have two seperate versions of the same name.
> 1b. Use the most recent build (As of right now, that is 0.1.0, so use that instead of 0.0.6 or earlier)
> # Specify if you are working on the Networking side of development or on the Base side
> 2a. Version 0.1.0 is an exception, as it is the starting version of both the Networking AND the Base Versions.
> 2b. Version Naming is like this. Base v0.1.1 / Network v0.1.1
> # Make sure that you do not break the code!
> 3a. This is an exception to Rule 1. If the code in (let’s say) v0.5.2 is broken, use v0.5.1. If that has problems too, use v0.5.0. Continue going further back until the last stable build (In this case, v0.4.8.) name this v0.4.9, and then continue that way.
> 3b. If the code is completely broken, list an issue and then name the error. (If it’s the first error in development, name it (Error 1x(Version)). For Example, let’s go back to 0.5.2. If that had a game-breaking code. There should be a fix on error 1x052, so development (if in network) should circle on that while development (in base) should continue normally. When it gets fixed, the development should continue like normally. If it doesn’t, revert to the first build that is broken (v0.4.9) and try to compare it to the last stable build (v0.4.8) if you still can’t find a fix, probably ask for help on the forums :sweat_smile:
> # You can help with development in both the Base and Network Versions
> 4a. If you are on the Base Version, you can help with Networking, but just remember, the Base version is more of a consumer approach, while the Networking is more business (they will be merged for the first release, v1.0.0)
> # Do not make any apps that are inappropriate, or interfere with the main system.
> 5a. You can make games, just make sure that they are safe, and don’t have bugs.
> 5b. If one of the games has a bug, try to debug it. If it causes a problem, revert to step 3 and try to do the things that I listed there. If you do wind up fixing it, tell the creator of the game and post a release.