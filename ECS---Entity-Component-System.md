## Entity Component System
This going to be a very basic overview of the DumbLibrary implementation of an Entity Component System, and how to use it.

To begin, let's iterate through what an **Entity Component System**, or **ECS** for short, actually is: 
In short, ECS is an architecture used to distribute properties to entities. It has two main parts: A **Component**, and a **System**. A component is the property itself. For example: Metabolism or a certain AI. While, a system is what makes changes to the corresponding component. Not every component needs a system, but every system needs a component. In DumbLibrary, the systems are ran every tick to update the components.

If you're interested in reading more about ECS, [click here for the wiki article](https://en.wikipedia.org/wiki/Entity_component_system).

#### Implementation
Let's walk through a very basic implementation of a component and system. For this example, I'm going to use the metabolism [component](https://github.com/Dumb-Code/DumbLibrary/blob/master/src/main/java/net/dumbcode/dumblibrary/server/entity/component/impl/MetabolismComponent.java) and [system](https://github.com/Dumb-Code/DumbLibrary/blob/master/src/main/java/net/dumbcode/dumblibrary/server/entity/system/impl/MetabolismSystem.java).


