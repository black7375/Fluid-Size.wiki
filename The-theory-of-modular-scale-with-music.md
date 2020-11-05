# WIP
## Basics
### Basic of Wave
- [Wave](https://en.wikipedia.org/wiki/Wave)
- [Amplitude](https://en.wikipedia.org/wiki/Amplitude)
- [Wavelength](https://en.wikipedia.org/wiki/Wavelength)
- [Frequency](https://en.wikipedia.org/wiki/Frequency)
- [Traveling Wave Relationship](http://hyperphysics.phy-astr.gsu.edu/hbase/wavrel.html)
- [Wave Graphs](http://hyperphysics.phy-astr.gsu.edu/hbase/Sound/wavplt.html)
- [Wave Graphs](http://www.sengpielaudio.com/calculator-wavegraphs.htm)

### Basic of Sound
#### Pitch
![Pitch_perception](https://user-images.githubusercontent.com/25581533/92309588-66613180-ef96-11ea-846d-4dd0903d6537.png)

#### Duration
![Duration_perception](https://user-images.githubusercontent.com/25581533/92309576-4af62680-ef96-11ea-961e-4a919d2c2137.png)

#### Loudness
![Loudness_perception_v5](https://user-images.githubusercontent.com/25581533/92309619-9f010b00-ef96-11ea-8514-77550bda0d30.gif)

#### Timbre
![Timbre_perception](https://user-images.githubusercontent.com/25581533/92309630-b8a25280-ef96-11ea-82e6-540232f8c27a.png)

### Visualiazation
![The_Abstract_Sound_Variables](https://user-images.githubusercontent.com/25581533/92310061-3ae04600-ef9a-11ea-9038-3ef1727c1dce.png)

## Basic Terminology

**Music**
- [Pitch](https://en.wikipedia.org/wiki/Pitch_(music)): Quality that makes it possible to judge sounds as **"higher"** and **"lower"** in the sense associated with [musical melodies](https://en.wikipedia.org/wiki/Melody).
- [Interval](https://en.wikipedia.org/wiki/Interval_(music)): Difference in pitch between **two sounds**.
- [Scale](https://en.wikipedia.org/wiki/Scale_(music)): Any **set of [musical notes](https://en.wikipedia.org/wiki/Musical_note)** ordered by fundamental frequency or pitch.
- [Chord](https://en.wikipedia.org/wiki/Chord_(music)): Any **[harmonic](https://en.wikipedia.org/wiki/Harmony) set of pitches** consisting of multiple notes (also called "pitches") that are heard as if sounding simultaneously.

**Map to CSS Size**
- Pitch => Units(`px`, `pt`, ...ETC)
- Interval => Scale Ratio
- Scale => number of notes
- Chord => `h1`, `h2`, `p` harmonic

**Classic Modular Scale**
- 6, 7, 8, 9, 10, 12, 14, 16, 18, 21, 24, 28, 32, 36, 42, 48, 55, 63, 73, 84, 96, ...

## Pitch
Quality that makes it possible to judge sounds as **"higher"** and **"lower"** in the sense associated with [musical melodies](https://en.wikipedia.org/wiki/Melody).

![1920px-Sine_waves_different_frequencies svg](https://user-images.githubusercontent.com/25581533/92308369-96a3d280-ef8c-11ea-8cd2-4d191a6a1222.png)

[Perceptual](https://en.wikipedia.org/wiki/Perception) property of sounds that allows their ordering on a [frequency](https://en.wikipedia.org/wiki/Frequency)-related scale.

Pitch can be determined only in sounds that have a frequency that is clear and stable enough to distinguish from noise.

### Modular Scale
Various units(`px`, `rem`, ...) of [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/length) can be the standard of high and low.

## Interval
Difference in pitch between **two sounds**.

![Main_intervals_from_C](https://user-images.githubusercontent.com/25581533/92127386-c74f0500-edf0-11ea-9195-0f917662d426.png)

An interval may be described as **horizontal**, **linear**, or **melodic** if it refers to successively sounding tones, such as two adjacent pitches in a melody.  
**Vertical** or **harmonic** if it pertains to simultaneously sounding tones, such as in a chord.

|Number of semitones|Intervals(Minor, Major, Perfect)|Short|Interval(Augmented or Diminished)  |Short  |Alias   |Short|Pitch Ratio(5-limit tuning)|Decimal|Multiplier                                                                                            |Frequency(Hz)|
|-------------------|--------------------------------|-----|-----------------------------------|-------|--------|-----|---------------------------|-------|------------------------------------------------------------------------------------------------------|-------------|
|0                  |Perfect unison                  |P1   |Diminished second                  |d2     |        |     |1:1                        |1      |![2^{0 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{0%20\over%2012})  |440          |
|1                  |Minor second                    |m2   |Augmented unison                   |A1     |Semitone|S    |16:15                      |1.067  |![2^{1 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{1%20\over%2012})  |466.16       |
|2                  |Major second                    |M2   |Diminished third                   |d3     |Tone    |T    |9:8                        |1.125  |![2^{2 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{2%20\over%2012})  |493.88       |
|3                  |Minor third                     |m3   |Augmented second                   |A2     |        |     |6:5                        |1.2    |![2^{3 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{3%20\over%2012})  |523.25       |
|4                  |Major third                     |M3   |Diminished fourth                  |d4     |        |     |5:4                        |1.25   |![2^{4 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{4%20\over%2012})  |554.37       |
|5                  |Perfect fourth                  |P4   |Augmented third                    |A3     |        |     |4:3                        |1.333  |![2^{5 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{5%20\over%2012})  |587.33       |
|6                  |                                |     |Diminished fifth / Augmented fourth|d5 / A4|Tritone |TT   |45:32                      |1.414  |![2^{6 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{6%20\over%2012})  |622.25       |
|7                  |Perfect fifth                   |P5   |Diminished sixth                   |d6     |        |     |3:2                        |1.5    |![2^{7 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{7%20\over%2012})  |659.26       |
|8                  |Minor sixth                     |m6   |Augmented fifth                    |A5     |        |     |8:5                        |1.6    |![2^{8 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{8%20\over%2012})  |698.46       |
|9                  |Major sixth                     |M6   |Diminished seventh                 |d7     |        |     |5:3                        |1.667  |![2^{9 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{9%20\over%2012})  |739.99       |
|10                 |Minor seventh                   |m7   |Augmented sixth                    |A6     |        |     |16:9                       |1.778  |![2^{10 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{10%20\over%2012})|783.99       |
|11                 |Major seventh                   |M7   |Diminished octave                  |d8     |        |     |15:8                       |1.875  |![2^{11 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{11%20\over%2012})|830.61       |
|12                 |Perfect Octave                  |P8   |Augmented seventh                  |A7     |        |     |2:1                        |2      |![2^{12 \over 12}](https://render.githubusercontent.com/render/math?math=\large%202^{12%20\over%2012})|880          |
- **Semitone** is **half tone**

### Modular Scale
![modularscale-increase](https://user-images.githubusercontent.com/25581533/91670131-16075100-eb0a-11ea-8e0f-e2c7064581dc.png)

Just as octave units in music have **twice the frequency**, they can grow as in classic modular scale:
- **6**, ..., **12**, ...,  **24**, ..., **48**, ..., **96**, ...

## Scale
 Any **set of [musical notes](https://en.wikipedia.org/wiki/Musical_note)** ordered by fundamental frequency or pitch.

![Major_scale_in_the_chromatic_circle](https://user-images.githubusercontent.com/25581533/92142173-f5d5db80-ee02-11ea-9826-117606b7bfbd.png)

For example, the [diatonic scale](https://en.wikipedia.org/wiki/Diatonic_scale) consists of 7 out of 12 notes.

**Types of scale**
|Scale     |number of different pitch classes|
|----------|---------------------------------|
|monotonic |1                                |
|ditonic   |2                                |
|tritonic  |3                                |
|tetratonic|4                                |
|pentatonic|5                                |
|hexatonic |6                                |
|heptatonic|7                                |
|octatonic |8                                |
|decatonic |10                               |
|chromatic |12                               |

### Modular Scale
![modularscale-Interval](https://user-images.githubusercontent.com/25581533/91670710-819fed00-eb0f-11ea-8acd-14d92999c719.png)

Simply put, it's like a few notes to the next octave.

Classic modular scale's value is `5`:
- **6**, 7, 8, 9, 10, **12**, 14, 16, 18, 21, **24**, 28, 32, 36, 42, **48**, 55, 63, 73, 84, **96**, ...

#### Straighten out
You can now set the default formula for the modular scale.

![Formula](https://render.githubusercontent.com/render/math?math=\huge%20f_i%20=%20f_0%20\times%20r^{i%20\over%20n})
```latex
f_i = f_0 \times r^{i \over n}
```
- ![f_0](https://render.githubusercontent.com/render/math?math=\large%20f_0): base size, classic defalut is `12pt`
- ![i](https://render.githubusercontent.com/render/math?math=\large%20i): ![i](https://render.githubusercontent.com/render/math?math=\large%20i)th
- ![n](https://render.githubusercontent.com/render/math?math=\large%20n): number of notes(interval at which the ratio is made), classic default is `5`
- ![r](https://render.githubusercontent.com/render/math?math=\large%20r): scale ratio, classic defalut is `2`(`$octave`)


## Reference
**Book**
- [The Elements Of Typographic Style 3.0](http://seas3.elte.hu/typo/Bringhurst.pdf): 4.0 is recent

**Article - Sound**
- [Perception of sound](https://en.wikipedia.org/wiki/Sound#Perception_of_sound)
- [Sound and Geographic Visualization](https://www.sciencedirect.com/science/article/pii/B9780080424156500156): [Web](https://krygier.owu.edu/krygier_html/krysound.html), [PDF](https://www.researchgate.net/publication/267513434_Sound_and_geographic_visualization_JB_Krygier_Visualization_in_modern_cartography_149-166)
- [Making Maps with Sound](https://makingmaps.net/2008/03/25/making-maps-with-sound/)
- [피타고라스 음률 Pythagorean Tuning](http://fluorf.net/lectures/lectures3_5.htm)
- [Twelfth root of two](https://en.wikipedia.org/wiki/Twelfth_root_of_two)

**Article - Basics**
- [Defining a Modular Type Scale for Web UI](https://blog.prototypr.io/defining-a-modular-type-scale-for-web-ui-51acd5df31aa): Basics
- [Exploring Responsive Type Scales](https://medium.com/sketch-app-sources/exploring-responsive-type-scales-cf1da541be54): Apply
- [Responsive Typography Using Modern CSS](https://stevenloria.com/responsive-typography/)
- [New type scale](https://www.slideshare.net/liammcmurray/new-type-scale)
- [Gridlover](https://www.gridlover.net/): Establish a typographic system
with modular scale & vertical rhythm.
- [Everything about the Modular Scale Sass Libary and Modular Scale with Typi](https://zellwk.com/blog/modular-scale/)

**Article - Theory**
- [The typographic scale](https://spencermortensen.com/articles/typographic-scale/): Typo Scale Theory
- [The Typographic Scale — Reworked!](https://medium.com/@tilougarou/the-typographic-scale-reworked-a1b441b2beb2)
- [Composing the New Canon: Music, Harmony, Proportion](https://24ways.org/2011/composing-the-new-canon)
- [Famous Mathematical Sequences and Series](https://edublognss.wordpress.com/2013/04/16/famous-mathematical-sequences-and-series/)
- [Principle of visual acuity charts class](https://www.slideshare.net/rajukaiti/principle-of-visual-acuity-charts-class)
- [Modular scale](https://every-layout.dev/rudiments/modular-scale/)

**Scale Calculator**
- [Modular Scale](https://www.modularscale.com/): Many ratios
- [A Visual Type Scale](https://type-scale.com/): Alternative
- [A Typographic Scale Calculator](https://www.layoutgridcalculator.com/typographic-scale/): Various Factors