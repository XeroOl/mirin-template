---
title: Polygons | The Mirin Template
---
[Back to main page](..)
# Polygons
In NotITG, and by extension NotITG's 3D renderer, OpenGL, a polygon is a massively customizable 3D geometric primative defined by its vertices. Depending on the polygon's "draw mode", these vertices are connected with lines forming edges and faces and then filled in based on vertex IDs, UV mapping, and color. You can create one with the following code in your layout.xml:

```xml
<Layer Type = "Polygon" Name = "my_awesome_polygon" />
```

You can also premptively provide a texture to the polygon:

```xml
<Layer Type = "Polygon" Texture = "epic_texture.png" Name = "my_polygon" />
```

Creating the polygon is only step one, you won't see anything just yet! There are many methods involved with making and utilizing polygons in NotITG which will be covered in order.

Note: With the way textures work in NotITG, it is recommended to use a texture that has a square resolution of 2^n, ex. 256x256, 512x512, etc. Textures that don't have these resolutions may have a lot of empty space. You may have noticed this with ActorFrameTextures while using `texcoordvelocity`!

## SetNumVertices
```lua
Polygon:SetNumVertices(count: integer)
```
Before doing anything with your polygon, you need to specify how many vertices/points the polygon has. Think about your intended shape, as the game will spit out a SystemMessage error if you use more vertices than you define here, and using less vertices than defined will leave the rest at default values which can produce ugly effects!

You can also use `Polygon:GetNumVertices()` to return the amount of vertices your polygon has.

```lua
-- "I want a triangle" --> Give the polygon 3 vertices
my_polygon:SetNumVertices(3)

-- "I want a square" --> Give the polygon 4 vertices
my_polygon:SetNumVertices(4)

-- "I want a modifiable grid of squares!" --> 4 vertices * width * height
local grid_width = 4
local grid_height = 6
my_polygon:SetNumVertices(4 * grid_width * grid_height)
```

## SetPolygonMode
```lua
Polygon:SetPolygonMode(mode: number)
```
This method determines whether or not the faces of your polygon will be filled in or not. By default, the faces of your polygon will be filled in using the default value of `0`. Using `SetPolygonMode(1)`, your polygon will instead only be drawn with lines. This is what we call a "wireframe".

## SetLineWidth
```lua
Polygon:SetLineWidth(width: number)
```
If you use `SetPolygonMode(1)` on your polygon, you can use this method to change how thick the polygon's lines are. 

By default, this caps at around `5` or so. However, you can force the lines to be as thick as you want by putting `GAMESTATE:ForceSmoothLines(0)` in your code. Be warned, this changes how the game is rendered and may produce unwanted effects!

## SetVertexPosition
```lua
Polygon:SetVertexPosition(index: number, x: number, y: number, z: number)
```
`SetVertexPosition` is used to set the positions of each vertex. Every vertex is given an index, starting at 0 and increasing up to what you have set with `SetNumVertices`. Since the index number is zero-indexed, the last vertex will always have an index of `NumVertices` minus one. 

Whilst you can set each vertex's position individually, you'll start to want using loops and math to execute your ideas more efficiently, especially for polygons with big vertex counts!

You are not limited to two dimensions, there exists a `z` parameter you can specify allowing you to create 3D shapes using your 2D faces. Make sure your ActorFrame has FOV on it using `ActorFrame:fov(x)` to let your 3D polygons truly pop! Entering the third dimension, you may also want to apply `zbuffer` to your polygon to make sure faces draw based on depth instead of draw order.

```lua
-- This example polygon will use 4 vertices
my_polygon:SetNumVertices(4)

-- This is explained in the next section!
my_polygon:SetDrawMode('quads')

-- Center polygon
my_polygon:xy(scx, scy)

my_polygon:SetVertexPosition(
    0, -- Index, starting with 0. 0 is always the first!
    -100, -- X position of vertex 0
    -100, -- Y position of vertex 0
    0 -- Z position of vertex 0
)

my_polygon:SetVertexPosition(
    1, -- Index, now we set the position of our second vertex
    100, -- X position of vertex 1
    -100, -- Y position of vertex 1
    0 -- Z position of vertex 1
)

-- And so on!
my_polygon:SetVertexPosition(2, 100, 100, 0)
my_polygon:SetVertexPosition(3, -100, 100, 0)

-- This polygon will make a square in the center of the screen.
```


## SetDrawMode
```lua
Polygon:SetDrawMode(mode: string)
```

*(For the following images, colored circles have been added indicating the positions of the vertices. A number has also been added showing the index/ID of each vertex.)*

Contrary to popular belief *(citation needed)*, polygons aren't actually one solid shape! They are made up of smaller, primative ones. Using `SetDrawMode`, you must choose between the different drawing modes provided by OpenGL. These include:

---

`triangles` - Every three vertices are connected in a closed loop. This draw mode is used by default.

Warning! For this draw mode, if your `NumVertices` count is not divisible by 3 then your game will crash! (As of NotITG v4.9.1)

<img src="polygons/triangles_draw_mode.jpg"/>

---

`quads` - Every four vertices are connected in a closed loop.

Warning! For this draw mode, if your `NumVertices` count is not divisible by 4 then your game will crash! (As of NotITG v4.9.1)

<img src="polygons/quads_draw_mode.jpg"/>

*Why is it forming hourglass shapes instead of squares in this example?* This is because we cross the diagonal going from every second vertex to the third vertex. If we wanted squares, we'd have to swap the position of every third and forth vertex.

Note: For `triangles` and `quads`, you cannot skip any vertices! Shapes are formed based on the vertex indices, not based on the vertices you modify! Skipping vertices will leave them at their default values.

---

`quadstrip` - All vertices connect to the second previous vertex, but odd-index vertices will also connect to the first previous vertex. You end up with a stack of squares in our example using this draw mode!

<img src="polygons/quadstrip_draw_mode.jpg"/>

---

`fan` - Every vertex is connected to the previous one and the very first vertex, forming a triangle. This is useful for making simple shapes like circles!

<img src="polygons/fan_draw_mode.jpg"/>

Here's what a simple polyhedron would look like with `fan` draw mode. With wireframe mode off this will be entirely filled in, which the other draw methods may not do, not to mention `fan` does it very efficiently.

<img src = "polygons/fan_polygon.jpg"/>

---

`strip` - Every vertex is connected to the previous two vertices, forming a strip of connected triangles for every vertex after the second.

<img src="polygons/strip_draw_mode.jpg"/>

---

`linestrip` - Every vertex is connected to the previous one, forming a continuous line

`SetPolygonMode` is irrelevant for this one!

<img src = "polygons/linestrip_draw_mode.jpg"/>

---

The images provided here use the following code for strictly the polygon:

```lua
-- Define dimensions of our vertex grid
local width = 2
local height = 6

-- Calculate how much vertices it will use
poly:SetNumVertices(width * height)
-- (not intended for quads, so we don't need to multiply by 4)

-- Draw in wireframe mode
poly:SetPolygonMode(1)

-- Center our polygon
poly:xy(scx, scy)

-- Set draw mode
-- This is what changes between the images !!!!!!
poly:SetDrawMode('triangles')

-- Keep track of what point we're on
local index_count = 0

-- Adjustable size variable
local size = 75

-- Create a grid of points with loops
for y = 0, height - 1 do
    for x = 0, width - 1 do

        -- Set the position of our vertices
        poly:SetVertexPosition(index_count,
            (x - (width - 1)/2) * size, -- X coordinate
            (y - (height - 1)/2) * size, -- Y coordinate
            0 -- Z coordinate
        )

        -- Increment count for next loop
        index_count = index_count + 1
    end
end
```

For the `fan` draw mode polyhedron example:
```lua
-- Define a variable letting us change our polyhedron's side count
local polyhedron_sides = 12

-- Create a circle of points with a loop
-- Subtract 1 to loop condition since for-loops are inclusive in lua 
for i = 0, polyhedron_sides - 1 do
    -- i is already our loop index, we can just use that
    
    -- math.pi*2 is one full revolution for sin and cos, multiplying it
    -- by i/polyhedron_sides will make each point equally spaced on the circle
    local theta = i/polyhedron_sides * math.pi*2

    -- Set the position of our vertices
    poly:SetVertexPosition(i,
        math.sin(theta) * size, -- X coordinate
        math.cos(theta) * size, -- Y coordinate
        0 -- Z coordinate
    )
end
```

Using polygons, you'll probably tend to use `triangles`, `quads`, and `linestrip` the most. Triangles and quadrilaterals are the most trivial to understand, visualize and use in your code. The fact that they can form multiple closed shapes in one polygon is also very useful. `linestrip` basically serves the purpose of being your fancy line tool. The other draw modes are weirder to work with and serve more specific purposes.

Note: Secretly, quadrilaterals aren't actually a thing in polygons. Under the hood they are just made up of two triangles. This is why `SetVertexColor` acts differently between vertices for draw modes that from quadrilaterals! 

## SetTexture
```lua
Polygon:SetTexture(texture: RageTexture)
```

If you didn't give your polygon a texture in layout.xml, you can use `SetTexture` to set it, or change it mid-file. `SetTexture` simply takes in what's known as a `RageTexture`. We'll need to get these by using `GetTexture` on another actor. Simply create a Sprite in your layout.xml as such:

```xml
<Layer File = "cool_texture.png" Name = "my_awesome_texture" OnCommand = "hidden,1" />
```

And then apply the texture to your polygon like this:

```lua
my_polygon:SetTexture(my_awesome_texture:GetTexture())
```

Now, you won't see anything just yet! We have our texture, but our polygon doesn't know what to do with it.

## SetVertexTexCoord
```lua
Polygon:SetVertexTexCoord(index: number, u: number, v: number)
```

Using `SetVertexTexCoord`, we can map our texture to our polygon with UV mapping. `u` and `v` represent the X and Y axis of our texture respectively, from [0, 1] starting from the top-left of the texture. For example, (`u` = 0, `v` = 0) is the top left of our texture and (`u` = 1, `v` = 1) is the bottom right of our texture.

Depending on our polygon's `DrawMode`, we can imagine UVs like cutting out shapes on our 2D texture and putting it on our 3D polygon's "faces". In the case of `quads`, we would be cutting out quadrilaterals on our texture and putting them onto each quadrilateral we make.

With `SetVertexTexCoord`, we can give each vertex these UV values. As the polygon is filled in, each face will use the UVs of its vertices to render part of our texture. For example:

```lua
-- Center our polygon
my_polygon:xy(scx, scy)

-- Setup for a square
my_polygon:SetDrawMode('quads') 
my_polygon:SetNumVertices(4)

-- Set our polygon's points to form a square
my_polygon:SetVertexPosition(0, -100, -100, 0)
my_polygon:SetVertexPosition(1, 100, -100, 0)
my_polygon:SetVertexPosition(2, 100, 100, 0)
my_polygon:SetVertexPosition(3, -100, 100, 0)

-- Note! It's important to keep in mind how we construct
-- our polygon, as our UV mapping will need to reflect it.

-- Now we can set our polygon's UVs.

-- Vertex 0 is at the top-left of our square,
-- so map it to the top-left of our texture.
my_polygon:SetVertexTexCoord(
    0, -- Vertex index
    0, -- U value / X-position of texture
    0  -- V value / Y-position of texture
)

-- Vertex 1 is at the top-right of our square,
-- so map it to the top-right of our texture.
my_polygon:SetVertexTexCoord(
    1, -- Vertex index
    1, -- U value / X-position of texture
    0  -- V value / Y-position of texture
)

-- And so on and so forth.
my_polygon:SetVertexTexCoord(2, 1, 1)
my_polygon:SetVertexTexCoord(3, 0, 1)
```

Note: Try to stay within the [0, 1] range for UVs as they do not loop over. Going outside of this range may show hardware-dependent artifacts or garbage!

## SetVertexColor
```lua
Polygon:SetVertexColor(index: number, r: number, g: number, b: number, a: number)
```

With `SetVertexColor`, you can give each individual vertex a color and transparency. Colors are lerped between vertices, so you can create gradients with this! This method also tints the texture on your polygon, so you can tint an image with a gradient using this method. By default all vertices are white.

You can also use `GetVertexColor` to return the color of a vertex. It is used as such:

```lua
local r, g, b, a = Polygon:GetVertexColor(index: number)
```

Here's a simple color wheel made using this method:

```lua
-- Define a variable letting us change our polyhedron's side count and radius
local wheel_points = 20
local wheel_radius = 100

-- Center polygon
my_polygon:xy(scx, scy)

-- We'll use triangles so we have a vertex in the center
-- Triangles work best with SetVertexColor.
my_polygon:SetDrawMode('triangles')
my_polygon:SetNumVertices(wheel_points * 3)

-- Loop for each side
for i = 0, wheel_points - 1 do
    -- For triangles, we'll set points in groups of three.
    -- It's much, much harder and impractical to do it in two loops!

    -- Every 3 vertices form a triangle
    local group = i * 3

    -- Start at the center
    my_polygon:SetVertexPosition(
        group, -- Index, every 3rd vertex
        0, -- X-position
        0, -- Y-position
        0  -- Z-position
    )

    -- math.pi*2 is one full revolution for sin and cos, multiplying it
    -- by i/wheel_points will make each point equally spaced on the circle
    local theta = i/wheel_points * math.pi*2

    -- Now trace along the edge
    my_polygon:SetVertexPosition(
        group + 1, -- Index, 2nd vertex of every group
        math.sin(theta) * wheel_radius, -- X-position
        math.cos(theta) * wheel_radius, -- Y-position
        0  -- Z-position
    )

    -- To connect everything together, we need to connect all
    -- 2nd vertices of each group to the next one using our 3rd.

    -- Calculate next point
    local next_theta = (i + 1)/wheel_points * math.pi*2

    my_polygon:SetVertexPosition(
        group + 2, -- Index, last vertex of each point
        math.sin(next_theta) * wheel_radius, -- X-position
        math.cos(next_theta) * wheel_radius, -- Y-position
        0  -- Z-position
    )

    -- The shape is complete, now we can set our colors!

    -- The center of our wheel will be white, so we don't
    -- need to change the first vertices.

    my_polygon:SetVertexColor(
        group + 1, -- Index, 2nd vertex of every group

        -- To form a rainbow, the RGB channels just follow three
        -- equally phase-shifted sine waves as such:
        math.sin(theta) * 0.5 + 0.5, -- R
        math.sin(theta + math.pi*2/3) * 0.5 + 0.5, -- G
        math.sin(theta + math.pi*4/3) * 0.5 + 0.5, -- B
        -- We multiply by 0.5 and add 0.5 to make it
        -- in the correct range of [0, 1].

        1 -- Finally, specify alpha.
    )

    -- We also need to do this for our next/connecting vertex.
    my_polygon:SetVertexColor(
        group + 2, -- Index, 2nd vertex of every group
        math.sin(next_theta) * 0.5 + 0.5, -- R
        math.sin(next_theta + math.pi*2/3) * 0.5 + 0.5, -- G
        math.sin(next_theta + math.pi*4/3) * 0.5 + 0.5, -- B
        1 -- Alpha
    )
end
```

Note: There exists a method `SetVertexNormal`. However, it is completely useless as NotITG does not feature anything that uses normals.

# Using AFTs on Polygons

You may have had the great idea of mapping an [`ActorFrameTexture`](aft.md) onto your polygon. Unfortunately, [`ActorFrameTexture`](aft.md)s do not have power-of-two resolutions, plus they are upside down. Thankfully, there is some code you can copy-paste to get around this!

```lua
-- Get display width and height
local dw = DISPLAY:GetDisplayWidth()
local dh = DISPLAY:GetDisplayHeight()

-- This function returns the smallest power
-- of two greater than the input
function poly_npot(val)
    local out = 2
    while out < val do
        out = out*2
    end
    return out
end

-- Dividing width and height by their poly_npot counterpart will
-- give us a multiplier that stretches the AFT to fill the empty space
local umult = dw/poly_npot(dw)
local vmult = dh/poly_npot(dh)
```

Essentially, `umult` and `vmult` are multipliers we use to stretch the ActorFrameTexture to fill the empty space. With the square example from earlier we use `umult` and `vmult` as such:

```lua
-- Center our polygon
my_polygon:xy(scx, scy)

-- Setup for a square
my_polygon:SetDrawMode('quads')
my_polygon:SetNumVertices(4)

-- We always need to use SetTexture for afts
my_polygon:SetTexture(my_aft:GetTexture())

-- Set our polygon's points to form a square
my_polygon:SetVertexPosition(0, -100, -100, 0)
my_polygon:SetVertexPosition(1, 100, -100, 0)
my_polygon:SetVertexPosition(2, 100, 100, 0)
my_polygon:SetVertexPosition(3, -100, 100, 0)

my_polygon:SetVertexTexCoord(
    0,
    0,      -- Since AFTs are upside down, we need to go
    vmult   -- from vmult to 0 instead of 0 to vmult
)

my_polygon:SetVertexTexCoord(
    1,
    umult, -- Instead of going to 1, our range becomes [0, umult]
    vmult  -- Same with vmult!
)

-- And so on and so forth
my_polygon:SetVertexTexCoord(2, umult, 0)
my_polygon:SetVertexTexCoord(3, 0, 0)
```

# Animating Polygons
You have three main ways of making your polygons move.

Firstly, you can use [`definemod`](definemod.md) to create a polygon attatched to a mod. The benefit of this one is that the necessary calculations only happen when the mod is changed or being eased. For example:

```lua
-- A lot of things about the polygon never change,
-- so we can leave them outside. This applies
-- to the other examples too!

-- Square code once again. What? It's simple and I'm lazy.
my_polygon:xy(scx, scy)
my_polygon:SetDrawMode('quads')
my_polygon:SetNumVertices(4)
my_polygon:SetVertexPosition(0, -100, -100, 0)
my_polygon:SetVertexPosition(1, 100, -100, 0)
my_polygon:SetVertexPosition(2, 100, 100, 0)
my_polygon:SetVertexPosition(3, -100, 100, 0)

definemod {'polygonr', 'polygong', 'polygonb', 'polygona', function(r, g, b, a)
    -- Change polygon color to our variables
    for i = 0, my_polygon:GetNumVertices() - 1 do
        my_polygon:SetVertexColor(i, r, g, b, a)
    end
end}

-- Provide default values
setdefault {1, 'polygonr', 1, 'polygong', 1, 'polygonb', 1, 'polygona'}

-- Now we can change the polygon's color on the fly!
ease {8, 4, inOutCubic, 0, 'polygong', 0, 'polygonb'}
set {16, 0, 'polygonr', 1, 'polygonb'}
```

---

Secondly, you can use [`perframe`](func.md#perframe) to create an animated effect for a specified range. You probably don't want to use this method if you still intend to modify your polygon with [`definemod`](definemod.md).

```lua
-- Set up polygon
my_polygon:xy(scx, scy)
my_polygon:SetDrawMode('quads')
my_polygon:SetNumVertices(4)

-- I don't feel like writing the "math." part
local sin = math.sin

-- At beat 0, execute this function every frame for 64 beats
perframe {0, 64, function(b, p)
    -- Do... uh... something.
    my_polygon:SetVertexPosition(0, sin(b*2.15)*100, sin(b*4.15)*100, 0)
    my_polygon:SetVertexPosition(1, sin(b*3.15)*100, sin(b*2.67)*100, 0)
    my_polygon:SetVertexPosition(2, sin(b*2.75)*100, sin(b*2.16)*100, 0)
    my_polygon:SetVertexPosition(3, sin(b*6.15)*100, sin(b*1.35)*100, 0)
end}
```

---

Last but not least, you can also use [`drawfunc`](drawfuncs.md)s to animate your polygons, provided you put your polygon inside of one with a name. You can use this in conjunction with [`definemod`](definemod.md) to have the best of both worlds.

```lua
-- Set up polygon
my_polygon:xy(scx, scy)
my_polygon:SetDrawMode('linestrip')

-- Generally better to use a variable over GetVertices()
local line_vertices = 30
my_polygon:SetNumVertices(line_vertices)

-- Define a variable we can change with mods
local line_wave_amp, line_wave_period = 0, 0
definemod {'linewavy', 'linewavyperiod', function(lw, lwp)
    line_wave_amp = lw
    line_wave_period = lwp
end}
setdefault {1, 'linewavyperiod'}

-- Set drawfunc
polygon_drawer:SetDrawFunction(function(self)
    -- Get song beat
    local b = GAMESTATE:GetSongBeat()

    for i = 0, line_vertices - 1 do
        -- Mapped to range 0 - 1, also makes sine consistent
        local progress = i/line_vertices

        -- Draw a wavy line
        my_polygon:SetVertexPosition(
            i,
            -200 + 400 * progress,
            math.sin(progress * line_wave_period + b) * line_wave_amp,
            0
        )
    end

    -- Make sure to tell the polygon to draw
    my_polygon:Draw()
end)

-- Now we have a wavy line we can modify mid-file
ease {8, 4, inOutCubic, 100, 'linewavy'}
ease {16, 2, outCubic, 10, 'linewavyperiod'}
```

# Optimization
Making more advanced polygons, especially animated ones, it's important to note that polygons can get VERY laggy VERY fast as calculations skyrocket. When you're done with your polygon, you should try to cut down on calculations and unnecessary effects as much as possible.

A good example at the basic level is what is done in the previous section; leave functions and variables that never change outside of the loop! **You should also be putting values you use multiple times in variables.** At a higher level, you'd want to consider pre-calculating things in arrays, or calculating things every beat instead of frame. But generally, if some aspect of your polygon never changes over time, do not put it in an animation loop. This also applies to [`drawfunc`](drawfuncs.md)s too!