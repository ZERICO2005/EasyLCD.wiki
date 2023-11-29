# About EasyLCD

EasyLCD is an SDL2 wrapper, and was built to make it easy to quickly display a `void* buffer` inside of a window. It was also built to make simulating an LCD on an embedded device simple, being able to handle a variety of different pixel formats. EasyLCD will be avaiable in both C (Struct Pointers) and C++ (Classes).

Example Code:
```
int main() {
	// EasyLCD Setup
	EasyLCD_Config config;
	EasyLCD_Config_All(&config, 640, 480, EasyLCD_Format_RGB888, 0);
	EasyLCD_Context context;
	if (EasyLCD_Initialize(&context, &config, 2, 0)) {
		return -1; // Failed to initialize SDL2
	}
	
	// Rendering Code
	static uint8_t image[640 * 480 * 3];
	renderImage(image);
	
	// EasyLCD Display
	EasyLCD_Output(&context,(void*)image,sizeof(image));
	
	// EasyLCD Terminate
	EasyLCD_Terminate(&context);
	
	return 0;
}
```

# EasyLCD_Config

`int EasyLCD_Config_Clear(EasyLCD_Config* config)`<br>
Clears EasyLCD_Config to 0's

`int EasyLCD_Config_All(EasyLCD_Config* config, size_t resX, size_t resY, int format, uint8_t padding)`<br>
Used to intialize EasyLCD_Config. Padding is typically 0 or 4.

`int EasyLCD_Config_Resolution(EasyLCD_Config* config, size_t resX, size_t resY)`<br>
Updates the resolution of EasyLCD_Config

`int EasyLCD_Config_Format(EasyLCD_Config* config, int format)`<br>
See enum EasyLCD_Format for available pixel formats.

`int EasyLCD_Config_Padding(EasyLCD_Config* config, uint8_t padding)`<br>
Padding is typically 0 or 4.

# EasyLCD_Context

## Primary Functions

`int EasyLCD_Initialize(EasyLCD_Context* context, const EasyLCD_Config* config, uint8_t bufferCount, int windowResize)`<br>
Initializes an EasyLCD_Context along with a SDL2 window and renderer. Supports either 2 or 3 buffers.

`int EasyLCD_Terminate(EasyLCD_Context* context)`<br>
Terminates/Destroys an EasyLCD_Context along with a SDL2 window and renderer.

`int EasyLCD_Output(EasyLCD_Context* context, const void* buffer, size_t maxLength)`<br>
Outputs/displays a new frame.

`int EasyLCD_Clear(EasyLCD_Context* context)`<br>
Clears all display buffers.

`int EasyLCD_ClearColor(EasyLCD_Context* context, uint32_t color)`<br>
Clears all display buffers to a specific color.

## Color Palette

`int EasyLCD_SetPalette(EasyLCD_Context* context, const void* palette, size_t paletteLength)`<br>
Used to set the color palette. Up to 65536 colors.

## Scaling and Flipping
`enum EasyLCD_Scaling`
* EasyLCD_Scaling_Integer (Only affects user window resizing, otherwise it is the same as Nearest-Neighbor)
* EasyLCD_Scaling_NearestNeighbor
* EasyLCD_Scaling_Linear
* EasyLCD_Scaling_IntegerLinear (Integer scaling, then linear scaling to fit the dimensions)

`int EasyLCD_AllowWindowResize(int allowWindowResize)`<br>
Set if the user is allowed to resize the window or not

`int EasyLCD_ScalingMethod(int scalingMethod)`<br>
See enum EasyLCD_Scaling for available scaling methods

`int EasyLCD_IntegerScaling(EasyLCD_Context* context, int scale)`<br>
Scales the window by an integer amount.

`int EasyLCD_FloatScaling(EasyLCD_Context* context, float scale)`<br>
Scales the window by an arbitrary amount.

`int EasyLCD_FixedScaling(EasyLCD_Context* context, int fixedResX, int fixedResY)`<br>
Scales the buffer to a fixed window size.

`enum EasyLCD_Flip`
* EasyLCD_Flip_Vertical
* EasyLCD_Flip_Horizontal
* EasyLCD_Flip_Rotate

`int EasyLCD_Flip(EasyLCD_Context* context, int flipFlag)`<br>
See enum EasyLCD_Flip for flipping flags

# EasyLCD_Structs

```
struct EasyLCD_Config {
	size_t resX;
	size_t resY;
	int format;
	uint8_t padding;
	size_t pitch;
	size_t size;
}; typdef struct EasyLCD_Config EasyLCD_Config;
```

```
struct EasyLCD_Context {
	uint8_t bufferCount;
	uint8_t bufferIndex;
	uint8_t* bufferArray[3];
	size_t bufferSize[3];
	uint8_t* srcPalette;
	size_t srcPaletteSize;
	uint8_t* dstPalette;
	size_t dstPaletteSize;
	EasyLCD_Config config;
	int flipMode; 
	int scaleMode;
		int integerScale;
		float floatScale;
		int fixedResX;
		int fixedResY;
	SDL_Renderer* renderer;
	SDL_Window* window;
	SDL_Texture* texture;
} typdef struct EasyLCD_Context EasyLCD_Context;
```