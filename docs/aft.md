---
title: AFTs | The Mirin Template
---
[Back to main page](..)
# AFT (ActorFrameTexture)

An ActorFrameTexture (AFT) is an Actor which captures the layers beneath it (drawn before it), and puts the result into a texture.

Note: Socially speaking, when we refer to AFTs we also generally refer to the Sprite that inhibits the texture.

Example of setting up an AFT, starting with your layout.xml:
```xml
<Layer Type = "ActorFrame" ><children>
	<Layer Type = "Sprite" Name = "mysprite" />
	<Layer Type = "ActorProxy" Name = "PC[1]" />
	<Layer Type = "ActorProxy" Name = "PC[2]" />
	<Layer Type = "ActorProxy" Name = "PJ[1]" />
	<Layer Type = "ActorProxy" Name = "PJ[2]" />
	<Layer Type = "ActorProxy" Name = "PP[1]" />
	<Layer Type = "ActorProxy" Name = "PP[2]" />
	<Layer Type = "ActorFrameTexture" Name = "myaft" />
</children></Layer>
```

And in your mods.lua:

```lua
aft(myaft) -- Setup aft
sprite(mysprite) -- Setup sprite

-- Apply AFT to our sprite
mysprite:SetTexture(myaft:GetTexture())
```

Since we placed our AFT at the end of our layout.xml and the sprite at the bottom, the AFT will capture its own texture along with everything else above it. This causes everything inside our AFT-Sprite sandwich to have a trailing effect as shown in the image below. This way of using AFTs is what we call a "recursive AFT."

<img src = "afts/afts.jpg"/>

From here, you can move around or modify your Sprite by small amounts for interesting effects. For example, you could do one of these:

```lua
mysprite:diffusealpha(0.99) -- Trails fade away

mysprite:x(scx - 1) -- Trails move to the left

mysprite:zoom(0.99) -- Trails collapse towards the center
```

---

Along with recursive AFTs, you can also make non-recursive AFTs. You do this by placing your sprite *after* your AFT in your layout.xml, like so:

```xml
<Layer Type = "ActorFrame" Name = "MainFrame"><children>
	<!-- players, combos, judgments, your stuff here -->

	<Layer Type = "ActorFrameTexture" Name = "myaft" />
	<Layer Type = "Sprite" Name = "mysprite" />
</children></Layer>
```

In this case, `mysprite` acts as a duplicate of the screen you can move around and manipulate. This is usually what modders use to pulse the screen to the beat!

<img src = "afts/nonrecursiveaft.jpg"/>

You may notice the glaring issue of our actual Actors still beneath our non-recursive AFT. This is easily fixed by adding a black screen in-between your AFT and Sprite blocking out the real Actors. The cleanest way to do it is as such:

```xml
<Layer Type = "ActorFrame" Name = "MainFrame"><children>
	<!-- players, combos, judgments, your stuff here -->

	<Layer Type = "ActorFrameTexture" Name = "myaft" />
	<Layer Type = "Quad" InitCommand = "stretchto,0,0,SCREEN_WIDTH,SCREEN_HEIGHT;diffuse,0,0,0,1" />
	<Layer Type = "Sprite" Name = "mysprite" />
</children></Layer>
```

*What is that we added?* A Quad is simply a 1x1 pixel white square. Due to our `InitCommand`, when our Quad is loaded it is stretched to occupy the entire screen. Then using `diffuse`, it is colored black. This simple `InitCommand` gives us a nice single line solution. You can give it a `Name` if you want to modify it in your mods.lua.

Underneath the hood, the AFT is still capturing everything below it and tossing it over the black screen and into our Sprite.

From this point on, it's recommended to use [`definemod`](definemod.md) to allow manipulating the screen with [`ease`](ease.md) and [`set`](set.md). Here's a simple example:

```lua
definemod {'screenzoom', 'screenrot', function(sz, sr)
	mysprite:zoom(sz/100) -- Divide by 100 for mod amount consistency
	mysprite:rotationz(sr)
end}

-- Make sure our screen defaults to 100% zoom
setdefault {100, 'screenzoom'}

-- Pulse the screen every beat from 64-128 (inclusive)
for i = 64, 128 do
	add {i, 2, flip(outCubic), 10, 'screenzoom'}
end

-- Bob the screen as well
for i = 64, 126, 2 do
	-- Rotate to the right
	add {i, 1, bounce, 10, 'screenrot'}
	
	-- Then rotate to the left
	add {i + 1, 1, bounce, -10, 'screenrot'}
end
```

Using [`func`](func.md), you can also do `my_aft:hidden(1)` to freeze the screen and `my_aft:hidden(0)` to unfreeze it. When AFTs are hidden, they stop updating their texture.

---

Note: It's important to note that effects that use recursive AFTs are **frame-rate dependant**. With varying hardware, everyone will see different results. To make everything the same for everyone, you should cap the framerate of your AFTs.

The best way to do this is using the LimitAFT plugin. See [here](https://github.com/XeroOl/notitg-mirin-plugins/tree/master) and scroll down for instructions.

# Transparent AFTs
While normal AFTs capture everything below, they do not capture transparency. Instead, you have to set up a Transparent AFT. With multiple actors, only the transparency of what actor was drawn last is considered. 

*Warning! This type of AFT does not work on Linux operating systems, as of NotITG v4.9.1.*

To set one up, start with your layout.xml:
```xml
<Layer Type = "ActorFrame" ><children>
	<Layer Type = "Quad" InitCommand="blend,noeffect;clearbuffer,1" />
	<Layer Type = "ActorProxy" Name = "PC[1]" />
	<Layer Type = "ActorProxy" Name = "PC[2]" />
	<Layer Type = "ActorProxy" Name = "PJ[1]" />
	<Layer Type = "ActorProxy" Name = "PJ[2]" />
	<Layer Type = "ActorProxy" Name = "PP[1]" />
	<Layer Type = "ActorProxy" Name = "PP[2]" />
	<Layer Type = "ActorFrameTexture" Name = "myaft" />
	<Layer Type = "Sprite" Name = "mysprite" />
</children></Layer>
```

Now, in mods.lua:

```lua
aft(myaft)
-- EnableAlphaBuffer is actually what allows the
-- AFT to capture transparency. Then we have to recreate it
myaft:EnableAlphaBuffer(true):Recreate()

sprite(mysprite)
mysprite:SetTexture(myaft:GetTexture())
```

With this set up, whatever is in-between `myaft` and our `Quad` will get captured on a fully transparent background. Our `Quad` is what the fully transparent background is; `blend,noeffect` makes it invisible, and `clearbuffer,1` erases everything below it, including the black screen. (If you use `diffusealpha,0` or `hidden,1` instead of `blend,noeffect`, then the `clearbuffer,1` won't actually run. NotITG doesn't run the code of Actors that are hidden, but the `noeffect` blend mode doesn't count as hidden.)

A good example of when to use transparent AFTs is either for making a shader or Actor method affect only your arrows, or using them for saving resources. While `ActorProxy`s (clones of your players) can be quite resource-intensive if you draw a lot of them using a [draw function](drawfuncs.md) due to all the vertices, replacing them with a transparent AFT of a single `ActorProxy` will cut down the load and make your file perform better. However, since AFTs are 2D textures, you will lose out on depth when it comes to transformations.

Here's a comparison of a transparent AFT capturing our players versus a regular one, placing both of our sprites above the ITG2 background image, and tinting them yellow.

<img src = "afts/transafts.jpg" />