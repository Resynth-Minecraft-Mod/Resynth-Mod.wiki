
***

# **This is the old wiki!**
This wiki is out of date, incomplete, not maintained
and quite ugly. Here is the new wiki:
https://resynth-minecraft-mod.github.io/pages/wiki/home.html

***

# Mineral Soil
### The mods farmland block.

All Resynth plants do **NOT** grow on vanilla farmland. Instead, they grow on Mineral Soil. Mineral Soil
is created by right clicking dirt/grass with a Mineral Hoe.

Unlike normal farmland, each Mineral Soil block has a value associated with it called the "Mineral Content Level".
This value is a percentage ranging from 1.0% to 50.0%. When placed Mineral Soil begins with a Mineral Content Level
of 1.0% and can only be increased by right clicking the block with either Mineral Rocks (1% increase _configurable_) or Dense Mineral Rocks (x9% increase over Mineral Rocks). 

The Mineral Content Level affects how fast the plant on top the block grows. Plants will grow **extremely slowly**
with low Mineral Content Levels (below 25%).

When broken, the Mineral Soil block drops a dirt block and a Mineral Crystal along with the amount of Mineral Rocks added to the block. **With some configuration settings you may lose 1 Mineral Rock when breaking the block.**

## The specifics of how the mineral content level affects plant growth

The Mineral Content Level can be thought of as the chance of a random tick actually having an effect. i.e. a plant with a  Mineral Content Level of 1% will only grow in every 100 random ticks (1% of the time) and a plant with a Mineral Content Level of 50% will grow roughly every second random tick (50% of the time). **The above is only partly true! This value is only partly responsible for plant growth times.** All plants have their own specific growth chance that will only be determined (to be true or false based on the plants specific growth chance) afterwards **IF** Mineral Content chance determination allows the plant to grow.