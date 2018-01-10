This guide shows how to get the engine up and running on a windows pc.

# Summary

1. Install prerequisite software
2. Clone the engine git project
3. Open Engine.sln and build all projects
4. Run the resource pipeline
5. Run the game

# Detailed Guide

## 1 - Prerequisites

The following software must be installed prior to compiling the engine: 

- Visual Studio 2017
- Windows SDK 10.0.15063.0

The Windows SDK can be downloaded using the Visual Studio 2017 installer, either when first installing Visual Studio or by choosing to "Modify" Visual Studio 2017 from the "Add or Remove Programs" page. The project is only tested with version 10.0.15063.0, as this is the version used on the HPG lab computers.

## 2 - Cloning the project

Clone the engine git project in the normal way.

> git clone git@gitlab.com:gatling-games/engine

## 3 - Building the solution

After cloning the project, open Engine.sln in Visual Studio 2017.
Ensure the build is set to Release mode and 64 bit. Then compile all projects using Build / Rebuild Solution from the top menu.

## 4 - Running the Resource Pipeline

The resource pipeline is used to convert source assets, such as textures and meshes, into game-ready binary formats that are read at run time.

The resource pipeline is fully integrated into the editor. To run it, simply run the editor application. The Resources/ folder is scanned for changed source resources whenever the editor application is started or it window gains focus.

The binary forms of assets can be found in Build\Resources. The file names are formed from each resource ID, computed by hashing the path to the source resource file.

## 5 - Running the game

You can now run the game by launching the Game project within Visual Studio or by running the following command from the project root directory:

> Build\x64Release\Game\Game.exe
