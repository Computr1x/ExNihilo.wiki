The library provides access to many [effects](https://github.com/Computr1x/ExNihilo/tree/master/ExNihilo/Effects) that allow you to change the color of the image, transform and distort as you wish. You can apply effects to the entire container, or apply it locally to a Visual object to edit single entity.
To demonstrate the effects, we will experiment with this image. All effect will be applied to root container. The code to generate image can be found in [effects unit tests](https://github.com/Computr1x/ExNihilo/blob/master/Tests/EffectTest.cs).  
![Test](https://user-images.githubusercontent.com/44768267/186750253-700c8ba9-ebd6-463c-baf1-e6427affcd02.png)

## Color effects

**Adaptive threshold**  
Bradley Adaptive Threshold filter [[sourse]](https://www.researchgate.net/profile/Gerhard-Roth/publication/220494200_Adaptive_Thresholding_using_the_Integral_Image/links/00b7d52b9d30a2108d000000/Adaptive-Thresholding-using-the-Integral-Image.pdf)  
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Threshold | The threshold to split the image | float | [0, 1] |

![AdaptiveThreshold_0_](https://user-images.githubusercontent.com/44768267/186757279-4c624bb6-cd0a-4c7b-a967-dec84ddac909.png)

---

**Binary threshold**  
Simple binary threshold filtering  
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Threshold | The threshold to split the image | float | [0, 1] |

![BinaryThreshold_0_](https://user-images.githubusercontent.com/44768267/186759088-df762018-ad88-4090-8b03-28d56a460458.png)

---

**BlackWhite**  
Black an white toning  
![BlackWhite_0_](https://user-images.githubusercontent.com/44768267/186759107-bed13f94-61de-47f9-9016-7be163e0336e.png)

---

**Color blindness**  
Color blindness toning
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Mode| The type of color blindness simulator | ColorBlindnessMode | enum |

![ColorBlindness_0_](https://user-images.githubusercontent.com/44768267/186759122-de73bb48-e209-48ce-b470-f7f260b4fc6f.png)

---

**Contrast**  
Alter contrast component
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Amount | The proportion of the conversion | float | [0, float.MaxValue] |

![Contrast_0_](https://user-images.githubusercontent.com/44768267/186759142-ea00be84-337a-4f21-88cc-e0fe5942ff1f.png)

---

**Dithering**  
Apply dither effect to the image [wiki](https://en.wikipedia.org/wiki/Dither)  
![Dithering_0_](https://user-images.githubusercontent.com/44768267/186759193-51c2d2f2-7c82-481f-818e-d57dfc109f0c.png)

---

**FilterMatrix**  
Filter image color by given color matrix.
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Matrix| 5x4 matrix used for transforming the color<br/> and alpha components of an image | ColorMatrix | struct |

![FilterMatrix_0_](https://user-images.githubusercontent.com/44768267/186759213-5f51033a-850b-4917-a562-3d32dd115901.png)

---

**Glow**  
Applies radial glow effect.  
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Radius | The radius of the glow | float | [1, float.MaxValue] |  
| Color | The color of glow | Color| struct |

![Glow_0_](https://user-images.githubusercontent.com/44768267/186759231-02c05831-0f94-4358-951f-fd5169ee2702.png)

---

**Grayscale**  
Applies grayscale toning effect.  
![GrayScale_0_](https://user-images.githubusercontent.com/44768267/186759240-063b1e6f-9cee-42d9-b31e-cff64d983dfc.png)

---

**Histogram Equalization**  
Equalizes the histogram of an image to increases the contrast.  
![HistogramEqualization_0_](https://user-images.githubusercontent.com/44768267/186759276-5ec82a0d-03cb-48a6-8e32-64c91bf073d4.png)

---

**HSB correction**  
Alter image hue, brightness and saturation channel.  
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Hue | The hue shift of the image | int| [-255, 255] |  
| Saturation| The saturation shift of the image | int| [-255, 255] |  
| Brightness| The brightness shift of the image | int| [-255, 255] |

![HSBCorrection_0_](https://user-images.githubusercontent.com/44768267/186759291-a9f6b889-e917-4e1b-a839-ac15a9ded341.png)

---

**Invert**  
Invert the colors of the image.  
![Invert_0_](https://user-images.githubusercontent.com/44768267/186759298-9937b69a-3b06-41e6-b888-839e60a38ef8.png)

---

**Koda chrome**  
Applies a Koda chrome camera toning effect.  
![KodaChrome_0_](https://user-images.githubusercontent.com/44768267/186759314-e651fbfc-343a-41e0-9b9a-f3c57f4134e4.png)

---

**Lightness**  
Alter brightness component.
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Amount| The proportion of the conversion | float | [0, float.MaxValue] |

![Lightness_0_](https://user-images.githubusercontent.com/44768267/186759321-bd164741-4d90-48d6-9a78-22ad15b27064.png)

---

**Lomograph**  
Applies a old Lomograph camera toning effect.  
![Lomograph_0_](https://user-images.githubusercontent.com/44768267/186759331-e9852949-4228-4751-b57c-cca8a123c41a.png)

---

**Opacity**  
Multiplicate alpha component.  
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Amount| The proportion of the conversion | float | [0, 1] |

![Opacity_0_](https://user-images.githubusercontent.com/44768267/186759342-2e102d92-4d9c-4ef6-9fd3-7387f5e130b5.png)

---

**Polaroid**  
Applies a polaroid toning effect.  
![Polaroid_0_](https://user-images.githubusercontent.com/44768267/186759355-e2b35de0-c9ce-41d8-b868-944a133bf4e2.png)

---

**Sepia**  
Applies a sepia toning effect.  
![Sepia_0_](https://user-images.githubusercontent.com/44768267/186759366-be830cf5-edda-4b69-a19b-377dd16c849f.png)

---

**Vignette**  
Applies radial vignette effect.  
![Vignette_0_](https://user-images.githubusercontent.com/44768267/186759393-5cb30410-540c-499a-8231-910dc4ba8eff.png)

## Convultional effects

**BokehBlur**  
Applies bokeh blur effect.  
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Radius| The 'radius' value representing the size <br>of the area to sample | int | [1, int.MaxValue] |  
| Components| The 'components' value representing the <br>number of kernels to use to approximate the bokeh effect | float | [1, int.MaxValue] |  
| Gamma| The gamma highlight factor to use to emphasize<br> bright spots in the source image | float | [1, float.MaxValue] |

![BokehBlur_0_](https://user-images.githubusercontent.com/44768267/186985373-b25379bf-7459-46cb-93de-7fcd2b3a759f.png)

---

**BoxBlur**  
Applies box blur effect. [wiki](https://en.wikipedia.org/wiki/Bokeh)  
| Property | Description | Type | Value |
|----------|-------------|------|------|
| Radius| The 'radius' value representing the size </br>of the area to sample | int | [1, int.MaxValue] |

![BoxBlur_0_](https://user-images.githubusercontent.com/44768267/186985406-0fe35bca-fef3-4ab9-834a-26bbc42382b3.png)

---

**Crystallize**  
Applies crystallization effect.  
| Property | Description | Type | Value |
|----------|-------------|------|------|
| CrystalsCount| The number of crystals into which </br>the image will be divided | int | [1, int.MaxValue] |

![Crystallize_0_](https://user-images.githubusercontent.com/44768267/186985588-f41f56fa-41da-408b-9e44-5fed1c455e98.png)

---

**GaussianBlur**  
Applies gaussian blue effect. [wiki](https://en.wikipedia.org/wiki/Gaussian_blur)  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Sigma| The 'sigma' value representing </br>the weight of the blur | float | [0, 1] |

![GaussianBlur_0_](https://user-images.githubusercontent.com/44768267/186985626-f594767e-928c-4798-ba7c-bedee579485b.png)

---

**GaussianSharpen**  
Applies gaussian sharp effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Sigma| The 'sigma' value representing the weight of the blur | float | [0, 1] |

![GaussianSharpen_0_](https://user-images.githubusercontent.com/44768267/186985644-117b045c-cb03-49e4-96f4-3147916e2171.png)

---

**OilPaint**  
Alters the colors of the image recreating an oil painting effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Levels| The number of intensity levels. <br>Higher values result in a broader range of color <br>intensities forming part of the result image | int | [1, int.MaxValue] |
| BrushSize| The number of neighboring pixels used in <br>calculating each individual pixel value | int | [1, int.MaxValue] |

![OilPaint_0_](https://user-images.githubusercontent.com/44768267/186985667-edb85728-86b7-4db5-aff8-0aa9e95e8d87.png)

---

**Pixelate**  
Pixelate image by given pixel size.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| PixelSize| The size of the pixels | int | [1, int.MaxValue] |

![Pixelate_0_](https://user-images.githubusercontent.com/44768267/186985687-ad932c1d-c751-4726-9544-48c23d0e98fb.png)

---

**Quantize**  
Applies quantization effect.

![Quantize_0_](https://user-images.githubusercontent.com/44768267/186985708-6d504e79-9818-4fb0-b919-229c2b69c055.png)

## Distortional effects

---

**Bulge**  
Apply bulge effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Point| Center of bulge effect | Point | object |  
| Radius| Radius of effect | float | [1, float.MaxValue] |  
| Strenght| Amount of bulge | float | [0, 1] |

![Bulge_0](https://user-images.githubusercontent.com/44768267/194776523-ffd5c2c3-3492-4c74-83ab-9481da347790.png)

---

**RgbShift**  
Shift pixels per channel on defined offset value.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Offset| Shift offset value by all channel | int | [int.MinValue, int.MaxValue] |  
| BlueYOffset| Shift y offset value by blue channel | int | [int.MinValue, int.MaxValue] |  
| GreenYOffset| Shift y offset value by green channel | int | [int.MinValue, int.MaxValue] |  
| RedYOffset| Shift y offset value by red channel | int | [int.MinValue, int.MaxValue] |  
| BlueXOffset| Shift x offset value by blue channel | int | [int.MinValue, int.MaxValue] |  
| GreenXOffset| Shift x offset value by green channel | int | [int.MinValue, int.MaxValue] |  
| RedXOffset| Shift x offset value by red channel | int | [int.MinValue, int.MaxValue] |

![RgbShift_0](https://user-images.githubusercontent.com/44768267/194776511-3623763b-4d96-4e0b-8254-f47132a629bf.png)


---

**Ripple**  
Apply ripple effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Point| Center of bulge effect | Point | object |  
| Radius| Radius of effect | float | [1, float.MaxValue] |  
| WaveLength| The size of the pixels | float | [1, float.MaxValue] |  
| TraintWidth| The size of the pixels | float | [1, float.MaxValue] |

![Ripple_0](https://user-images.githubusercontent.com/44768267/194776503-e293fe6a-1bb5-44cb-b7f4-30947f4c97f0.png)

---

**Slices**  
Apply slice effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Seed| Randomization seed value | int | [0, int.MaxValue] |  
| Count| Count of slices | int | [1, int.MaxValue] |  
| MinOffset| Min value of slice shift | int | [int.MinValue, int.MaxValue] |  
| MaxOffset| Max value of slice shift | int | [int.MinValue, int.MaxValue] |  
| SliceHeight| Height of the slice | int | [1, int.MaxValue] |

![Slices_0](https://user-images.githubusercontent.com/44768267/194776491-dbb5e164-ffa6-485d-836a-a9cc8c5ae91c.png)

---

**SlitScan**  
Apply slit scan effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Time| SlitScan time value | float | [0, 2] |

![SlitScan_0](https://user-images.githubusercontent.com/44768267/194776449-6a0cc94a-ed28-4184-8623-f6915adf93da.png)

---

**Swirl**  
Apply swirl effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Point| Center of effect | Point | object |  
| Radius| Radius of effect | float | [1, float.MaxValue] |  
| Degree| Swirl angle in degrees | float | [1, float.MaxValue] |
| Twists| Swirl twists count | float | [1, float.MaxValue] |  

![Swirl_0](https://user-images.githubusercontent.com/44768267/194776438-b0310133-f26e-443e-9ee8-2a2205d1833d.png)

---

**Wave**  
Apply wave effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| WaveLength| Wave length | float | [1, float.MaxValue] |  
| Amplitude| Wave amplitude | float | [1, float.MaxValue] |  
| Type| Type of wave | WaveType | enum |  

![Wave_0](https://user-images.githubusercontent.com/44768267/194776429-f33d0612-a547-499c-9987-dedd07d952b9.png)


## Noise effects

---

**GaussianNoise**  
Apply gaussian noise effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Seed| Randomization seed value | int | [0, int.MaxValue] |  
| Opacity| Noise opacity | float | [0, 1] |  
| Monochrome| Define is noise monochrome or not | bool | [false, true] |  

![GaussianNoise_0](https://user-images.githubusercontent.com/44768267/194776411-53df7ae8-9d45-4f4d-9f54-bb49ef9d5f17.png)

---

**PerlinNoise**  
Apply perlin noise effect.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Seed| Randomization seed value | int | [0, int.MaxValue] |  
| Octaves| The number of octaves control the amount<br> of detail of Perlin noise | int | [1, int.MaxValue] |  
| Persistence| A multiplier that determines how quickly<br> the amplitudes diminish for each successive<br> octave in a Perlin-noise function | float | [0, 1] |  
| Opacity| Noise opacity | float | [0, 1] |  
| Monochrome| Define is noise monochrome or not | bool | [false, true] |  

![PerlinNoise_0](https://user-images.githubusercontent.com/44768267/194877841-02573987-fcb6-42a1-b85a-34e9b147af8e.png)

## Transform effects

---

**Crop**  
Apply cropping operation on the visual.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Area| Rectangle - structure that specifies the portion of the image object to retain | Rectangle | object |  

![Crop_0](https://user-images.githubusercontent.com/44768267/194775495-ae022a7e-4515-4a1e-a866-d1c5ca843759.png)

---

**EntropyCrop**  
Apply entropy cropping operation on the visual.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Threshold| The threshold for entropic density | float | [0, 1] |  

![EntropyCrop_0](https://user-images.githubusercontent.com/44768267/194775489-cbd0453f-730c-427e-a5c4-7320f6ff3574.png)

---

**Flip**  
Apply flipping operation on the visual.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Mode| The flip mode | FlipMode | enum |  

![Flip_0](https://user-images.githubusercontent.com/44768267/194775484-06af46b0-7e68-4b8b-8236-a351e0e1474a.png)

---

**Pad**  
Apply padding operation on the visual.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Width| The new width | int | [1, int.MaxValue] |  
| Height| The new height | int | [1, int.MaxValue] |  

![Pad_0](https://user-images.githubusercontent.com/44768267/194775470-17d74e28-7e95-411a-bd55-25f204e9d5c3.png)

---

**PolarCoordinates**  
Apply translation of Euclidean coordinates to Polar coordinats and vise versa.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| ConversionType| Polar conversation type | PolarConversionType | enum |  

![PolarCoordinates_0](https://user-images.githubusercontent.com/44768267/194775463-da3a11e1-bc49-4340-ac7f-ec70170e6341.png)

---

**Resize**  
Apply resize operation on the visual.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Width| The target width | int | [1, int.MaxValue] |  
| Height| The target height | int | [1, int.MaxValue] |  

![Resize_0](https://user-images.githubusercontent.com/44768267/194775460-e114cdcd-c344-4e58-9f1f-0e58a8bf6ac0.png)

---

**Rotate**  
Apply rotation operation on the visual.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| Degree| Amount of rotation in degrees | float | [-360,360] |  

![Rotate_0](https://user-images.githubusercontent.com/44768267/194775455-dbafe493-46d6-4c11-8b84-c807f8fa7c29.png)

---

**Scale**  
Apply scale operation on the visual.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| XScale| Amount of scale by x axis | float | [0, float.MaxValue] |  
| YScale| Amount of scale by y axis | float | [0, float.MaxValue] |  

![Scale_0](https://user-images.githubusercontent.com/44768267/194775442-e684000e-bebf-4176-9e50-5205eab1f824.png)

---

**Shift**  
Apply shift operation on the visual.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| XShift| Amount of shift by x axis | float | [float.MinValue, float.MaxValue] |  
| YShift| Amount of shift by y axis | float | [float.MinValue, float.MaxValue] |  


![Shift_0](https://user-images.githubusercontent.com/44768267/194775435-2b347255-4fe5-4357-a25e-52ff6de323d4.png)

---

**Skew**  
Apply skew operation on the visual.  
| Property | Description | Type | Value |
|----------|-------------|------|-------|
| XDegree| The X angle, in degrees | float | [-90,90] |  
| YDegree| The Y angle, in degrees | float | [-90,90] |  

![Skew_0](https://user-images.githubusercontent.com/44768267/194775428-c6617c03-6d8f-4619-b799-2787d56e6b87.png)
