## Minecraft Raider

A tool for converting Tomb Raider's OBJ rooms geometry to schematics for Minecraft

## Converting Tomb Raider levels into OBJ and MTL files

Follow these steps for converting an OG Tomb Raider level or also your custom level into OBJ and MTL

- Extract the geometry from the level with my tool [PRJ2-Extractor](https://github.com/Checkm8Croft/PRJ2-Extractor)
- Convert the extracted prj2 into obj and mtl with tool [PRJ2-OBJ](https://github.com/Checkm8Croft/PRJ2-OBJ)

> If you arleady have the prj2 of your custom level, on TombEditor you can simply go to 2D view, hold CTRL+A, right click on any room and click on `Extract Rooms`

This program can run on any platform, but the Tomb Raider level conversion progress, for now must be done from Windows

## Usage

Download the app from the releases or run it manually by following the steps below

First of all run `pip3 install -r requirements.txt`

Run `python3 main.py` 

Once ran the app you'll need to select the obj, and after that, you'll find the texture assegnation window. 

Remember that the numbers are ordered by texture, e.g. 0,1; the left number is the vertical and the right one the orizontal

```
(0,1) = right of (0,0)
(1,0) = below (0,0)
```

![Tomb Raider Screen](TRScreen.jpg)
![Minecraft Screen](MCScreen.jpg)