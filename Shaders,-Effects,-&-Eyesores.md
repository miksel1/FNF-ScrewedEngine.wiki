# Shaders
(This document is still in development)
Ok, here’s the documentation for adding shaders!

## LUA Shaders
There’s still some in development, but you can still use them.

### Glitch Shader (`addNewGlitchShader()`)
I know, it sounds good, but I’m still working on it, because it uses the wiggle effect code, and that doesn’t make sense.

The code is pretty easy:
```hx
addNewGlitchEffect(tag, type, waveAmplitude, waveFrequency, waveSpeed)
```

Leaving the default values, would be like this:
```hx
addNewGlitchEffect(tag)
```

Information: this creates a NEW glitch effect, so it will not collide with other Sprites effects. If you leave the values blank, it will use the default information.
Each use:<br>
* **tag:** The ID of the Sprite for adding the shader
* **type:** (optional, default is "FLAG") Either "FLAG", "HEAT_WAVE", and more…
* **waveAmplitude:** (optional, default is 0.1) A Float value representing the amplitude the shader’s wave has
* **waveFrequency:** (optional, default is 5) A Float value representing the frequency the wave has
* **waveSpeed:** (optional, default is 2.25) A Float value representing with how many speed does the wave use