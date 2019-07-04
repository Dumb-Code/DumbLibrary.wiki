## Entity Component System
This going to be a very basic overview of the DumbLibrary implementation of an Entity Component System, and how to use it.

To begin, let's iterate through what an **Entity Component System**, or **ECS** for short, actually is: 
In short, ECS is an architecture used to distribute properties to entities. It has two main parts: A **Component**, and a **System**. A component is the property itself. For example: Metabolism or a certain AI. While, a system is what makes changes to the corresponding component. Not every component needs a system, but every system needs a component. In DumbLibrary, the systems are ran every tick to update the components.

If you're interested in reading more about ECS, [click here for the wiki article](https://en.wikipedia.org/wiki/Entity_component_system).

#### Component Implementation
Let's walk through a very basic implementation of a component. For this example, I'm going to use the idea of our metabolism [component](https://github.com/Dumb-Code/DumbLibrary/blob/master/src/main/java/net/dumbcode/dumblibrary/server/entity/component/impl/MetabolismComponent.java).

To begin, you must have the entity you want to support components on extend the class **ComposableCreatureEntity**. This class extends the EntityCreature class and just makes things a little easier for you. If you really want, you can just implement the **ComponentWriteAccess** interface and add your own implementation.

After that you're ready to make your first component. This is what a basic component looks like:
```java 
public class MetabolismComponent implements FinalizableComponent {
    
    @Override
    public NBTTagCompound serialize(NBTTagCompound compound) {
       return null;
    }

    @Override
    public void deserialize(NBTTagCompound compound) {
    }

    @Override
    public void finalizeComponent(ComponentAccess entity) {
    }
}
```
**Note** that the component class doesn't have to implement FinalizableComponent and may instead implement EntityComponent. FinalizableComponent implements EntityComponent and adds a method that will be called on the compontents initialization.

