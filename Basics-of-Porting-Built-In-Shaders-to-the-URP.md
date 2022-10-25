# Introduction
This guide is intended for users at least somewhat familiar with writing shaders in unity's built-in render pipeline (BiRP). Users looking to get started coding shaders should check out CatLikeCoding's excellent [rendering series](https://catlikecoding.com/unity/tutorials/rendering/) and [scriptable render pipeline series](https://catlikecoding.com/unity/tutorials/custom-srp/). This guide will primarily cover syntax changes and differences between how the two pipelines handle shaders for the simplest case of an unlit shader.

# Getting Started
Unity's scriptable render pipeline (SRP) and universal render pipeline (URP) made significant modifications to the shader systems. These range from minor macro and syntax changes to major rendering differences that require shaders to adapt how they handle lighting and passes. In addition, SLZ has modified and extended the URP such a way that most URP shaders will not work without some minor modifications. To illustrate some of the more basic changes and additions, we will create a simple unlit shader. Assuming you've already installed SLZ's core and URP packages, begin by creating an unlit shader from unity's context menu.

![Make shador](https://user-images.githubusercontent.com/20629398/197663536-280f9130-64b9-4d97-9b7f-b460476756d0.png)

Right click on the shader, then hit Create->Material to quickly make a material with the shader. Drop a unity cube into the scene, and drop the material onto it.

![Why my shador  ?](https://user-images.githubusercontent.com/20629398/197663578-7ab7f392-cd60-43b5-8b5e-533027d71380.PNG)

Where did the cube go? Lets pop open the shader and take a look at what unity generated. The first thing you should notice is this doesn't look any different than BiRP shader. That's because it is. Unity hasn't updated the shader template for the URP, so it still creates the same old shader. However, this isn't the reason the shader isn't rendering. The SRP does have some support for basic unlit BiRP shaders like this. So why isn't it working? Jumping ahead a little, one of the new features of the URP (on PC, quest lacks this feature) is the addition of a depth prepass. This pass renders the depth values of every object, priming the depth buffer for later passes to eliminate overdraw as well as providing a depth texture for effects to use. Shaders below queue 2500 have their forward pass depth comparison changed to equal (if they are using the default less than or equal). Thus the forward pass will only render if its exact depth was already written by the depth prepass. Since our unlit shader does not specify a queue, it defaults to 2000. As it lacks a depth prepass, it never renders. Lets add "Queue"="Transparent" to the subshader tags so it is no longer dependent on the depth prepass to render.

![Behold, a cube!](https://user-images.githubusercontent.com/20629398/197663634-c5268862-4c42-480e-a78a-063118e47672.PNG)

Now its fixed. We're done! Well not quite. While unity has _some_ support for the old BiRP shaders, its incomplete and won't really work beyond a basic unlit shader. In order to make a true URP compatible shader, we need to make a lot of changes. 

# Making a proper URP shader

First off is unity stopped using NVidia's Cg as its shading language and switched to HLSL. Practically, the two languages are identical but it does means some naming conventions changed. CGPROGRAM/ENDCG is replaced by HLSLPROGRAM/ENDHLSL, and include files now end with .hlslinclude instead of .cginclude. Lets swap CGPROGRAM for HLSLPROGRAM in our test shader.

<details>
  <summary>Current unlit shader</summary>

    Shader "Unlit/Shador"
    {
        Properties
        {
            _MainTex ("Texture", 2D) = "white" {}
        }
        SubShader
        {
            Tags { "RenderType"="Opaque" "Queue" = "Transparent"}
            LOD 100
    
            Pass
            {
                HLSLPROGRAM
    
                ...
    
                ENDHLSL
            }
        }
    }

</details>

Next thing to do is give the singular pass some necessary tags. The scriptable render pipeline, and by extension the URP, only executes specifically tagged passes. If the pass has no lightmode tag, it just assumes its the forward pass which may or may not work depending on the situation. This also means custom multi-pass shaders don't work. So no more 50 pass fur shaders. Add the following to the beginning of the pass:

```
Pass
{
    Name "Forward"
    Tags {"Lightmode"="UniversalForward"}
```

This tells unity this pass is to be executed by the URP as a forward rendering pass. Additionally, Unity added special subshader tags to define which render pipeline a subshader is compatible with, so you can have multiple subshaders that target different pipelines. For the URP, this tag is "RenderPipeline" = "UniversalPipeline". Add that to the list of subshader tags. 

Next we need to address the fact we are including "UnityCG.cginc". This is a legacy include for the BiRP, and we should replace it with the URP equivalent. Unfortunately (or perhaps fortunately), there isn't a single include file that bundles up every unity function you might possibly need. Some of them reside in the pipeline core, some in the URP. For a simple unlit shader, the most important include we'll need is

```
#include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
```

This wraps a large part of the core pipeline includes, and gives us access to a bunch of basic functions and macros like texture definitions and space transforms.
Replace the UnityCG.cginc include line with the core include.

![The sublime shade of failure](https://user-images.githubusercontent.com/20629398/197663686-0be57f22-2086-4f67-b190-165fdd892cc1.PNG)

Unity should now be throwing an error about unrecognized identifier 'UNITY_FOG_COORDS'. Fog is caclulated differently in the URP and the old BiRP macros used in the shader no longer exist. For now, lets just strip out fog. Get rid of UNITY_FOG_COORDS(1) from v2f,  UNITY_TRANSFER_FOG(o,o.vertex); from the vertex, and  UNITY_APPLY_FOG(i.fogCoord, col); from the fragment.

The shader will still fail to compile. Now it complains about UnityObjectToClipPos being an undeclared identifier. All of the space transform macros have been replaced in the URP. Now, the object position to clip is handled by TransformObjectToHClip

```
 o.vertex = TransformObjectToHClip(v.vertex.xyz);
```

This is more than just a simple rename of UnityObjectToClipPos.

```
float4 TransformObjectToHClip(float3 positionOS)
{
    // More efficient than computing M*VP matrix product
    return mul(GetWorldToHClipMatrix(), mul(GetObjectToWorldMatrix(), float4(positionOS, 1.0)));
}
```

The first thing to note is this function takes a float3 rather than a float4. Since the 4th component of the vertex is always 1 this has no effect on the end result. However, it lets the compiler know for certain that it is always 1, allowing it to optimize out several operations. Also of note, in the function definition rather than using the macros UNITY_MATRIX_VP and UNITY_MATRIX_M, it uses the functions GetWorldToHClipMatrix() and GetObjectToWorldMatrix(). These functions just wrap the macros which in turn point to the real uniforms. This is the preferred way of getting the transformation matrices. For other space transform functions and matrices, look at [Packages/com.unity.render-pipelines.core/ShaderLibrary/SpaceTransforms.hlsl](https://github.com/StressLevelZero/Custom-RenderPipelineCore/blob/master/ShaderLibrary/SpaceTransforms.hlsl). Finally, calling this function is just as expensive as calculating the world position and then the clip position, so doing so is basically free. We'll need the world position when we eventually readd fog, so lets add the world position to the interpolator v2f struct and calculate TransformObjectToWorld then TransformWorldToHClip.

<details><summary>Unlit shader so far</summary>

    Shader "Unlit/Shador"
    {
        Properties
        {
            _MainTex ("Texture", 2D) = "white" {}
        }
        SubShader
        {
            Tags { "RenderType"="Opaque" "Queue" = "Transparent"}
            LOD 100
    
            Pass
            {
                Name "Forward"
                Tags {"Lightmode"="UniversalForward"}
                HLSLPROGRAM
                #pragma vertex vert
                #pragma fragment frag
                // make fog work
                #pragma multi_compile_fog
    
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
    
                struct appdata
                {
                    float4 vertex : POSITION;
                    float2 uv : TEXCOORD0;
                };
    
                struct v2f
                {
                    float2 uv : TEXCOORD0;
                    float3 wPos : TEXCOORD1;
                    float4 vertex : SV_POSITION;
                };
    
                sampler2D _MainTex;
                float4 _MainTex_ST;
    
                v2f vert (appdata v)
                {
                    v2f o;
                    o.wPos = TransformObjectToWorld(v.vertex.xyz);
                    o.vertex = TransformWorldToHClip(o.wPos);
                    o.uv = TRANSFORM_TEX(v.uv, _MainTex);
                    
                    return o;
                }
    
                fixed4 frag (v2f i) : SV_Target
                {
                    fixed4 col = tex2D(_MainTex, i.uv);
                    return col;
                }
                ENDHLSL
            }
        }
    }

</details>

After doing this, the next error we get is that fixed4 is an unrecognized identifier. Fixed was a very old, exclusively mobile 8 bit fixed point type that is no longer supported or even defined. Lets replace fixed with half.

![finally](https://user-images.githubusercontent.com/20629398/197663809-9ecf5957-7ff5-494e-9219-5eaeeb424fc8.PNG)


Our shader finally compiles again! We're not done though.

## Adding SRP Batching Support

Take a look at the inspector for the shader, and you'll see a warning

![Whats a CBuffer?](https://user-images.githubusercontent.com/20629398/197663856-417f4a1e-593d-42d7-b621-aff2044c9fd4.PNG)

According to the inspector, the shader is not compatible with the SRP batcher. This is a new system of batching drawcalls that allows objects with different materials using the same shader and variant to batch together. In order for it to work though, all material property uniforms other than textures and samplers need to be put in a special structure called a cbuffer. In our case, we have one non-texture uniform, that being the texture's scale offset vector. Lets put it in the unity UnityPerMaterial cbuffer:

```
CBUFFER_START(UnityPerMaterial)
  float4 _MainTex_ST;
CBUFFER_END
```

Note that we use the macros CBUFFER\* rather than directly defining a cbuffer using HLSL syntax. This is simply to be consistent with unity. The macros exist for future-proofing and cross compatibility with other platforms.

After making that change, the inspector should now show the shader is SRP batching compatible.

## Adding Stereo support

Another issue is our shader will not render correctly in VR. We need to add information about which eye is rendering so the shader can use the correct view and clip space transform matricies. For those familiar with stereo-instancing, this step is identical to the BiRP. First, we need to be able to test how our shader renders in VR. Lets set up unity to render with fake VR headset. Make sure you have the OpenXR Plugin installed from the package manager window, then go to the project settings window. Find the XR Plug-in Management category, and in the PC tab check "Initialize XR on start-up" and switch the plugin provider to OpenXR. Then in the OpenXR subcategory underneath XR Plug-in Management, go to the PC tab. Set the rendermode to Single-Pass Instanced (if it isn't already), and check the Mock Runtime checkbox. Move the scene's main camera to look at our cube, and enter playmode. On the top bar of the game view, there is a dropdown labeled "Left Eye". Switch that to both eyes or occlusion mesh.

![My left eye sure is enjoying this cube](https://user-images.githubusercontent.com/20629398/197663936-e180c73d-4249-4b40-bbe0-12a52fa923e5.PNG)

Sure enough, the shader is not rendering in the right eye. PC and Quest use different stereo modes, stereo instancing and multiview respectively. Both require extra information about which eye is currently rendering so correct transformation matrices and other eye-dependent data can be used. How the two stereo modes obtain and store the eye information is different, but unity has provided macros that automatically handle both cases. The first thing we need to add is UNITY_VERTEX_INPUT_INSTANCE_ID to the vertex input structure

```
struct appdata
{
    float4 vertex : POSITION;
    float2 uv : TEXCOORD0;
    UNITY_VERTEX_INPUT_INSTANCE_ID
};
```

On PC, the eye index (an integer where 0 is the left eye and 1 is the right eye) comes from whether the instance ID is even or odd. Thus even if the shader isn't using GPU instancing we need to feed it the instance ID. The next step is to add another macro to the interpolator structure.

``` 
struct v2f
{
    float2 uv : TEXCOORD0;
    float3 wPos : TEXCOORD1;
    float4 vertex : SV_POSITION;
    UNITY_VERTEX_OUTPUT_STEREO
};
```

This will contain the platform-dependent eye index. In order to populate the interpolator(s) contained in the macro, we need to add two other macros to the start of the vertex program 

```
 v2f vert (appdata v)
{
    v2f o;
    UNITY_SETUP_INSTANCE_ID(v);
    UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
	...
```

The first macro takes in v so it can access the instance ID if it needs to, and calculates the eye index and puts it into the unity_StereoEyeIndex global variable. Any sort of macro or function which is eye dependent looks to this value to determine the currently rendering eye. The second macro takes unity_StereoEyeIndex and shoves it into the platform-specific interpolator wrapped by UNITY_VERTEX_OUTPUT_STEREO in our output struct o.

Any eye-dependent function/macro in the fragment program also needs unity_StereoEyeIndex to be populated with the correct information. There is yet another macro to transfer the eye index from UNITY_VERTEX_OUTPUT_STEREO back to unity_StereoEyeIndex, UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i) where i is our input interpolator struct.

```
half4 frag(v2f i) : SV_Target
{
	UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
	...
``` 

As a side note, for geometry/tessellation shaders any intermediate program between the vert and frag should have UNITY_VERTEX_OUTPUT_STEREO in any input/output structs
used by the extra programs, UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX should be called at the beginning of each program to unpack the eye index, and  UNITY_TRANSFER_VERTEX_OUTPUT_STEREO(input, output) should be used to pass the eye index from the input struct to all output structs.

After adding that last macro, our shader is now single pass stereo compatible.

![Now theres two of them!](https://user-images.githubusercontent.com/20629398/197664054-1d5e6f4d-8720-4f99-82cf-4d178aa52c20.PNG)


<details><summary>Unlit shader so far</summary>

    Shader "Unlit/Shador"
    {
        Properties
        {
            _MainTex ("Texture", 2D) = "white" {}
        }
        SubShader
        {
            Tags { "RenderType"="Opaque" "Queue" = "Transparent"}
            LOD 100
    
            Pass
            {
                Name "Forward"
                Tags {"Lightmode" = "UniversalForward"}
    
                HLSLPROGRAM
                #pragma vertex vert
                #pragma fragment frag
                // make fog work
                #pragma multi_compile_fog
    
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"
    
                struct appdata
                {
                    float4 vertex : POSITION;
                    float2 uv : TEXCOORD0;
                    UNITY_VERTEX_INPUT_INSTANCE_ID
                };
    
                struct v2f
                {
                    float2 uv : TEXCOORD0;
                    float3 wPos : TEXCOORD1;
                    float4 vertex : SV_POSITION;
                    UNITY_VERTEX_OUTPUT_STEREO
                };
    
                sampler2D _MainTex;
    
                CBUFFER_START(UnityPerMaterial)
                    float4 _MainTex_ST;
                CBUFFER_END
    
                v2f vert (appdata v)
                {
                    v2f o;
                    UNITY_SETUP_INSTANCE_ID(v);
                    UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
                    o.wPos = TransformObjectToWorld(v.vertex.xyz);
                    o.vertex = TransformWorldToHClip(o.wPos);
                    o.uv = TRANSFORM_TEX(v.uv, _MainTex);
                    return o;
                }
    
                half4 frag (v2f i) : SV_Target
                {
                    UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
                    half4 col = tex2D(_MainTex, i.uv);
                    return col;
                }
                ENDHLSL
            }
        }
    }

</details>

## Replacing Outdated Texture Sampling and Declaration Syntax

A bad habit many unity shader developers seem to have is using the outdated DirectX9 era fused texture-sampler objects and methods (sampler2D / tex2D). It is highly recommended to use the more modern shader model 5 style which splits the texture and sampler into two separate objects ([Texture2D](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/sm5-object-texture2d) + SamplerState, [textureName.Sample](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-to-sample) ). This is preferable as it allows you to share the same sampler between multiple textures that are likely to have identical sampler information (for example all the various maps in a PBR material). Sampler states eat up precious vector registers, and having as few as possible is preferable. In addition, Unity's upcoming DXC shader compiler for DX12/Vulkan/Metal doesn't even recognize the old style of texture as valid syntax, so it's a good idea to get out of the habit of using it. The SRP defines several macros for texture declaration and sampling that wrap the new syntax. While using them is completely unnecessary, it keeps things consistent with similar macros for defining screen textures that aren't just simple redefinitions of HLSL syntax.

```
// Texture declaration 
    // HLSL syntax
    Texture2D _MainTex;
    SamplerState sampler_MainTex;
    // Unity macros
    TEXTURE2D(_MainTex);
    SAMPLER(sampler_MainTex);
// Texture sampling
	// HLSL syntax
	half4 col = _MainTex.Sample(sampler_MainTex, uv);
	// Unity Macro
	half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, uv);
``` 

Macros for other types of textures and sampling functions can be found in [Packages/com.unity.render-pipelines.core/ShaderLibrary/API/D3D11.hlsl](https://github.com/StressLevelZero/Custom-RenderPipelineCore/blob/master/ShaderLibrary/API/D3D11.hlsl).

Note that many of Unity's systems were engineered around much older shader APIs like DirectX9 and OpenGL 2 that only had the fused sampler-texture objects. Because of this, Unity still treats textures and samplers as one and the same. Sampler states are generated with textures according to settings defined on the texture importer inspector, and there is no distinct sampler state asset that is not part of texture. Unity gives sampler states to shaders paired with their texture, with the sampler being named samplerTEXNAME where TEXNAME is the name of the texture object. This can lead to some unfortunate bugs. If a texture isn't used or doesn't actually contribute to the output, the compiler will optimize out the texture from the program. If one attempts to use the sampler state of that texture, one will get the cryptic error "Unrecognized sampler 'samplerTEXNAME' - does not match any texture and is not a recognized inline name". Because the texture isn't being given to the shader, unity won't provide the sampler state either causing the error. 

However, there is one way to define constant samplers not dependent on a texture. This is to define a sampler state with a special name that contains keywords for the filter, wrap, and anisotropic modes separated by underscores. See the [Unity documentation](https://docs.unity3d.com/Manual/SL-SamplerStates.html) for details. 

## Adding fog

Almost every shader, even unlit ones, should respect fog. Bonelab has two kinds of fog, a basic distanced based fog similar to what was implemented in the built-in render pipeline, and a more advanced volumetric fog based on baked 3d textures. Adding these to a shader is very simple. First we need to add the the URP lighting include to our shader.

```
#include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"
```

We need to add multi-compiles so that the shader has variants with and without fog. The unlit template already contains #pragma multi_compile_fog which takes care of the basic distance fog. We also need a multi-compile for the volumetrics. Add this beneath the fog multi-compile:

```
#pragma multi_compile_fragment _ _VOLUMETRICS_ENABLED
```

For the distance-based fog, a fog factor is used that is typically calculated in the vertex and passed to the frag same as the BiRP. Rather than add a new interpolator for the fog factor, lets add it to the wasted space in the uv interpolator:

```
struct v2f
{
    float3 uv_fogFactor : TEXCOORD0;
    float3 wPos : TEXCOORD1;
    float4 vertex : SV_POSITION;
    UNITY_VERTEX_OUTPUT_STEREO
};
```

The fog factor is calculated simply by multiplying the clip space z by unity_FogParams.x:

```
v2f vert (appdata v)
{
...
 o.uv_fogFactor.xy = TRANSFORM_TEX(v.uv, _MainTex); // swizzle the new uv interpolator so the uv goes into the xy components
 
 half clipZ_0Far = UNITY_Z_0_FAR_FROM_CLIPSPACE(o.vertex.z); // normalize the clipspace z-coordinate to 1 near 0 far for platforms that have different clip coordinate ranges
 o.uv_fogFactor.z = unity_FogParams.x * clipZ_0Far;
}

half4 frag (v2f i) : SV_Target
{
...
 half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, i.uv_fogFactor.xy); //change the texture sample to use the xy components of the new interpolator
...
```

Next, we need to call two functions in the frag to add the distance and volumetric fog to the output. This is done just before the final output is returned. For the distance fog, Bonelab's custom URP calculates it a bit differently from the standard URP. Rather than fading to a solid color, it will fade to a mip of the sky texture. This requires a view direction vector.

```
float3 viewDir = i.wPos - _WorldSpaceCameraPos;
col.rgb =  MixFog(col.rgb, viewDir, i.uv_fogFactor.z);
```

After the distance fog, volumetrics are applied to the output with one function that takes the output color and world position

```
col = Volumetrics(col, i.wPos);
```

<details><summary>Unlit shader so far</summary>

    Shader "Unlit/Shador"
    {
        Properties
        {
            _MainTex ("Texture", 2D) = "white" {}
        }
        SubShader
        {
            Tags { "RenderType"="Opaque" "Queue" = "Transparent"}
            LOD 100
    
            Pass
            {
                Name "Forward"
                Tags {"Lightmode" = "UniversalForward"}
    
                HLSLPROGRAM
                #pragma vertex vert
                #pragma fragment frag
                // make fog work
                #pragma multi_compile_fog
                #pragma multi_compile_fragment _ _VOLUMETRICS_ENABLED   
    
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"
    
                struct appdata
                {
                    float4 vertex : POSITION;
                    float2 uv : TEXCOORD0;
                    UNITY_VERTEX_INPUT_INSTANCE_ID
                };
    
                struct v2f
                {
                    float3 uv_fogFactor : TEXCOORD0;
                    float3 wPos : TEXCOORD1;
                    float4 vertex : SV_POSITION;
                    UNITY_VERTEX_OUTPUT_STEREO
                };
    
                TEXTURE2D(_MainTex);
                SAMPLER(sampler_MainTex);
    
                CBUFFER_START(UnityPerMaterial)
                    float4 _MainTex_ST;
                CBUFFER_END
    
                v2f vert (appdata v)
                {
                    v2f o;
                    UNITY_SETUP_INSTANCE_ID(v);
                    UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
                    o.wPos = TransformObjectToWorld(v.vertex.xyz);
                    o.vertex = TransformWorldToHClip(o.wPos);
                    o.uv_fogFactor.xy = TRANSFORM_TEX(v.uv, _MainTex);
                    half clipZ_0Far = UNITY_Z_0_FAR_FROM_CLIPSPACE(o.vertex.z); // normalize the clipspace z-coordinate to 1 near 0 far for platforms that have a different range of clip coordinates
                    o.uv_fogFactor.z = unity_FogParams.x * clipZ_0Far;
                    return o;
                }
    
                half4 frag (v2f i) : SV_Target
                {
                    UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
                    half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, i.uv_fogFactor.xy);
    
                    // apply fog
                    float3 viewDir = i.wPos - _WorldSpaceCameraPos;
                    col.rgb = MixFog(col.rgb, viewDir, i.uv_fogFactor.z);
                    col = Volumetrics(col, i.wPos);
    
                    return col;
                }
                ENDHLSL
            }
        }
    }
</details>

## Adding the Depth Pre-Passes

### Depth-Only Pass

One of the things we did initially was to switch the shader to the transparent queue to avoid the depth prepass issue. This of course isn't a real solution, we should add a depth prepass so the shader can be moved back to the opaque queue. There are actually three depth prepasses, one that just outputs simple depth, one that outputs both depth and normals, and one that outputs sightly modified depth for shadow casting lights. Every shader below queue 2500 must have at least the first two, as those are used to prime the depth buffer on PC. Which prepass is used is determined by if there is an active effect that requires screen normals. The depth only pass is the simplest. We just need to copy our forward pass, give it the "Lightmode"="DepthOnly" pass tag, and strip out anything that doesn't effect the vertex position or depth.

<details><summary>Depth-Only Pass</summary>

    Pass
    {
        Name "DepthOnly"
        Tags {"Lightmode" = "DepthOnly"}

        HLSLPROGRAM
        #pragma vertex vert
        #pragma fragment frag
        // Depth-only doesn't use fog
        //#pragma multi_compile_fog
        //#pragma multi_compile_fragment _ _VOLUMETRICS_ENABLED   

        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"

        struct appdata
        {
            float4 vertex : POSITION;
            UNITY_VERTEX_INPUT_INSTANCE_ID
        };

        struct v2f
        {
            float4 vertex : SV_POSITION;
            UNITY_VERTEX_OUTPUT_STEREO
        };

        /* Don't need textures
        TEXTURE2D(_MainTex);
        SAMPLER(sampler_MainTex);
        */

        /* Don't need anything in the cbuffer
        CBUFFER_START(UnityPerMaterial)
            float4 _MainTex_ST;
        CBUFFER_END
        */

        v2f vert(appdata v)
        {
            v2f o;
            UNITY_SETUP_INSTANCE_ID(v);
            UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
            float3 wPos = TransformObjectToWorld(v.vertex.xyz);
            o.vertex = TransformWorldToHClip(wPos);
         
            return o;
        }

        half4 frag(v2f i) : SV_Target
        {
            //  UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i); // No need to transfer the eye index as we aren't using it at all
            // output color doesn't matter, so just return 0
            return 0;
        }
        ENDHLSL
    }
	
</details>

Now is a good time to point out that each pass in the shader must have the exact same UnityPerMaterial cbuffer as every other pass, or no material cbuffer at all. Having inconsistent material cbuffers breaks SRP batching, and causes some very strange issues. For example, having an inconsistent cbuffer between the depth prepass and the forward pass can cause the depth prepass to calculate very slightly different depth values than the forward pass. When using depth priming, this causes the forward pass's equal depth test to randomly fail, and makes it look like mesh is z-fighting with nothing.

### Depth-Normals Pass

The depth normals prepass is slightly more complex. We need to either output mesh normals if the shader doesn't use a normal map, or if it does we need to also sample the normal map and output the same normal value as calculated in the forward pass. The depth normals pass unsurprisingly has the Lightmode tag of DepthNormals

<details><summary>Depth-Normals Pass</summary>

    Pass
    {
        Name "DepthNormals"
        Tags {"Lightmode" = "DepthNormals"}

        HLSLPROGRAM
        #pragma vertex vert
        #pragma fragment frag

        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"

        struct appdata
        {
            float4 vertex : POSITION;
            float3 normal : NORMAL;
            UNITY_VERTEX_INPUT_INSTANCE_ID
        };

        struct v2f
        {
            float4 vertex : SV_POSITION;
            float3 wNormal : NORMAL;
            UNITY_VERTEX_OUTPUT_STEREO
        };

        v2f vert(appdata v)
        {
            v2f o;
            UNITY_SETUP_INSTANCE_ID(v);
            UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);

            float3 wPos = TransformObjectToWorld(v.vertex.xyz);   
            o.vertex = TransformWorldToHClip(wPos);
            o.wNormal = TransformObjectToWorldNormal(v.normal, false);

            return o;
        }

        half4 frag(v2f i) : SV_Target
        {
            UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
			i.wNormal = normalize(i.wNormal);
            return half4(EncodeWSNormalForNormalsTex(i.wNormal), 0.0);
        }
        ENDHLSL
    }
		
</details>

A couple things to note about this pass. We used the TransformObjectToWorldNormal function rather than the TransformObjectToWorld function. Remember that TransformObjectToWorld assumes the input's fourth component is 1, and thus is unsuitable for transforming direction vectors. Instead, unity provides the generic TransformObjectToWorldDir and normal-specialized TransformObjectToWorldNormal functions. Both of these assume the fourth component is instead 0, and take a second bool parameter that normalizes the output if true. The normal direction will become denormalized as a part of the interpolation process, so we need to normalize in the frag. Since we aren't performing any calculations with the normal in the vertex, normalizing it here isn't necessary so the bool is set to false.

The other thing to note is that we call the EncodeWSNormalForNormalsTex function rather than just outputting the normal values. Unlike the the base URP which stores the screen normal vectors as simple RGB values, we encode the normals to 2d octahedral coordinates (project the normal on to an octahedron, unfold and flatten the octahedron into a square, and find the 2d coordinates of the projected point).

| ![OctEncode](https://user-images.githubusercontent.com/20629398/197665525-e3f70262-857a-46e4-ac9f-82c5a774254a.PNG) |
|:--:|
| Reproduced from Cigolle et al, "A Survey of Efficient Representations for Independent Unit Vectors" 2014 |

This halves the size of the normal texture, as we can store it in a texture only containing red and green channels instead of full RGBA color. When porting normal URP shaders to our modified URP, EncodeWSNormalForNormalsTex must be added to properly encode the normals. The function is defined in Packages/com.unity.render-pipelines.universal/ShaderLibrary/EncodeNormalsTexture.hlsl, which is also included inside Lighting.hlsl. It is important to note that the enocding function expects a normalized vector. If the normal direction is not normalized prior to encoding the output coordinates will be incorrect.

### Shadowcaster Pass

The third depth prepass is the shadowcaster pass. This pass is very similar to the depth-only pass, the main difference being that it modifies vertex positions to prevent shadow artifacting. To start, lets make a copy of the depth-only pass, rename it to "Shadowcaster" and change the Lightmode tag to the same name. To make a proper shadowcaster, we need to add code to apply a light-defined bias to the vertex positions to prevent shadow aliasing (light and dark bands caused by floating-point imprecision). Both the URP and built-in pipelines by default do this in a sub-optimal manner, expanding the mesh by moving the vertices along their normal directions. This can visibly change the silhouette of an object in its shadow, and results in holes in the shadows of objects with sharp edges. For Bonelab's custom URP, we use a less destructive method that moves the vertices toward the light source. The default function for calculating this bias has not been modified, so normal URP shaders will need to be modified if one wants the better shadow bias calculations. The new function for applying this bias is ApplySLZShadowBias, found in [Packages/com.unity.render-pipelines.universal/ShaderLibrary/Shadows.hlsl](https://github.com/StressLevelZero/Custom-URP/blob/master/ShaderLibrary/Shadows.hlsl#L501). Lets go ahead and add this include to the shadowcaster pass now. Before we use ApplySLZShadowBias, we should take a look at the function.

```
float4 ApplySLZShadowBias(float3 positionWS, float3 normalWS, float3 lightDirection)
{
    float2 vShadowOffsets = GetShadowOffsets( normalWS, lightDirection );
    positionWS.xyz -= vShadowOffsets.y * lightDirection.xyz * 0.01; //_ShadowBias.x    
    return TransformWorldToHClip(positionWS.xyz);
}
```

The first thing we should notice is the function performs the world to clip space transformation inside it. There isn't a good reason for the function to do this. However, the decision for it behave this way was made long in the past and now all of Bonelab's shaders expect it, so we are locked into the current behavior. The default URP's ApplyShadowBias function does not do this transformation. When replacing the bias function in default URP shaders, either remove the world-to-clip transformation from the vertex program or make a copy of ApplySLZShadowBias and modify it to remove the transformation. 

For now, lets just use the default function. The function requires the worldspace position, normal, and light direction. We already have the worldspace position. To get the worldspace normal, we'll need to add the vertex normal to the appdata struct and transform it to worldspace using the TransformObjectToWorldNormal function.

```
struct appdata
{
    float4 vertex : POSITION;
    half3 normal : NORMAL;
    UNITY_VERTEX_INPUT_INSTANCE_ID
};

...

v2f vert(appdata v)
{
...
half3 wNorm = TransformObjectToWorldNormal(v.normal, true);
...
```

This time we give TransformObjectToWorldNormal 'true' for its second parameter since we need the normal vector to be normalized for the shadow bias calculations.

The last value we need is the light direction. This is obtained from two global uniforms:

```
float3 _LightDirection;
float3 _LightPosition;
```

These aren't defined in any include, so we'll need to add them to our shader. As they are globals and not material properties, they don't go in the material cbuffer and are just defined normally. 

How the light direction is determined depends on the type of light. For point and spot lights, it's _LightPosition minus the vertex position, whereas for directional lights its simply _LightDirection. The light type is controlled by the _CASTING_PUNCTUAL_LIGHT_SHADOW keyword (punctual light means any infinitely small source of light, i.e. point and spot lights). Thus we'll need to add a multi-compile for this keyword. We'll make it a vertex only multi-compile since the fragment's behavior isn't affected.

```
#pragma multi_compile_vertex _ _CASTING_PUNCTUAL_LIGHT_SHADOW
```

Remember we need to have a blank keyword "_" in addition to _CASTING_PUNCTUAL_LIGHT_SHADOW so unity compiles variants without the keyword. Note that in the BiRP, the convention was to have two underscores for the blank keyword where now it is only one.

With the multi-compile added, we'll now calculate the light direction differently depending on if the keyword is defined.

```
v2f vert(appdata v)
{
...
#if defined(_CASTING_PUNCTUAL_LIGHT_SHADOW)
    float3 wLightDir = normalize(_LightPosition - wPos);
#else
    float3 wLightDir = _LightDirection;
#endif
...
```

Now we have all the information we need for the shadow bias calculation. Where we set o.vertex to the clip-space position, replace TransformWorldToHClip with ApplySLZShadowBias(wPos, wNorm, wLightDir). Assuming we did everything correctly, the shader should compile without error and should now cast shadows. Lets test that. Add a new cube to the scene with the default Lit material and place it underneath the cube with our shader. If your scene does not have a directional light, add one and make it cast shadows. Our shader should cast a shadow on the Lit cube. Turn off the directional light and add a point light. Make it cast shadows and put it in front of the cubes. Also try rotating the point light. Assuming everything compiled correctly you should see the shadow and it shouldn't move when the light is rotated.

![shadows](https://user-images.githubusercontent.com/20629398/197666480-02b7dde7-1787-41f2-950e-cab73ef9fa48.png)


<details><summary>Shadowcaster Pass</summary>

    Pass
    {
        Name "Shadowcaster"
        Tags {"Lightmode" = "Shadowcaster"}

        HLSLPROGRAM
        #pragma vertex vert
        #pragma fragment frag

        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"
        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Shadows.hlsl"

        #pragma multi_compile_vertex _ _CASTING_PUNCTUAL_LIGHT_SHADOW

        struct appdata
        {
            float4 vertex : POSITION;
            half3 normal : NORMAL;
            UNITY_VERTEX_INPUT_INSTANCE_ID
        };

        struct v2f
        {
            float4 vertex : SV_POSITION;
            UNITY_VERTEX_OUTPUT_STEREO
        };

        float3 _LightDirection;
        float3 _LightPosition;

        v2f vert(appdata v)
        {
            v2f o;
            UNITY_SETUP_INSTANCE_ID(v);
            UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
            float3 wPos = TransformObjectToWorld(v.vertex.xyz);
            half3 wNorm = TransformObjectToWorldNormal(v.normal, true);
#if defined(_CASTING_PUNCTUAL_LIGHT_SHADOW)
            float3 wLightDir = normalize(_LightPosition - wPos);
#else
            float3 wLightDir = _LightDirection;
#endif
            o.vertex = ApplySLZShadowBias(wPos, wNorm, wLightDir);
            return o;
        }

        half4 frag(v2f i) : SV_Target
        {
            UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
            return 0;
        }
        ENDHLSL
    }
	
</details>

## Adding a Meta Pass

Another pass we need to add is the meta pass. This is used for light baking calculations and editor visualization. While our shader is unlit, it still needs a meta pass so it blocks light (or maybe even emits light since its technically glowing) during the bake process, and so it shows up in the editor debug visualization modes. Lets start by making a copy of our forward pass and changing the pass name and lightmode tags to "Meta". Delete the fog and volumetric multi-compiles, replacing them with an EDITOR_VISUALIZATION shader feature.

```
#pragma shader_feature EDITOR_VISUALIZATION
```

This will change the behavior of the meta pass to act as debug visualization for the editor scene view if one of the various debug views is enabled. Next, lets get rid of the Lighting.hlsl include and replace it with the meta input include, which contains all the necessary functions for the meta pass.

```
#include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/MetaInput.hlsl"
```

For debug visualizations, the meta pass needs uv channels 1 and 2. Channel 1 is the static lightmap UV, and (new to the URP) 2 is the dynamic lightmap UV used by realtime GI. Lets add uvs 1 and 2 corresponding to TEXCOORDs 1 and 2 to our appdata struct.

```
struct appdata
{
    float4 vertex : POSITION;
    float2 uv : TEXCOORD0;
    float2 uv1 : TEXCOORD1;
    float2 uv2 : TEXCOORD2;
    UNITY_VERTEX_INPUT_INSTANCE_ID
};
```

The interpolator v2f struct also needs to be changed. We aren't calculating fog anymore, so change float3 uv_fogFactor back to float2 uv. Also remove wPos as we no longer need the worldspace position. If editor visualization is defined, we'll add two new values "VizUV" and "LightCoord":

```
struct v2f
{
    float2 uv : TEXCOORD0;
    float4 vertex : SV_POSITION;
    #if defined(EDITOR_VISUALIZATION)
    float2 VizUV        : TEXCOORD1;
    float4 LightCoord   : TEXCOORD2;
    #endif
    UNITY_VERTEX_OUTPUT_STEREO
};
```

Now, we need to change the vertex program. First, get rid of the worldspace calculation and replace the o.vertex assignment with the following function:

```
   o.vertex = UnityMetaVertexPosition(v.vertex.xyz, v.uv1, v.uv2);
```

This function handles the vertex transformation from object to clip, and depending on the visualization mode might output one of the UV coordinates instead to show the lightmap unwrap. Next, change the o.uv_fogFactor assignment back to o.uv, and get rid of the fog calculations. Now add the following lines after the uv assignment:

```
	#if defined(EDITOR_VISUALIZATION)
		UnityEditorVizData(v.vertex.xyz, v.uv, v.uv1, v.uv2, o.VizUV, o.LightCoord);
	#endif
```

This function takes in the vertex and two lightmap uv's, and outputs data used for the debug visualizations into o.VizUV and o.LightCoord.

<details><summary>Meta Vertex Program</summary>

	v2f vert(appdata v)
	{
		v2f o;
		UNITY_SETUP_INSTANCE_ID(v);
		UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
		o.vertex = UnityMetaVertexPosition(v.vertex.xyz, v.uv1, v.uv2);
		o.uv = TRANSFORM_TEX(v.uv, _MainTex);
		#if defined(EDITOR_VISUALIZATION)
			UnityEditorVizData(v.vertex.xyz, v.uv, v.uv1, v.uv2, o.VizUV, o.LightCoord);
		#endif
		return o;
	}
	
</details>

Next, we need to modify the fragment. Start by removing the fog calculations and replacing uv_fogFactor with uv.

```
half4 frag(v2f i) : SV_Target
{
    UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
    half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, i.uv);
    return col;
}
```

To do all the calculations required for a meta pass, unity provides the convenient function MetaFragment. This takes a MetaInput struct, which has four members: Albedo, Emission, VizUV, and LightCoord. For our unlit shader, Albedo should either be 0 if we don't want it to affect the lighting or col if we do want it to contribute. Same goes for the emission. VizUV and LightCoord come directly from the v2f struct. Create and populate the MetaInput struct, and return the output of the MetaFragment function instead of col.

```
half4 frag(v2f i) : SV_Target
{
    UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
    half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, i.uv);
	MetaInput metaInput = (MetaInput)0; //Initialize the struct's memory to 0 so the compiler doesn't complain
	metaInput.Albedo = 0;
	//metaInput.Albedo = col.rgb; // use this instead if you want the shader to not just block light
	metaInput.Emission = 0;
	//metaInput.Emission = col.rgb; // use this instead if you want the shader to not just block light
	
	#ifdef EDITOR_VISUALIZATION
        metaInput.VizUV = i.VizUV.xy;
        metaInput.LightCoord = i.LightCoord;
    #endif
	
    return MetaFragment(metaInput);
}
```

<details><summary>Complete Meta Pass</summary>

    Pass
    {
        Name "Meta"
        Tags {"Lightmode" = "Meta"}

        HLSLPROGRAM
        #pragma vertex vert
        #pragma fragment frag

        #pragma shader_feature EDITOR_VISUALIZATION

        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/MetaInput.hlsl"

        struct appdata
        {
            float4 vertex : POSITION;
            float2 uv : TEXCOORD0;
            float2 uv1 : TEXCOORD1;
            float2 uv2 : TEXCOORD2;
            UNITY_VERTEX_INPUT_INSTANCE_ID
        };

        struct v2f
        {
            float2 uv : TEXCOORD0;
            float4 vertex : SV_POSITION;
            #if defined(EDITOR_VISUALIZATION)
            float2 VizUV        : TEXCOORD1;
            float4 LightCoord   : TEXCOORD2;
            #endif
            UNITY_VERTEX_OUTPUT_STEREO
        };

        TEXTURE2D(_MainTex);
        SAMPLER(sampler_MainTex);

        CBUFFER_START(UnityPerMaterial)
            float4 _MainTex_ST;
        CBUFFER_END

        v2f vert(appdata v)
        {
            v2f o;
            UNITY_SETUP_INSTANCE_ID(v);
            UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
            o.vertex = UnityMetaVertexPosition(v.vertex.xyz, v.uv1, v.uv2);
            o.uv = TRANSFORM_TEX(v.uv, _MainTex);
            #if defined(EDITOR_VISUALIZATION)
                UnityEditorVizData(v.vertex.xyz, v.uv, v.uv1, v.uv2, o.VizUV, o.LightCoord);
            #endif
            return o;
        }

        half4 frag(v2f i) : SV_Target
        {
            UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
            half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, i.uv);
            MetaInput metaInput = (MetaInput)0; //Initialize the struct's memory to 0 so the compiler doesn't complain
            metaInput.Albedo = 0;
            //metaInput.Albedo = col.rgb; // use this instead if you want the shader to not just block light
            metaInput.Emission = 0;
            //metaInput.Emission = col.rgb; // use this instead if you want the shader to not just block light

            #ifdef EDITOR_VISUALIZATION
                metaInput.VizUV = i.VizUV.xy;
                metaInput.LightCoord = i.LightCoord;
            #endif

            return MetaFragment(metaInput);
        }
        ENDHLSL
    }
		
</details>

## Volumetric Baking Raytracing Pass

The final pass we should add is the raytracing pass. This is used exclusively for baking volumetrics in editor using DirectX 12 hardware raytracing. While not strictly necessary, if this isn't present light will simply pass through any object using this shader during DXR accelerated volumetric baking.

Unity currently only supports hardware raytracing in DX12, so this must be set as the editor's primary graphics API for the pass to compile and show any errors. This is set from Project Settings->Player->Settings For Windows, Mac, Linux->Other Settings. Uncheck "Auto Graphics API for Windows" if its set, add Direct3D12 to the "Graphics APIs for Windows" list, and drag it to the top. This will prompt an editor restart. After you are finished adding this pass, remember to switch back to Direct3D11 and remove Direct3D12 from the list so unity doesn't compile both DX11 and 12 shaders when you build mod crates!

With the editor set to render using DX12, we can add our volumetric raytracing pass. This pass has the name and lightmode tag of "BakedRaytrace". Raytracing shaders are very different from normal rasterization shaders, and a tutorial on writing them is outside the scope of this guide. See [https://coty.tips/raytracing-in-unity/](https://coty.tips/raytracing-in-unity/) ([backup](https://web.archive.org/web/20220517072649/https://coty.tips/raytracing-in-unity/)) for an introduction to these shaders. For now, just copy/paste the following code

```
    Pass{
        Name "BakedRaytrace"
        Tags{ "LightMode" = "BakedRaytrace" }
        HLSLPROGRAM
        //#pragma target 5.0 //Doesn't do anything, Raytracing shaders are always compiled with DXC, which sets it to at least 6.0 
        #pragma raytracing BakedRaytrace
        
        #include "UnityRaytracingMeshUtils.cginc" //Yes, this is in fact a BiRP include. Found in Unity\(Version Number)\Editor\Data\CGIncludes 
        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"

        TEXTURE2D(_MainTex);
        SAMPLER(sampler_MainTex);

        CBUFFER_START(UnityPerMaterial)
            float4 _MainTex_ST;
        CBUFFER_END

        struct RayPayload
        {
            float4 color;
            float3 dir;
        };

        struct AttributeData
        {
            float2 barycentrics;
        };

        struct Vertex
        {
            float2 texcoord;
            // Other per-vertex properties would go here
        };

        //#define UNLIT_IS_EMISSIVE // uncomment if you want your unlit shader to emit light

        [shader("closesthit")] // Only has closest hit program, no miss program
        void BakedRaytrace(inout RayPayload payload, AttributeData attributes : SV_IntersectionAttributes)
        {
            //Intialize payload
            payload.color = float4(0,0,0,1); // Just put black into the output if we aren't treating unlit as emissive
	        payload.dir = float3(1,0,0); // Volumetrics do 0 bounces, output ray direction meaningless

            #if defined(UNLIT_IS_EMISSIVE) 
                uint2 launchIdx = DispatchRaysIndex();
                uint primitiveIndex = PrimitiveIndex();

                uint3 triangleIndicies = UnityRayTracingFetchTriangleIndices(primitiveIndex);
                Vertex v0, v1, v2;

                // Fetch the uv for each vertex
                v0.texcoord = UnityRayTracingFetchVertexAttribute2(triangleIndicies.x, kVertexAttributeTexCoord0);
                v1.texcoord = UnityRayTracingFetchVertexAttribute2(triangleIndicies.y, kVertexAttributeTexCoord0);
                v2.texcoord = UnityRayTracingFetchVertexAttribute2(triangleIndicies.z, kVertexAttributeTexCoord0);
                
                // Interpolate the UV's at the ray hit's barycentric coordinates
                float3 barycentrics = float3(1.0 - attributes.barycentrics.x - attributes.barycentrics.y, attributes.barycentrics.x, attributes.barycentrics.y);
                Vertex vInterpolated;
                vInterpolated.texcoord = v0.texcoord * barycentrics.x + v1.texcoord * barycentrics.y + v2.texcoord * barycentrics.z;

                float4 emission = SAMPLE_TEXTURE2D_LOD(_MainTex, sampler_MainTex, vInterpolated.texcoord * _MainTex_ST.xy + _MainTex_ST.zw, 0);

                payload.color = emission;
            #endif
        }
        ENDHLSL
    }
```

This is about as basic of a raytracing shader as one could ask for. There is only a closest hit program. The rays do no bounces, and thus the output ray direction does not matter. The color of the hit is purely determined by the emissive color, which is either just pure black if we aren't treating our shader as emissive or the main texture's color if we are.

Now that this is finished, switch the main graphics API back to Direct3D11 and remove Direct3D12 from the list. Otherwise Unity will compile both DX11 and 12 shaders when you build mod crates, bloating any mods built from the project and doubling shader compilation time.

# Completed Shader

Here is the completed shader:

<details><summary>Completed Shader</summary>

    Shader "Unlit/Shador"
    {
        Properties
        {
            _MainTex ("Texture", 2D) = "white" {}
        }
        SubShader
        {
            Tags { "RenderType" = "Opaque" "Queue" = "Geometry"}
            LOD 100
    
            Pass
            {
                Name "Forward"
                Tags {"Lightmode" = "UniversalForward"}
    
                HLSLPROGRAM
                #pragma vertex vert
                #pragma fragment frag
            // make fog work
            #pragma multi_compile_fog
            #pragma multi_compile_fragment _ _VOLUMETRICS_ENABLED   
    
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"
    
            struct appdata
            {
                float4 vertex : POSITION;
                float2 uv : TEXCOORD0;
                UNITY_VERTEX_INPUT_INSTANCE_ID
            };
    
            struct v2f
            {
                float3 uv_fogFactor : TEXCOORD0;
                float3 wPos : TEXCOORD1;
                float4 vertex : SV_POSITION;
                UNITY_VERTEX_OUTPUT_STEREO
            };
    
            TEXTURE2D(_MainTex);
            SAMPLER(sampler_MainTex);
    
            CBUFFER_START(UnityPerMaterial)
                float4 _MainTex_ST;
            CBUFFER_END
    
            v2f vert(appdata v)
            {
                v2f o;
                UNITY_SETUP_INSTANCE_ID(v);
                UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
                o.wPos = TransformObjectToWorld(v.vertex.xyz);
                o.vertex = TransformWorldToHClip(o.wPos);
                o.uv_fogFactor.xy = TRANSFORM_TEX(v.uv, _MainTex);
                half clipZ_0Far = UNITY_Z_0_FAR_FROM_CLIPSPACE(o.vertex.z); // normalize the clipspace z-coordinate to 1 near 0 far for platforms that have a different range of clip coordinates
                o.uv_fogFactor.z = unity_FogParams.x * clipZ_0Far;
                return o;
            }
    
            half4 frag(v2f i) : SV_Target
            {
                UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
                half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, i.uv_fogFactor.xy);
    
                // apply fog
                float3 viewDir = i.wPos - _WorldSpaceCameraPos;
                col.rgb = MixFog(col.rgb, viewDir, i.uv_fogFactor.z);
                col = Volumetrics(col, i.wPos);
    
                return col;
            }
            ENDHLSL
        }
    
        Pass
        {
            Name "DepthOnly"
            Tags {"Lightmode" = "DepthOnly"}
    
            HLSLPROGRAM
            #pragma vertex vert
            #pragma fragment frag
                // Depth-only doesn't use fog
                //#pragma multi_compile_fog
                //#pragma multi_compile_fragment _ _VOLUMETRICS_ENABLED   
    
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"
    
                struct appdata
                {
                    float4 vertex : POSITION;
                    UNITY_VERTEX_INPUT_INSTANCE_ID
                };
    
                struct v2f
                {
                    float4 vertex : SV_POSITION;
                    UNITY_VERTEX_OUTPUT_STEREO
                };
    
                /* Don't need textures
                TEXTURE2D(_MainTex);
                SAMPLER(sampler_MainTex);
                */
    
                /* Don't need anything in the cbuffer
                CBUFFER_START(UnityPerMaterial)
                    float4 _MainTex_ST;
                CBUFFER_END
                */
    
                v2f vert(appdata v)
                {
                    v2f o;
                    UNITY_SETUP_INSTANCE_ID(v);
                    UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
                    float3 wPos = TransformObjectToWorld(v.vertex.xyz);
                    o.vertex = TransformWorldToHClip(wPos);
    
                    return o;
                }
    
                half4 frag(v2f i) : SV_Target
                {
                    UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
                // If we aren't outputting SV_Depth, just return 0
                return 0;
            }
            ENDHLSL
        }
    
        Pass
        {
            Name "DepthNormals"
            Tags {"Lightmode" = "DepthNormals"}
    
            HLSLPROGRAM
            #pragma vertex vert
            #pragma fragment frag 
    
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"
    
            struct appdata
            {
                float4 vertex : POSITION;
                float3 normal : NORMAL;
                UNITY_VERTEX_INPUT_INSTANCE_ID
            };
    
            struct v2f
            {
                float4 vertex : SV_POSITION;
                float3 wNormal : NORMAL;
                UNITY_VERTEX_OUTPUT_STEREO
            };
    
            v2f vert(appdata v)
            {
                v2f o;
                UNITY_SETUP_INSTANCE_ID(v);
                UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
    
                float3 wPos = TransformObjectToWorld(v.vertex.xyz);
                o.vertex = TransformWorldToHClip(wPos);
                o.wNormal = TransformObjectToWorldNormal(v.normal, false);
    
                return o;
            }
    
            half4 frag(v2f i) : SV_Target
            {
                UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
                i.wNormal = normalize(i.wNormal);
                return half4(EncodeWSNormalForNormalsTex(i.wNormal), 0.0);
            }
            ENDHLSL
        }
    
        Pass
        {
            Name "Shadowcaster"
            Tags {"Lightmode" = "Shadowcaster"}
    
            HLSLPROGRAM
            #pragma vertex vert
            #pragma fragment frag
    
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Lighting.hlsl"
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Shadows.hlsl"
    
            #pragma multi_compile_vertex _ _CASTING_PUNCTUAL_LIGHT_SHADOW
    
            struct appdata
            {
                float4 vertex : POSITION;
                half3 normal : NORMAL;
                UNITY_VERTEX_INPUT_INSTANCE_ID
            };
    
            struct v2f
            {
                float4 vertex : SV_POSITION;
                UNITY_VERTEX_OUTPUT_STEREO
            };
    
            float3 _LightDirection;
            float3 _LightPosition;
    
            v2f vert(appdata v)
            {
                v2f o;
                UNITY_SETUP_INSTANCE_ID(v);
                UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
                float3 wPos = TransformObjectToWorld(v.vertex.xyz);
                half3 wNorm = TransformObjectToWorldNormal(v.normal, true);
    #if _CASTING_PUNCTUAL_LIGHT_SHADOW
                    float3 wLightDir = normalize(_LightPosition - wPos);
    #else
                    float3 wLightDir = _LightDirection;
    #endif
                    o.vertex = ApplySLZShadowBias(wPos, wNorm, wLightDir);
                    return o;
                }
    
                half4 frag(v2f i) : SV_Target
                {
                    UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
                    return 0;
                }
                ENDHLSL
            }
    
            Pass
            {
                Name "Meta"
                Tags {"Lightmode" = "Meta"}
    
                HLSLPROGRAM
                #pragma vertex vert
                #pragma fragment frag
    
                #pragma shader_feature EDITOR_VISUALIZATION
    
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/MetaInput.hlsl"
    
                struct appdata
                {
                    float4 vertex : POSITION;
                    float2 uv : TEXCOORD0;
                    float2 uv1 : TEXCOORD1;
                    float2 uv2 : TEXCOORD2;
                    UNITY_VERTEX_INPUT_INSTANCE_ID
                };
    
                struct v2f
                {
                    float2 uv : TEXCOORD0;
                    float4 vertex : SV_POSITION;
                    #if defined(EDITOR_VISUALIZATION)
                    float2 VizUV        : TEXCOORD1;
                    float4 LightCoord   : TEXCOORD2;
                    #endif
                    UNITY_VERTEX_OUTPUT_STEREO
                };
    
                TEXTURE2D(_MainTex);
                SAMPLER(sampler_MainTex);
    
                CBUFFER_START(UnityPerMaterial)
                    float4 _MainTex_ST;
                CBUFFER_END
    
                v2f vert(appdata v)
                {
                    v2f o;
                    UNITY_SETUP_INSTANCE_ID(v);
                    UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO(o);
                    o.vertex = UnityMetaVertexPosition(v.vertex.xyz, v.uv1, v.uv2);
                    o.uv = TRANSFORM_TEX(v.uv, _MainTex);
                    #if defined(EDITOR_VISUALIZATION)
                        UnityEditorVizData(v.vertex.xyz, v.uv, v.uv1, v.uv2, o.VizUV, o.LightCoord);
                    #endif
                    return o;
                }
    
                half4 frag(v2f i) : SV_Target
                {
                    UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX(i);
                    half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, i.uv);
                    MetaInput metaInput = (MetaInput)0; //Initialize the struct's memory to 0 so the compiler doesn't complain
                    metaInput.Albedo = 0;
                    //metaInput.Albedo = col.rgb; // use this instead if you want the shader to not just block light
                    metaInput.Emission = 0;
                    //metaInput.Emission = col.rgb; // use this instead if you want the shader to not just block light
    
                    #ifdef EDITOR_VISUALIZATION
                        metaInput.VizUV = i.VizUV.xy;
                        metaInput.LightCoord = i.LightCoord;
                    #endif
    
                    return MetaFragment(metaInput);
                }
                ENDHLSL
            }
    
            Pass{
                Name "BakedRaytrace"
                Tags{ "LightMode" = "BakedRaytrace" }
                HLSLPROGRAM
                //#pragma target 5.0 //Doesn't do anything, Raytracing shaders are always compiled with DXC, which sets it to at least 6.0 
                #pragma raytracing BakedRaytrace
                
                #include "UnityRaytracingMeshUtils.cginc" //Yes, this is in fact a BiRP include. Found in Unity\(Version Number)\Editor\Data\CGIncludes 
                #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
    
                TEXTURE2D(_MainTex);
                SAMPLER(sampler_MainTex);
    
                CBUFFER_START(UnityPerMaterial)
                    float4 _MainTex_ST;
                CBUFFER_END
    
                struct RayPayload
                {
                    float4 color;
                    float3 dir;
                };
    
                struct AttributeData
                {
                    float2 barycentrics;
                };
    
                struct Vertex
                {
                    float2 texcoord;
                    // Other per-vertex properties would go here
                };
    
                #define UNLIT_IS_EMISSIVE // uncomment if you want your unlit shader to emit light
    
                [shader("closesthit")]
                void BakedRaytrace(inout RayPayload payload, AttributeData attributes : SV_IntersectionAttributes)
                {
                    //Intialize payload
                    payload.color = float4(0,0,0,1); 
    	            payload.dir = float3(1,0,0); // Volumetrics do 0 bounces, output ray direction meaningless
    
                    #if defined(UNLIT_IS_EMISSIVE) 
                        uint2 launchIdx = DispatchRaysIndex();
                        uint primitiveIndex = PrimitiveIndex();
    
                        uint3 triangleIndicies = UnityRayTracingFetchTriangleIndices(primitiveIndex);
                        Vertex v0, v1, v2;
    
                        // Fetch the uv for each vertex
                        v0.texcoord = UnityRayTracingFetchVertexAttribute2(triangleIndicies.x, kVertexAttributeTexCoord0);
                        v1.texcoord = UnityRayTracingFetchVertexAttribute2(triangleIndicies.y, kVertexAttributeTexCoord0);
                        v2.texcoord = UnityRayTracingFetchVertexAttribute2(triangleIndicies.z, kVertexAttributeTexCoord0);
                        
                        // Interpolate the UV's at the ray hit's barycentric coordinates
                        float3 barycentrics = float3(1.0 - attributes.barycentrics.x - attributes.barycentrics.y, attributes.barycentrics.x, attributes.barycentrics.y);
                        Vertex vInterpolated;
                        vInterpolated.texcoord = v0.texcoord * barycentrics.x + v1.texcoord * barycentrics.y + v2.texcoord * barycentrics.z;
    
                        float4 emission = SAMPLE_TEXTURE2D_LOD(_MainTex, sampler_MainTex, vInterpolated.texcoord * _MainTex_ST.xy + _MainTex_ST.zw, 0);
    
                        payload.color = emission;
                    #endif
                }
                ENDHLSL
            }
        }
    }

</details>