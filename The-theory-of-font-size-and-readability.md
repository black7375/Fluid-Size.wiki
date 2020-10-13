:rotating_light:**NOTICE**:rotating_light:

I used `https://render.githubusercontent.com/render/math?math=` as a tool for loading formulas, but there may be errors when loading..  
Please refer to the attached LaTeX code.
* [A hack for showing LaTeX formulas in GitHub markdown.md](https://gist.github.com/a-rodin/fef3f543412d6e1ec5b6cf55bf197d7b)

If you find the error, I would appreciate it if you correct it.

---
**[:kr:  Korean Docs(한국어)](https://black7375.tumblr.com/post/617559750421446656/)**

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Triger](#Triger)
- [Background](#background)
    - [Inspired](#inspired)
    - [Visual Angle](#visual-angle)
- [Visual Angle Formulas](#visual-angle-formulas)
    - [Basic Formula](#basic-formula)
    - [Convert to familiar units](#convert-to-familiar-units)
        - [`Point` Height](#point-height)
        - [`Point` to `Pixel` && Redefined](#point-to-pixel--redefined)
    - [Summary](#summary)
- [Scale for devices](#scale-for-devices)
    - [Responsive](#responsive)
    - [Responsive Fluid](#responsive-fluid)
    - [Limited Fluid](#limited-fluid)
        - [CSS Lock](#css-lock)
        - [In `$min-size` + `$very-small-vw` form](#in-min-size--very-small-vw-form)
    - [Summary](#summary-1)
- [Apply](#apply)
    - [Relation && Typical value](#relation--typical-value)
    - [Calculates](#calculates)
    - [`Fluid Size` Calculation Process](#fluid-size-calculation-process)
    - [Summary](#summary-2)
- [Reference](#reference)

<!-- markdown-toc end -->

## Triger

While looking at responsive webs and patterns, I wondered how to determine the size.  
I didn't want to perfunctory decide like the phone size by `16px`, desktop by `20px`.

I wanted to be flexible in a wide variety of devices.

## Background
### Inspired
Text can be sized, such as the units `mm` and `px`, which are displayed on the screen.  
However, these sizes should change according to the size of the screen, the distance between the eyes and the screen.

So, what units can be used to satisfy various devices, resolutions, and distances?

Anyone who remembers the [stellar parallax](https://en.wikipedia.org/wiki/Stellar_parallax) in astronomy,  
![ParallaxeV2](https://user-images.githubusercontent.com/25581533/89012099-19d46780-d301-11ea-8f2d-d88ba2dadbb0.png)  
you may have come across the concept of [`minute and second of arc`](https://en.wikipedia.org/wiki/Minute_and_second_of_arc).

This criterion([`Visual Angle`](https://en.wikipedia.org/wiki/Visual_angle)) is used to determine whether letters can be read.  
A typical example is the principle of [eye examination](https://en.wikipedia.org/wiki/Eye_examination).
* [Visual Acuity by Michael Kalloniatis and Charles Luu](https://webvision.med.utah.edu/book/part-viii-psychophysics-of-vision/visual-acuity/)

![visual_angle](https://user-images.githubusercontent.com/25581533/89012951-8e5bd600-d302-11ea-8322-a35f884f4e38.jpg)

### Visual Angle
![KallSpat4](https://user-images.githubusercontent.com/25581533/89015582-ccf38f80-d306-11ea-84b4-9c10107c5fa5.jpg)

For example, a visual acuity of `1.0` is enough to be able to recognize the optotype "**Illiterate `E`**", which is a `5 arc minutes` visual angle.  
This means that the resolution should be enough to distinguish the visual angle of `1 arc minutes`.


![KallSpat5](https://user-images.githubusercontent.com/25581533/89015594-d11fad00-d306-11ea-86eb-1c4ed9ea6f83.jpg)
![output_4180063499](https://user-images.githubusercontent.com/25581533/89015314-5c4c7300-d306-11ea-99c1-fdb202cf01e0.jpg)

## Visual Angle Formulas

### Basic Formula

Visual angle and visual measurement principle can be applied to various devices.
![view-distance](https://user-images.githubusercontent.com/25581533/82766340-cc71e080-9e0d-11ea-8268-7c965e6544c0.jpeg)

Assessing readability based on `Arc Minutes` figures is as follows:
- `10~12`: Minimum size to read
- `16`: Time-critical minimum size
- `20`: Optimal size

Here is a formula that calculates the height of the text we need to figure out.
It was assumed that ![D](https://render.githubusercontent.com/render/math?math=\large%20D) and ![V](https://render.githubusercontent.com/render/math?math=\large%20V) were known.

![formula](https://render.githubusercontent.com/render/math?math=\huge%20H%20=%201000%20\times%20D%20\times%20\tan({V%20\over%2060}))
```latex
H = 1000 \times D \times \tan({V \over 60})
```

![Screenshot_2020-05-08 Human Factors Design Guidance - 812360_humanfactorsdesignguidance pdf](https://user-images.githubusercontent.com/25581533/89019782-5e660000-d30d-11ea-89c3-76b902d4fce0.png)
- ![H](https://render.githubusercontent.com/render/math?math=\large%20H): Symbol Height(`Millimeter`)
- ![D](https://render.githubusercontent.com/render/math?math=\large%20D): Distance to Screen(`Meter`)
- ![V](https://render.githubusercontent.com/render/math?math=\large%20V): Visual Angle(`Arc Minutes`)


![H](https://render.githubusercontent.com/render/math?math=\large%20H) is the goal and I called it `fit size`.

### Convert to familiar units

#### `Point` Height
If you do some processing on this, you can get a `point` unit value  with a simple substitution.

**Cub function**

Based on the two expressions:

![formula](https://render.githubusercontent.com/render/math?math=\huge%20H_s%20=%20\frac{S}{\sqrt{R^2%20%2B%201}})
```latex
H_s = \frac{S}{\sqrt{R^2 + 1}}
```
- ![H_s](https://render.githubusercontent.com/render/math?math=\large%20H_s): Inch based Height(`Inch`)
- ![S](https://render.githubusercontent.com/render/math?math=\large%20S): Screen's Diagonal(`Inch`)

![formula](https://render.githubusercontent.com/render/math?math=\huge%20R%20=%20{w%20\over%20h})
```latex
R = {w \over h}
```
- ![R](https://render.githubusercontent.com/render/math?math=\large%20R): Aspect ratio(`Number`)
- ![w](https://render.githubusercontent.com/render/math?math=\large%20w): Horizontal Resolution(`Pixel`)
- ![h](https://render.githubusercontent.com/render/math?math=\large%20h): Vertical Resolution(`Pixel`)

**Result**

This equation is derived.

![formola](https://render.githubusercontent.com/render/math?math=\huge%20T%20=%20H%20\times%20{h%20\over%20H_s}%20\div%2072)
```latex
T = H \times {h \over H_s} \div 72
```
- ![T](https://render.githubusercontent.com/render/math?math=\large%20T): Text Height(`Point`)


Very simple, right?  
All numbers are assumed to be positive:

![formula](https://render.githubusercontent.com/render/math?math=\huge%20T%20=%20\frac{125%20\times%20D%20\times%20\tan({V%20\over%2060})%20\times%20\sqrt{w^2%20%2B%20h^2}}{9%20\times%20S})
```latex
T = \frac{125 \times D \times \tan({V \over 60}) \times \sqrt{w^2 + h^2}}{9 \times S}
```

**Other units cleanup**
- ![D_{mm}](https://render.githubusercontent.com/render/math?math=\large%20D_{mm}): `Meter` * `0.001` => `Millimeter`
- ![\tan()](https://render.githubusercontent.com/render/math?math=\large%20\tan()): `Arc Minutes` * `π / (180 * 60)` => `Radian` (The basic unit of trigonometric functions is `Radian`.)

![formula](https://render.githubusercontent.com/render/math?math=\huge%20T%20=%20\frac{D_{mm}%20\times%20\tan({\pi%20\times%20V%20\over%2010800})%20\times%20\sqrt{w^2%20%2B%20h^2}}{72%20\times%20S})
```latex
T = \frac{D_{mm} \times \tan({\pi \times V \over 10800}) \times \sqrt{w^2 + h^2}}{72 \times S}
```

#### `Point` to `Pixel` && Redefined

Finally, you can convert `Point` to `Pixel` units used on the web.
- [CSS Length Explained](https://hacks.mozilla.org/2013/09/css-length-explained/)

CSS standards are 96dpi, so multiply by ![formula](https://render.githubusercontent.com/render/math?math=\Large%20{96%20\over%2072}%20=%20{4%20\over%203}) to finish.

![formula](https://render.githubusercontent.com/render/math?math=\huge%20T%20=%20\frac{D%20\times%20\tan({\pi%20\times%20V%20\over%2010800})%20\times%20\sqrt{w^2%20%2B%20h^2}}{54%20\times%20S})
```latex
T = \frac{D \times \tan({\pi \times V \over 10800}) \times \sqrt{w^2 + h^2}}{54 \times S}
```
- ![T](https://render.githubusercontent.com/render/math?math=\large%20T): Text Height(`Pixel`)
- ![D](https://render.githubusercontent.com/render/math?math=\large%20D): Distance to Screen(`Millimeter`)
- ![V](https://render.githubusercontent.com/render/math?math=\large%20V): Visual Angle(`Arc Minutes`)
- ![S](https://render.githubusercontent.com/render/math?math=\large%20S): Screen's Diagonal(`Inch`)
- ![w](https://render.githubusercontent.com/render/math?math=\large%20w): Horizontal Resolution(`Pixel`)
- ![h](https://render.githubusercontent.com/render/math?math=\large%20h): Vertical Resolution(`Pixel`)

In addition,

![ppi](https://render.githubusercontent.com/render/math?math=\huge%20ppi%20=%20{\sqrt{w^2%20%2B%20h^2}%20\over%20S})
```latex
ppi = {\sqrt{w^2 + h^2} \over S}
```
is a `ppi`, so if you know the `ppi` value in advance,

![formula](https://render.githubusercontent.com/render/math?math=\huge%20T%20=%20\frac{D%20\times%20\tan({\pi%20\times%20V%20\over%2010800})%20\times%20ppi}{54})
```latex
T = \frac{D \times \tan({\pi \times V \over 10800}) \times ppi}{54}
```
It can be processed more simply as above.

### Summary

It can be calculated with 5 factors.
- Distance to Screen
- Visual Angle
- Screen's Diagonal
- Horizontal Resolution
- Vertical Resolution

## Scale for devices

Visual angles allow us to get the `fit size` for each device.  
However, it is practically difficult to target an infinite number of devices.

Therefore, we need to use a few standard devices.  
We have to think about how to fill the gap.

### Responsive

Provides `fit size` for breakpoints of each standard device with [media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries).

**Assume**
- 3 breakpoints total:  `480px`, `768px`, `1280px`.
- `Fit sizes` are calculated: `18.75px`, `16px`, `17.73px`

![responsive](https://user-images.githubusercontent.com/25581533/90850237-a3a3ad80-e360-11ea-919e-c5714db99ce7.gif)

**Example**
```scss
body {
  font-size: 16px;
}

@media (min-width:480px) {
body {
    font-size: 18.75px;
  }
}

@media (min-width:768px) {
  body {
    font-size: 16px;
  }
}

@media (min-width:1280px) {
  body {
    /* Never get larger than this */
    font-size: 16.73px;
  }
}
```

Static in size, with the disadvantage of changing only at breakpoints.

### Responsive Fluid

Use [viewports](https://developer.mozilla.org/en-US/docs/Glossary/Viewport) that can be set based on the area of the area currently visible.

like this

![formula](https://render.githubusercontent.com/render/math?math=\huge%20vw%20=%20{T%20\over%20w}%20\times%20100)
```latex
vw = {T \over w} \times 100
```
- ![vw](https://render.githubusercontent.com/render/math?math=\large%20vw): Text Size(`VW`)
- ![T](https://render.githubusercontent.com/render/math?math=\large%20T): Text Size(`Pixel`)
- ![w](https://render.githubusercontent.com/render/math?math=\large%20w): Horizontal Resolution(`Pixel`)

Using `vw`, you can always display the same ratio.  
However, there is no guarantee that the same ratio is the `fit size`.


For example, if the ratio based on 2000px is applied equally to a 500px screen, it will be very small.
- `1vw` at `2000px`: `20px`;
- `1vw` at `500px`: `5px`

That's why we really need responsive.

![fluid+responsive](https://user-images.githubusercontent.com/25581533/90850248-a900f800-e360-11ea-8792-a5231d11d3ea.gif)

**Example**
```scss
body {
  font-size: 16px;
}

@media (min-width:480px) {
body {
    font-size: 3.91vw;
  }
}

@media (min-width:768px) {
  body {
    font-size: 2.08vw;
  }
}

@media (min-width:1280px) {
  body {
    /* Never get larger than this */
    font-size: 1.31vw;
  }
}
```

Still the size change is severe.

### Limited Fluid

To reduce the size change, you can use [`calc()`](https://developer.mozilla.org/ko/docs/Web/CSS/calc) to consider the `$min-size` + `$very-small-vw`.

Now, we have to think about how the `$very-small-vw` will be made.  
But fortunately, there is a pioneer.

#### CSS Lock
It uses It sets the `$min size`, `$max-size`, `$min-width` and `$max-width` to allow fluid resizing between the two.  
This called `CSS locks`.

Here’s the math, with credit to Mike Riethmuller:  
![formula](https://render.githubusercontent.com/render/math?math=\huge%20F%20=%20T_m%20%2B%20((T_M%20-%20T_m)%20\times%20\frac{100vw%20-%20w_m}{w_M%20-%20w_m}))
```latex
F = T_m + ((T_M - T_m) \times \frac{100vw - w_m}{w_M - w_m})
```
- ![F](https://render.githubusercontent.com/render/math?math=\large%20F): Fluid Size(`Calc()`)
- ![T_m](https://render.githubusercontent.com/render/math?math=\large%20T_m): Minimum Text Size(`Pixel`)
- ![T_M](https://render.githubusercontent.com/render/math?math=\large%20T_M): Maximum Text Size(`Pixel`)
- ![w_m](https://render.githubusercontent.com/render/math?math=\large%20w_m): Minimum Width(`Pixel`)
- ![w_M](https://render.githubusercontent.com/render/math?math=\large%20w_M): Maximum Width(`Pixel`)

The expression is tidy.  
But if there is one drawback, it is expressed as follows and is not abbreviated.
```css
calc(16px + ((17.73px - 16px) * ((100vw - 768px) / (1280px - 768px)));
```

It may cause performance problems.

#### In `$min-size` + `$very-small-vw` form
Let's make it the ideal form that we first envisioned.

**Cub function**

Based on the two expressions:

![formula](https://render.githubusercontent.com/render/math?math=\huge%20F_r%20=%20\frac{T_M%20-%20T_m}{w_M%20-%20w_m})
```latex
F_r = \frac{T_M - T_m}{w_M - w_m}
```
- ![F_r](https://render.githubusercontent.com/render/math?math=\large%20F_r): Fluid Rate(`Number`)

![formula](https://render.githubusercontent.com/render/math?math=\huge%20F_b%20=%20T_m%20-%20(F_r%20\times%20w_m))
```latex
F_b = T_m - (F_r \times w_m)
```
- ![F_b](https://render.githubusercontent.com/render/math?math=\large%20F_b): Based Size(`Pixel`)

**Result**

Combine like this.

![formola](https://render.githubusercontent.com/render/math?math=\huge%20F%20=%20\pm%20F_b%20%2B%20(100%20\times%20F_r)vw)
```latex
F = \pm F_b + (100 \times F_r)vw
```

Shall we actually put in a value?
- ![F_r](https://render.githubusercontent.com/render/math?math=\large%20F_r): `0.00338`
- ![F_b](https://render.githubusercontent.com/render/math?math=\large%20F_b): `13.405px`
- ![F](https://render.githubusercontent.com/render/math?math=\large%20F): `calc(13.405px + 0.33789vw)`

Yes!! Now we've achieved the form we want :tada::tada:

![fluid+limited](https://user-images.githubusercontent.com/25581533/90850521-67248180-e361-11ea-95be-5c8ba0f7b202.gif)

One is less because it is specified as a range.

**Example**
```scss
body {
  font-size: 16px;
}

// fluid-size(18.75px, 16px, 480px, 768px);
@media (min-width:480px) {
body {
    font-size: calc(-0.9548611111vw + 23.33px);
  }
}

// fluid-size(16px, 17.73px, 768px, 1280px);
@media (min-width:768px) {
  body {
    font-size:calc(0.33789vw + 13.405px);
  }
}
```

The size can be fluid and within a defined range.  
The change is even smooth.

### Summary

- Provides the size to each device with a media query.
- With `vw`, you can resize according to the ratio of your device.
- It can be limited by a range of sizes and widths.

## Apply

### Relation && Typical value

The relationship by formula is as follows:

**with Distance(+, Positive)**

The longer the distance, the smaller the angle, so the larger the size.

Mobile(`200~400 mm`) < Tablet(`300~500 mm`) < Monitor(`400~800 mm`)
![reading distance](https://user-images.githubusercontent.com/25581533/89034174-f83aa680-d327-11ea-8e98-b5741b728da6.png)


**with Resolution(+, Positive)**

The higher the resolution, the smaller the ratio on the screen, so the larger the size.

Mobile(`1136x640~2688x1242 px`) < Tablet(`1280x800~2732x2048 px`) < Monitor(`1920x1080~5120x2880 px`)

Breakpoints for each device can be found at the following website.
- [Media Queries for Standard Devices](https://css-tricks.com/snippets/css/media-queries-for-standard-devices/)
- [Responsive breakpoints in 2020](https://howto-wordpress-tips.com/responsive-breakpoints-tutorial/)
- [Screen Resolution Stats Worldwide](https://gs.statcounter.com/screen-resolution-stats)

In the case of high resolution, it should be considered to be scaled.
- [Display resolution](https://en.wikipedia.org/wiki/Display_resolution)
- [5K resolution](https://en.wikipedia.org/wiki/5K_resolution)
- [Mobile design 101: pixels, points and resolutions](https://blog.fluidui.com/designing-for-mobile-101-pixels-points-and-resolutions/)

**with Screen Size(-, Inverse)**

The larger the screen, the smaller the size.

Monitor(`24~32 in`) < Tablet(`7~12.9 in`) < Mobile(`4~6.5 in`)

**Typical value**

Tablets and phones are assumed to be used vertically, and scaling values are considered.

| **Values**      |                    |                       |                                 |                               |
|-----------------|-------------------:|----------------------:|--------------------------------:|------------------------------:|
| **Monitor**     | **Distance(`mm`)** | **Screen Size(`in`)** | **Horizontal Resolution(`px`)** | **Vertical Resolution(`px`)** |
| min             |                400 |                    24 |                            1920 |                          1080 |
| max             |                800 |                    32 |                            5120 |                          2880 |
| **Tablet**      |                    |                       |                                 |                               |
| min             |                300 |                     7 |                             800 |                          1280 |
| max             |                500 |                  12.9 |                            2048 |                          2732 |
| **Phone**       |                    |                       |                                 |                               |
| min             |                200 |                     4 |                             640 |                          1136 |
| max             |                400 |                   6.5 |                            1242 |                          2688 |
|                 |                    |                       |                                 |                               |
| **Criteria**    |                    |                       |                                 |                               |
| High-resolution |                600 |                    27 |                            2560 |                          1440 |
| Desktop         |                600 |                    24 |                            1920 |                          1080 |
| Laptop          |                500 |                    14 |                            1280 |                           720 |
| Tablet          |                400 |                  10.2 |                             768 |                          1024 |
| Phone           |                300 |                     5 |                             480 |                           854 |


### Calculates

I calculated the ideal values before making the code.  
At first, when calculating based on 20`arc min`, the values were too small that I was embarrassed, so I found a suitable value and 60`arc min` came out.

| **Device**      | 20`arc min`(`px`) | 60`arc min`(`px`) |
|-----------------|------------------:|------------------:|
| High-resolution |              7.03 |              21.1 |
| Desktop         |              5.93 |              17.8 |
| Laptop          |              5.65 |             16.95 |
| Tablet          |              5.41 |             16.23 |
| Phone           |              6.33 |                19 |


**Have a problem?**

Under the following conditions([Demo](https://codepen.io/black7375/pen/qBZqMbm?editors=0100) - Try menu `View Compiled SCSS`.):
- `10.2″` screen
- displaying at 1920 by 720 `pixels`
- `818 millimeters` away
- `20 arc min`

Result is `17.72 px`.

The formula doesn't seem to have a big problem.  
I think it's based on modern high-resolution devices.

### `Fluid Size` Calculation Process

As you can see, it's too complicated and there are a lot of things you need.

So, I set the **default values for five devices**(High-resolution, Desktop, Laptop, Tablet, Phone), and if **only one size value is required**, it is converted to a value for each device.  
Besides, the [Wiki:API](https://github.com/black7375/fluid-size/wiki/API) is almost the same.  

The calculation process is as follows:
1. Size specification
2. Angle calculations in the devices that would look the smallest(or can you specify which device to reference?, [Options:device](https://github.com/black7375/Fluid-Size/wiki/API#2-device))
3. Generate a `fit size` for each device based on the angle
4. Provides fluidity between devices


**Converted Sample**

```scss
 // Code
body {
  @include font-size(16px);
}

/** Tentative Result
 * INFO
 * Basis Angle: min angle device(Tablet)
 *
 * SIZES
 * Default:            16px;
 * Phone:        about 18.75px;
 * Tablet:       about 16px;
 * Laptop:       about 16.73px;
 * Desktop:      about 17.56px;
 * High-Desktop: about 20.82px;
 */


 // Result
body {
  font-size: 1rem;
}

@media (min-width: 480px) {  // Phone ~ Tablet
  body {
    font-size: calc(-0.95048vw + 1.4568rem);
  }
}

@media (min-width: 768px) {  // Tablet ~ Laptop
  body {
    font-size: calc(0.14041vw + 0.93317rem);
  }
}

@media (min-width: 1280px) { // Laptop ~ Desktop
  body {
    font-size: calc(0.13069vw + 0.94095rem);
  }
}

@media (min-width: 1920px) { // Desktop ~ HighDesktop
  body {
    font-size: calc(0.50823vw + 0.4879rem);
  }
}
```

### Summary

**Relation**
- `High-resolution => Tablet`: smaller(↓)
- `Tablet => Phone`: bigger(↑)

**How to Use?**
- Just specify one size value!!
- Almost like everybody original way!!


## Reference

**General responsive typography guidelines**
- [The Responsive Website Font Size Guidelines](https://learnui.design/blog/mobile-desktop-website-font-size-guidelines.html)
- [How Does Mobile Font Size Impact SEO?](https://www.woorank.com/en/edu/seo-guides/mobile-font-size)

**Real world typography guidelines**
- Apple: [macOS](https://developer.apple.com/design/human-interface-guidelines/macos/visual-design/typography/), [iOS](https://developer.apple.com/design/human-interface-guidelines/ios/visual-design/typography/),  [watchOS](https://developer.apple.com/design/human-interface-guidelines/watchos/visual/typography/),  [tvOS](https://developer.apple.com/design/human-interface-guidelines/tvos/visual-design/typography/)
- Google: [Material](https://material.io/design/typography/the-type-system.html)
-  Microsoft: [UWP](https://docs.microsoft.com/en-us/windows/uwp/design/style/typography),  [Win32](https://docs.microsoft.com/en-us/windows/win32/uxguide/vis-fonts)

**Readability by screen size and distance**
- [Human Factors Design Guidance For Driver-Vehicle Interfaces](https://www.nhtsa.gov/sites/nhtsa.dot.gov/files/documents/812360_humanfactorsdesignguidance.pdf)
- [Legibility: how to make text convenient to read](https://uxdesign.cc/legibility-how-to-make-text-convenient-to-read-7f96b84bd8af)
- [Type and trig: Understanding how to scale text for automobile design (with bonus calculator!)](http://jakezukowski.com/blog/2014/11/type-and-trig-understanding-how-to-scale-text-for-automobile-design-with-bonus-calculator/)
- [Font Size and Legibility for Videowall Content](https://www.extron.com/article/videowallfontsize)
- [What Are The Recommended Font And Screen Sizes For Xhibit Signage Displays?](https://support.mvixusa.com/s/article/what-are-the-recommended-font-and-screen-sizes-for-xhibit-signage-displays)
- [Character and Symbol Size](https://www.hf.faa.gov/Webtraining/VisualDisplays/text/size1a.htm)

**Scaling algorithm for real-time liquidity**
- [The State of Fluid Web Typography](https://betterwebtype.com/articles/2019/05/14/the-state-of-fluid-web-typography/)
- [Scale Typography For Any Screen Size](https://css-tricks.com/books/fundamental-css-tactics/scale-typography-screen-size/)
- [Fluid Typography](https://css-tricks.com/snippets/css/fluid-typography/)
- [Simplified Fluid Typography](https://css-tricks.com/simplified-fluid-typography/)
- [Fluid typography examples](https://www.madebymike.com.au/writing/fluid-type-calc-examples/)
- [Responsive And Fluid Typography With vh And vw Units](https://www.smashingmagazine.com/2016/05/fluid-typography/)
- [Truly fluid typography](https://medium.com/sketch-app-sources/truly-fluid-typography-257a2b434105)
