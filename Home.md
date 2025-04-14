<p align="center">
    <img src= "https://i.imgur.com/AwMWQiX.png" width="400">
</p>

1. [What is F1Manager2024 SimHub Plugin?](#what-is-f1manager2024-simhub-plugin)
2. [What is the Plugin for?](#what-is-the-plugin-for)
3. [What Problem does the Plugin Solve?](#what-problem-does-the-plugin-solve)

## What is F1Manager2024 SimHub Plugin?

In F1 Manager 2024, the data you have at your disposition is quite limited, you can't access individual tires' wear percentages, all data is heavily rounded, which makes making strategies quite challenging.

This Plugin aims to remove that limitation.

### History of the Plugin

This plugin had troubled starts, from trying to plot the data in Python Dash, to making the data available in SimHub, and learning C# at the same time, this plugin has quite the story.

At first, it worked by reading from the data from the shared memory file in a Python Script, which uploaded this data via a proccess queue to 3 different Python files, one of them sent the data via UDP, which was sent to SimHub.

Nowadays, the C# Plugin reads the Shared Memory File directly, greatly reducing CPU usage.

## What is the Plugin for?

This plugin is for the people who don't like having data hid from them, who like having total control over the outcome of a race, like looking at raw data-sets, and want to have their own Strategies.

## What Problem does the Plugin Solve?

- Data being hidden from the player
- Other car's data not being available at all
- Data being heavily rounded by the game.

Learn more about [[How it Works]] and [[How to Use]]