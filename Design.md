# Design

Sections
--------
1. [Color Theory](#1-color-theory)
2. [Tools](#4-tools)

## 1. Color Theory

- Author hypothesises that – with the HSB model – when there's a shadowed (or darker) variation of a color, you can expect *brightness* to down *down* and *saturation* to go *up*.

- He then describes a concept of *luminosity*, or a perceived "brightness". For example, in the following diagram, the yellow (which has the same 100% brightness value as the blue) is clearly the *brighter* one.

   ![Diagram comparing yellow and blue at 100% HSB brightness](https://cdn-images-1.medium.com/max/1600/1*GLiOJLo9wLAbbVu40PkPLg.png)

- What he gets at is that "even if you hold brightness and saturation constant, and just vary hues, you will get a range of luminosities, or perceived brightnesses, which we measure in values between 0 and 100". This can clearly be seen in the following image, which have hues in 30 degree intervals, all at 100% saturation and 100% brightness:

   ![Color wheel diagram](https://cdn-images-1.medium.com/max/1600/1*Socr6lUXapFhZE86Jsa1dg.png)

- He then duplicates these hues, puts them into *Luminosity blend mode* (on a white background) and overlays them with the brightness of the resulting gray – giving us a measure of the luminosity off the original color. This is critical calculation we need to make.

   ![Color wheel diagram in Luminosity blend mode](https://cdn-images-1.medium.com/max/1600/1*c0A-5JQqtIVjDsI4R3rzGQ.png)

- He then charts all these hues with their luminosity values, resulting in the following diagram. The red, green and blue (RGB) hues are all the low-points while cyan, magenta and yellow (CMY) are the high points.

   ![Chart of Luminosity vs. Hue](https://cdn-images-1.medium.com/max/1600/1*Ae52-cwRfQ1lTW1JAXZFow.png)

- The important thing to note with the image above, though, is that if you don't count saturation and brightness, shifting a hue towards red, green or blue will decrease the luminosity – while shifting the hue towards yellow, cyan or magenta will increase it. So – if you want a darker variation, you simply have to move the hue towards the RGB points – or otherwise move them towards the CMY points for lighter variations.

- This explains why, in the following diagrams, the light -> dark transition for the light orange-brown color reduced the hue – while increasing it for the light blue value. 

   ![Darkening an orange-brown color](https://cdn-images-1.medium.com/max/1600/1*6zipl9z4CQD-Tm2VItC78g.png)
![Darkening a light blue color](https://cdn-images-1.medium.com/max/1600/1*QMAZ0jrMtHRF_GdgQ5h9sQ.png)

- He then concludes by stating how this would allow your "take one hue, but modify it endlessly for all your UI needs" – as demonstrated in the following diagram.

   ![An interface with one color and many modifications](https://cdn-images-1.medium.com/max/1600/1*B6rAGIo1d8NbXMCZ0d9hAw.png)

- So to sum up his main point of the article – it's that he's a firm believer of this method as opposed to simply picking Colors off a wheel that may have simply been chosen from using something like a "split complementary palette".

- But then, as [@cynicalkiddo](https://medium.com/@cynicalkiddo) [explains](https://medium.com/@cynicalkiddo/youve-inpressively-explained-hvc-and-luminosity-5e5e403c36ef#.injs3dogm) – such a monochromatic palette (i.e. based off a single color) could easily punish color blind users or those with poor screens if they are selected with no afterthought.

##### Real-World Color Variations

## 2. Tools

- [App Icon and Screenshot Maker](http://www.appicon.build)