# Talks

1. [📣 Talk: MCE^3 – Practical POP in Swift | Natasha Murashev @natashatherobot](#-talk-mce3-practical-pop-in-swift-natasha-murashev-natashatherobot)

## 📣 Talk: MCE^3 – Practical POP in Swift | Natasha Murashev @natashatherobot

- Points out that the examples use in demonstrating POP in the [2015 WWDC talk](https://developer.apple.com/videos/play/wwdc2015/408/) aren't really that practical – they are more drawing-based, which could be thought of as a more niche area of Swift.

- Outlines an example of shaking a `UIImageView`. Her initial approach would be:
	- Find reusable code from StackOverflow to copy across
	- Create a subclass of `UIImageView`, add a function called `shake()` and copy over the code from SO
	- Now use `imageView.shake()` wherever required.
	
	Describes how – if she then needs to similarly shake a `UIButton`, she'd initially rudimentarily subclass that as well and duplicate the `shake()` func in there (not really!).
   
   - An extension of this solution would be to create an extension in Swift (or a category in Obj-C) to `UIView`. The problem with this is that all other subclasses of `UIView` then unnecessarily inherit these extensions. There's also a tendency of these extensions to accumulate into large blocks of code with no coherent context.
   