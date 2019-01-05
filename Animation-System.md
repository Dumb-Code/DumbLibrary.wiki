## Getting started
To get started with the animation system, you'll first need a base .tbl (tabula) file. Ideally the file should be in an idle position. You'll also need all the diffrent poses as individual models, and a json to define them. The json should be defiened as followed:
```json
{
  "version": 0,
  "poses": {
     POSES HERE
  }
}
```
ignore the `POSES HERE` for now, as that is going to come into play later
## Getting started - Codewise
Now, going into the code, you'll need a list of `Animation`s, and also a way to get `AnimationInfo` from that animation. The easiest way I find to do this, is to create an enum class like the following:
```java
public enum EnumAnimation implements AnimationInfo {
    IDLE(false, false, false),
    ATTACKING(false, false, true),
    SLEEPING(true, false, true);
    //More Animations Here
    private Animation animation;
    private boolean hold;
    private boolean doesBlockMovement;
    private boolean useInertia;

    EnumAnimation(boolean hold, boolean blockMovement, boolean useInertia) {
        this.hold = hold;
        this.doesBlockMovement = blockMovement;
        this.useInertia = useInertia;
    }

    public Animation get() {
        if (this.animation == null) {
            this.animation = Animation.create(-1);
        }

        return this.animation;
    }

    public boolean shouldHold() {
        return this.hold;
    }

    public boolean doesBlockMovement() {
        return this.doesBlockMovement;
    }

    public boolean useInertia() {
        return this.useInertia;
    }
}
```
You'll now need a few helper methods, some of which will translate into `Functions`. You'll need one for getting the list the names of the Animations, a way of getting the AnimationInfo from the Animation, and a way of getting the Animation from a String. the list of names, and the Animation -> String HAVE to be linked, as they are directly related. ie all the names in the list, cannot return null when the Animation -> String method is called. The Animation -> String method should also be case sensitive.   
Going back to the json at the start with the `POSES HERE`, you should define the poses by the string name, then have a json array linked to that string name, with the each object in the array specifying a location and a time for the pose. ie if your list of names consists of `idle` and `attacking` the json should look somthing like this:
```json
"idle": [
  {
    "pose": "idle",
        "time": 20
  }
],
"attacking": [
    {
        "pose": "eating_1",
            "time": 5
    },
    {
        "pose": "eating_2",
            "time": 2
    }
]
```
The previous json mean that the animation idle, has only 1 pose, while `attacking` has 2, and therefore when the attacking animation is played, the fist pose `eating_1` will play for 5 ticks, then `eating_2` for 2 ticks. Full example [here](https://github.com/JurassiCraftTeam/JurassiCraft2/blob/master-1.12.2/src/main/resources/assets/jurassicraft/models/entities/coelacanth/adult/coelacanth_adult.json)   
The easiest way in my eyes of doing this, is to add the following methods onto your `EnumAnimations` class:
```java
public static Collection<String> getNames() {
    List<String> list = Lists.newArrayList();
    for (EnumAnimation animation : values()) {
        list.add(animation.name().toLowerCase(Locale.ROOT));
    }
    return list;
}

public static EnumAnimation getAnimation(Animation animation) {
    for (EnumAnimation animations : values()) {
        if (animation.equals(animations.animation)) {
            return animations;
        }
    }

    return EnumAnimation.IDLE;
}

public static Animation fromName(String name) {
    EnumAnimation animation = IDLE;
    for (EnumAnimation animations : values()) {
        if(animations.name().equalsIgnoreCase(name)) {
            animation = animations;
        }
    }
    return animation.get();
}

public Animation get() {
    if (this.animation == null) {
        this.animation = Animation.create(-1);
    }
    return this.animation;
}
```
Once that enum class is set up (should look somthing like [this](https://github.com/Dumb-Code/ProjectNublar/blob/d969dcba13a3ab75cf0d3595e76446d3f8a06b49/src/main/java/net/dumbcode/projectnublar/client/render/dinosaur/EnumAnimation.java)), you'll need to have a way of storing the `ModelContainer`.   
If your entity has only one "type" (will only need one animator for every growth stage) then you can just store it static, otherwise you'll have to have some sort of way of putting and getting the data from the entity. Once you've got a way of storing the `ModelContainer`, when the `ModelRegistryEvent` is fired, you'll need to set the ModelContainer. The constructor for ModelContainer is quite bulky, so ill explain what all of the parameters do.   
* ResourceLocation regname - The resource location giving infomation about where the model is located. The main json should be under the following location: `"models/entities/" + regname.getResourcePath() + "/" + growthStageLowerCase + "/" + mainModelName`, with `growthStageLowerCase` being the lower case version name of the current growth stage, and `mainModelName` being taken from another parameter, `mainModelMap`
* List<GrowthStage> growthStages - A list of acceptable growth stages. If the queried GrowthStage is not in the list, then it will default to `GrowthStage.ADULT`   
* Map<GrowthStage, String> mainModelMap - A map containing the locations of the main models, with the keys being GrowthStages
* Collection<String> allAnimationNames - As mentioned before, we'll need a list of all animation names, and this is where it gets used. Once we have a list of every animation name, this part is case sensitive, and is used to get the overrides from the json. If you've done it how I suggested to, all you will need to do here is do `EnumAnimation.getNames()`
* AnimatorFactory factory - The factory for creating the `EntityAnimator` ideally, it should be just `EntityAnimator::new` (or whatever other animator class you're using)
* Function<String, Animation> animationGetter - Used to get the animation from the string. Was mentioned before, if you've done it how i suggested, all you would need to do so `EnumAnimation::fromName`
* Animation defaultAnimation - the default animation. Should really be a idle pose, or somthing similar
* Function<Animation, AnimationInfo> animationInfoGetter - getter for the AnimationInfo, was mentioned before, if done how I suggested, then it should be `EnumAnimation::getAnimation`
* PoseHandler.AnimationPassesFactory... factories - An array of animation passes factories, used to create AnimationPasses. Like the AnimatorFactory, it is designed so it should be used like `AnimationPass::new` (again, with whatever other animation pass class you decide to use)   
### Setting up the Renderer class
Now to get the dinosaur objects to acutally render, you'll need to call `RenderingRegistry.registerEntityRenderingHandler`, the `IRenderFactory` should be a factory creating a new instance of `AnimatableRenderer`. The constructor info is as followes:
* RenderManager renderManagerIn - Standerd vanilla stuff
* Function<T, ModelContainer> modelContainerGetter - used to get the model from the entity. You should have already written a way of saving/writing the `ModelContainer` already.
* Function<T, ResourceLocation> textureGetter - used to get the ResourceLocation of the texture that should be used to render the mob
