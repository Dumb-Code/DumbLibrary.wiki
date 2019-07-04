## Entity Component System
This going to be a very basic overview of the DumbLibrary implementation of an Entity Component System, and how to use it.

To begin, let's iterate through what an **Entity Component System**, or **ECS** for short, actually is: 
In short, ECS is an architecture used to distribute properties to entities. It has two main parts: A **Component**, and a **System**. A component is the property itself. For example: Metabolism or a certain AI. While, a system is what makes changes to the corresponding component. Not every component needs a system, but every system needs a component. In DumbLibrary, the systems are ran every tick to update the components.

If you're interested in reading more about ECS, [click here for the wiki article](https://en.wikipedia.org/wiki/Entity_component_system).

#### Implementation
Let's walk through a very basic implementation of a component and system. For this example, I'm going to use the metabolism [component](https://github.com/Dumb-Code/DumbLibrary/blob/master/src/main/java/net/dumbcode/dumblibrary/server/entity/component/impl/MetabolismComponent.java) and [system](https://github.com/Dumb-Code/DumbLibrary/blob/master/src/main/java/net/dumbcode/dumblibrary/server/entity/system/impl/MetabolismSystem.java).

To begin, you must have the entity you want to support components on extend the class **ComposableCreatureEntity**. This class extends the EntityCreature class and just makes things a little easier for you. If you really want, you can just implement the **ComponentWriteAccess** interface and add your own implementation.

After that you're ready to make your first component. 
```java 
public class MetabolismComponent implements FinalizableComponent {
    
    public int food;
    public int water;

    public int foodRate;
    public int waterRate;

    public FeedingDiet diet = new FeedingDiet();
    public int foodSmellDistance;
    @Override
    public NBTTagCompound serialize(NBTTagCompound compound)
    {
        compound.setInteger("food", this.food);
        compound.setInteger("water", this.water);

        compound.setTag("diet", this.diet.writeToNBT(new NBTTagCompound()));
        return compound;
    }

    @Override
    public void deserialize(NBTTagCompound compound)
    {
        this.food = compound.getInteger("food");
        this.water = compound.getInteger("water");

        this.diet.fromNBT(compound.getCompoundTag("diet"));
    }

    @Override
    public void finalizeComponent(ComponentAccess entity) {
        if(entity instanceof EntityLiving) {
            EntityLiving living = (EntityLiving) entity;
            living.tasks.addTask(2, new FeedingAI((EntityLiving) entity, this));
            living.tasks.addTask(2, new DrinkingAI((EntityLiving) entity, this));
        }
    }

    @Accessors(chain = true)
    @Setter
    public static class Storage implements EntityComponentStorage<MetabolismComponent> {

        // Max Food and water that the entity can have.
        private int maxFood;
        private int maxWater;
        // Rate that the food and water decrease every second
        private int waterRate = 1;
        private int foodRate = 1;

        private int distanceSmellFood;

        private FeedingDiet diet = new FeedingDiet(); //todo serialize

        @Override
        public MetabolismComponent construct() {
            MetabolismComponent component = new MetabolismComponent();
            component.food = this.maxFood;
            component.water = this.maxWater;
            component.waterRate = this.waterRate;
            component.foodRate = this.foodRate;

            component.foodSmellDistance = this.distanceSmellFood;

            component.diet = this.diet;
            return component;
        }

        @Override
        public void readJson(JsonObject json) {
            this.maxFood = json.get("max_food").getAsInt();
            this.maxWater = json.get("max_water").getAsInt();
            this.waterRate = json.get("water_rate").getAsInt();
            this.foodRate = json.get("food_rate").getAsInt();

            this.distanceSmellFood = json.get("food_smell_distance").getAsInt();
        }

        @Override
        public void writeJson(JsonObject json) {
            json.addProperty("max_food", this.maxFood);
            json.addProperty("max_water", this.maxWater);
            json.addProperty("water_rate", this.waterRate);
            json.addProperty("food_rate", this.foodRate);

            json.addProperty("food_smell_distance", this.distanceSmellFood);
        }
    }

}
```


