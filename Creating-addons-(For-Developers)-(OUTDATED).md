THIS PART IS OUTDATED! I'm currently working on remaking this tutorial for 2.0 version! Thank you for your patience :)

Starting from update 1.3, you can make your own addons for this mod!

All you need is:

1) [MCreator app](https://mcreator.net/about) with ["attributes" plugin](https://mcreator.net/plugin/93380/plugin-damage-source-plugin-forge-1192) instaled
2) Some time and patience


After creating a new workspace in mcreator, you need to create 2 things: an item (your life crystal) and a procedure (which will add functionality to your life crystal)

Here's an example:

![Screenshot 2024-12-27 093549](https://github.com/user-attachments/assets/4453527b-f6f7-41e5-befd-0299afdc2fe3)


We'll start with the life crystal.

1. Add a texture: (example texture bellow)

![example texture](https://github.com/user-attachments/assets/d562851a-defc-4836-9f64-703f55131c50)

2. Make sure that highlighted stuff matches with yours:

![Screenshot 2024-12-27 094238](https://github.com/user-attachments/assets/9c963c5b-7511-43fe-a547-ed2129e8392b)

Now we'll make a procedure:

3. Copy the procedure from the image: (you can also install the procedure file from the github releases)
![Screenshot 2024-12-30 143148](https://github.com/user-attachments/assets/e88777ba-e314-4d0c-8955-bfe2ccf546ec)
Instead of the hash symbol you need to use number from 1 to 50: (if you use other numbers the healthbreaker won't be able to reset the crystal)

You can also add your own changes to the procedure. (For example: a condition required to use the life crystal)

4. Attach the procedure to the life crystal: (In life crystal's triggers)

![Screenshot 2024-12-27 094551](https://github.com/user-attachments/assets/69a9d073-bd95-4cc2-9cf0-1611b316546a)

Congrats! Now you have a working life crystal!

5. When finished making addon, go to workspace settings - external APIs and add mod dependencies as mod ids: ("life_crystals" and other ids if needed)

![Screenshot 2024-12-27 101543](https://github.com/user-attachments/assets/70d50607-f29b-4aaf-9bf1-f147c030158a)
