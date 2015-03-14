The title might be a bit of a mouthful, but hopefully this tutorial will be fairly straightforward to follow. If you're reading this, I assume it's because when you recover a vessel directly to storage, something isn't being "reset" to a logical and/or functional state. If that's not your issue, make a post on [the forum](http://forum.kerbalspaceprogram.com/threads/92377-0-90-Kerbal-Construction-Time-1-1-2-%2812-27-14%29-Unrapid-Planned-Assembly) and someone (probably me, magico13) will get back to you and try to help (or make a new issue on the Github Issue Tracker).

For this tutorial I will walk you through adding support for resetting RealChute parachutes to a functional state. These should already be reset properly by default, so if that isn't the case then you should post on the forum/issue tracker, but for now let's assume they aren't reset. KCT provides a file that's generated the first time you recover a vessel to storage that allows you to easily add new MODULEs to be reset, called KCT_ModuleTemplates.cfg. That's where we'll be putting our template MODULE, but first let's outline the steps for adding a new MODULE.

1. Figure out which MODULE needs to be reset. For this example, it is the RealChuteModule.
2. Determine what values need changed. You can just copy a "pristine" MODULE as the template, but the fewer things we change, the better. For our example there are several things that need reset, including a ConfigNode called PARACHUTE and its values.
3. Add the MODULE to the KCT_ModuleTemplates file and verify it works.

The hardest step is figuring out what values need to be reset, but I'll show you how to figure that out. For all of these steps, you may want to test in a new sandbox save, with reconditioning disabled and a very low Overall Multiplier (like, 0.0001). We need build times, but really low ones will make things easier.

Construct a minimalist ship that you can use to test the thing you want reset and SAVE THE SHIP (image 1). For the RealChute example, I've constructed the ship below out of an RC cone chute, mk1 pod, and a fuel tank+LV909. Build and launch this, activating whatever parts need to be reset (in this case, the parachute, image 2), then recover it through the KCT window (image 3). "Edit" the recovered ship (image 4), RENAME IT, and save the edited ship (image 5). This is very important, as this gives us the "before" and "after" versions of the ship and lets us see what needs reset.

Image 1:
![Image 1](http://i.imgur.com/EWaD4GS.png)

Image 2:
![Image 2](http://i.imgur.com/v2zSy6E.png)

Image 3:
![Image 3](http://i.imgur.com/WhE21s8.png)

Image 4:
![Image 4](http://i.imgur.com/9Y46WXL.png)

Image 5:
![Image 5](http://i.imgur.com/y1dEKWe.png)

Open the "before" craft file and the "after" craft file in your favorite editor (notepad++ or sublime text are recommended, but notepad/wordpad may work). Find the MODULE that needs reset (this can be tricky, but they're usually named logically. In our case, we want to reset a RealChute Parachute, so a search for "realchute" usually takes us to the "RealChuteModule") in the before and after craft files. Below I've posted the before and after for the RealChuteModule. We'll compare the two and figure out what's changed, because we want the "after" to look like the "before".

**BEFORE**
````
MODULE
{
	name = RealChuteModule
	isEnabled = True
	caseMass = 0.04
	cutSpeed = 0.5
	timer = 0
	mustGoDown = True
	deployOnGround = False
	spareChutes = 5
	initiated = True
	wait = True
	armed = False
	oneWasDeployed = False
	staged = False
	launched = False
	chuteCount = 5
	PARACHUTE
	{
		material = Nylon
		preDeployedDiameter = 2.5
		deployedDiameter = 50
		minIsPressure = False
		capOff = False
		minDeployment = 30000
		minPressure = 0.01
		deploymentAlt = 700
		cutAlt = -1
		preDeploymentSpeed = 2
		deploymentSpeed = 6
		time = 0
		parachuteName = RC_triple_canopy
		baseParachuteName = RC_triple_canopy
		capName = cone
		preDeploymentAnimation = RC_triple_chute_semi_deploy
		deploymentAnimation = RC_triple_chute_full_deploy
		forcedOrientation = 0
		depState = STOWED
	}
}
````

**AFTER**
````
MODULE
{
	name = RealChuteModule
	isEnabled = True
	caseMass = 0.04
	cutSpeed = 0.5
	timer = 0
	mustGoDown = True
	deployOnGround = False
	spareChutes = 5
	initiated = True
	wait = True
	armed = False
	oneWasDeployed = True
	staged = False
	launched = False
	chuteCount = 5
	PARACHUTE
	{
		material = Nylon
		preDeployedDiameter = 2.5
		deployedDiameter = 50
		minIsPressure = False
		capOff = True
		minDeployment = 30000
		minPressure = 0.01
		deploymentAlt = 700
		cutAlt = -1
		preDeploymentSpeed = 2
		deploymentSpeed = 6
		time = 96.2850604
		parachuteName = RC_triple_canopy
		baseParachuteName = RC_triple_canopy
		capName = cone
		preDeploymentAnimation = RC_triple_chute_semi_deploy
		deploymentAnimation = RC_triple_chute_full_deploy
		forcedOrientation = 0
		depState = CUT
	}
}
````

I've removed the "EVENTS" and "ACTIONS" segments from this example to save space, but they should be identical or nearly identical anyway. We can see that in the "MODULE" section "oneWasDeployed = False" has changed to "oneWasDeployed = True", so we'll want to fix that in our template. In the PARACHUTE section, several things are different: "capOff", "time", and "depState" have all changed and will need reset. Therefore, our template now looks like this:

**Final Template**
````
MODULE
{
    name = RealChuteModule
    oneWasDeployed = False
    PARACHUTE
    {
        capOff = False
        time = 0
        depState = STOWED
    }
}
````

If we add that to the end of the KCT_ModuleTempates.cfg, then the next time we recover and relaunch the craft the parachute will be ready to go. You can see this in the "before" and "after" pictures below.

![Before and After](http://i.imgur.com/qGsFpFN.png)

**Final Thoughts**

This should work for any MODULE, but you should try not to reset more than what is necessary. Part of the point of recovering to inventory is that parts aren't being replaced, they're the same exact ones that were used before. If you want a pristine craft, recover the craft normally and build a new one, don't just move the craft into storage. As such, we make no effort in the above example to replenish the remaining spare chutes, or change any other parameters that aren't necessary for basic functionality. You can always remove the part during editing and place a new one from the part catalog if you want to replace specific parts with fresh copies.

If you've got any questions or need any help, post on the forum! The more detail you provide, the more help we can be. If you include before and after craft files, we can help you identify the MODULEs and values that need reset.