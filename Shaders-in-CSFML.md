When using shaders in with CSFML library there is something special.

# The default behavior shader 

Lets start with shader that implements default behavior, like if no shaders were passed.

First you need to create an instance of `sfRenderStates` type and set it to some default state[<sup>[1]<sup>](https://en.sfml-dev.org/forums/index.php?topic=9767.0). This `states` instance can be passed to some `draw` method alongside with an object to draw and it will be actually applied to the object, but with no effect, like if you have passed `NULL`.

```c
sfRenderStates states;

states.blendMode = sfBlendAlpha;
states.transform = sfTransform_Identity;
states.shader = sfShader_createFromFile("dat/Shader.vert", NULL, "dat/Shader.frag");
states.texture = NULL;

sfRenderWindow_drawRectangleShape(window, rect, &states);
```

You can specify `NULL` to the `shader` member if you need to do something different than applying shaders and default shader behavior will remain unchanged.

There is a default vertex and fragment shaders you can pass and play around with by changing them. 

## Shader for sfRectangleShape 

**RectangleShapeShader.vert**
```glsl
#version 130

void main()
{
    gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
    gl_FrontColor = gl_Color;
}
```

**RectangleShape.frag**
```glsl
#version 130

void main()
{
    gl_FragColor = gl_Color;
}
```

## Shader for sfText[<sup>[2]<sup>](https://en.sfml-dev.org/forums/index.php?topic=8282.0)

**TextShader.vert**
```glsl
#version 130

void main()
{
    gl_Position = gl_ModelViewProjectionMatrix * gl_Vertex;
    gl_TexCoord[0] = gl_TextureMatrix[0] * gl_MultiTexCoord0;
    gl_FrontColor = gl_Color;
}
```

**TextShader.frag**
```glsl
#version 130
uniform sampler2D texture;

void main()
{
    gl_FragColor = texture2D(texture, gl_TexCoord[0].xy) * gl_Color;
}
```