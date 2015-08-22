The update procedure for pyfa is mostly automatic: we gather the data we need from the cache, compile it into a SQLite database, and then compare the information to the current release to get a diff. However, due to legacy reasons, pyfa does not currently compile the effect information needed to understand how one item affects another.

To work around this limitation of the engine, we have python files that define the various effects used in pyfa. These files can be found in `eos/effects` directory. Each file represents one effect, and can have multiple modifications contained within. Any time a new effect is introduced into the game - usually with a new item or balance pass - or when an effect is changed (rare), we must reflect this information in the effects directory. Writing effects is a straightforward process once you get the hang of it. Even though they are written in python, it should be easy for anyone to create or modify one.

### Example: Webifier

Lets take a look at a simple effect, the `decreaseTargetSpeed` effect used on Webifiers.

    type = "active", "projected"
    def handler(fit, src, context):
        if "projected" not in context:
            return
        fit.ship.boostItemAttr("maxVelocity", src.getModifiedItemAttr("speedFactor"),
                               stackingPenalties = True)

We first define the type. I will let the comments in the source describe this:

> The type of the effect, automaticly fetched from effects/<effectName>.py if the file exists.
>
> Valid values are:
> "passive", "active", "projected", "gang"
>
> Each gives valuable information to eos about what type the module having
> the effect is. passive vs active gives eos clues about wether to module
> is activatable or not (duh!) and projected and gang each tell eos that the
> module can be projected onto other fits, or used as a gang booster module respectivly

Then we have our handler, which every effect must have. This is what is called when the effect is activated. The passed values are:

* `fit`: the fit that we are dealing with, which is usually the fit you are working on. If the effect is being called in a projected or gang context (discussed below), then this points to the target fit.
* `src`: the source item that is calling this effect. In this case, it is the Web module
* `context`: A tuple. Tells us the context in which we are calling the effect. Values usually contain the type of object the source is, such as `module`, `implant`, `drone`, etc. However, additional context is also injected, such as `gang` if the effect is being called on gang members, or `projected` if the effect is being called on projected fits. This usually helps to determine the path we take. There are some instances when multiple items use the same effect (and implant giving the same kind of bonus as a module, for instance), in which case we may need to alter the logic a bit to properly implement the effect.

In our example, when this effect is run on our local fit, the context will simply be `('module',)`. If we project it, it will be `('module','projected')`. And this leads into the next bit: if we are not considering this effect as being projected, then simply return and do not perform the modification. Why?

This effect should only be applied to projected entities. When we are running this effect for our local ship, `fit` would point to our ship, and without that bit of logic, we would decrease the speed of our own ship. You can try this out by removing the if conditional and fitting a web to your ship. As you can see, context's are very important.

The next item to discuss is the modification itself. There are two main ways to do this: direct item modification, or filtered item modification.

Direct item modification is what we perform with the web effect. We are directly modifying the target ships (`fit.ship`) `maxVelocity` attribute with the Web's `speedFactor` attribute. And the modification that we are making is `boostItemAttr` (which basically turns the `speedFactor` attribute into a percentage that is applied to the targets `maxVelocity`). This effect is also stacking penalized, hence the addition of that argument.

And that's it for that effect. It would behoove you to take a look at various effects and see the variety, and get a feel for how it works with other modules.

runtime example: https://github.com/DarkFenX/Pyfa/commit/95bf1039c0b5a33303be903c862b5c1422341ef5
        