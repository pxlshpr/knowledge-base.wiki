# Talks 📣

1. [Practical Protocol-Oriented Programming in Swift | Natasha Murashev](#-practical-protocol-oriented-programming-in-swift--natasha-murashev)
2. [Beyond Crusty: Real-World Protocols | Rob Napier](#-beyond-crusty-real-world-protocols--rob-napier)
3. [Blending Cultures: The Best of Functional, Protocol-, & Object-Oriented Programming | Daniel Steinberg](#-blending-cultures-the-best-of-functional-protocol---object-oriented-programming--daniel-steinberg)

## Practical Protocol-Oriented Programming in Swift | Natasha Murashev

She starts the talk by pointing out that the examples use in demonstrating Protocol Oriented Programming (or POP) in the [2015 WWDC talk](https://developer.apple.com/videos/play/wwdc2015/408/) aren't really that practical – they are more drawing-based, which could be thought of as a more niche area of Swift.

### Example: Shaking a UIView subclass

Outlines an example of needing to shake a `UIImageView` for some aspect of her UI.

#### Rudimentary Approach
Her initial approach would be to:

1. Find reusable code from StackOverflow to copy across
2. Create a subclass of `UIImageView`
3. Add a function called `shake()` with code copied over from StackOverflow
4. Now use `imageView.shake()` liberally
	
Describes how – if she then needs to similarly shake a `UIButton`, she'd initially rudimentarily subclass that as well and duplicate the `shake()` func in there (not really!). So, something like:
```swift
import UIKit
	
class FoodImageView: UIImageView {
	func shake() {
		// implementation code
	}
}
	
class ActionButton: UIButton {
	func shake() {
		// implementation code
	}
}
```

#### The Problem

The problem arising with this approach is that it completes violates the DRY (Don't Repeat Yourself) principle of software engineering 101 (that has its own set of cons – like having to maintain both sets of code independently) while excessively creating a whole new subclass just for this.

#### A better alternative (and its problem)

An alternative to this solution would be to create an extension in Swift (or a category in Obj-C) to `UIView` – this can be thought of as the *Obj-c way of thinking*, she says.

The problem with this is that all other subclasses of `UIView` then unnecessarily inherits these extensions. If you then need to add more custom implementation to `UIView`s – say a `dim()` function – these tend to build up into large disorganised files of code with no coherent context. This is especially in the case of swift where extensions don't necessarily have names giving them any context.

> …turns into a big Frankenstein monster.

#### The Solution: Protocols to the rescue
   
She then suggests creating a *protocol* called `Shakeable` instead. She says to create an *extension* for this protocol that is constrained only to `UIView`s and implement the `shake()` functions there – so that any non-`UIView`s wouldn't inherit this behaviour. So, something like:

```swift
import UIKit
	
protocol Shakeable() { }
	
extension Shakeable where Self: UIView {
	func shake() {
		// implementation code
	}
}
	
class FoodImageView: UIImageView, Shakeable { }
class ActionButton: UIButton, Shakeable { }
```

She also emphasises how protocol extensions make your intention clear – in this case, that these views are meant to *shake*.

If we then want to add in the `dim()` functionality – we could simply include this in another (constrained) protocol extension called `Dimmable`, simply concatenating this to the list of protocols like so: `class FoodImageView: UIImageView, Dimmable { }` 
		
### Another example: Loading a cell from a nib and registering it with a tableView

This example further displays the power of harnessing protocol extensions. She mentions the common practice of using the same string (`"FoodTableViewCell"` in this case) for both the nib's name and the cell's reuse identifier:

```swift
// FoodViewController

override func viewDidLoad() {
	super.viewDidLoad()
		
	let foodCellNib = UINib(nibName: "FoodTableViewCell", bundle: nil)
	tableView.registerNib(foodCellNib, forCellReuseIdentifier: "FoodTableViewCell")
}
```

#### De-stringifying

Her rudimentary attempt at de-stringifying this would be the more Obj-c approach of using Swift's version of `NSStringFromClass()` – removing the need to manually type out the class name each time and risk a typo. This would replace all the instances of `"FoodTableViewCell"` with `String(FoodTableViewCell)`.

#### Modularising

Her first step at modularising this would be to create a protocol extension (that only applies to views) with a static variable `reuseIdentifier` returning the string version of the class:

```swift

protocol ReusableIdentifier { }

extension ReusableIdentifier where Self: UIView {
	static var reuseIdentifier: String {
		return String(describing: self)
	}
}
```
	
We can then extend *every single* `UITableViewCell` without much more work and use the static variable throughout our system – already improving the readability and reusability tremendously.
```swift
extension UITableViewCell: ReusableIdentifier { }
class CustomTableViewCell: UITableViewCell { }
let identifier CustomTableViewCell.reuseIdentifier
```

We can do the same thing with `nibName`'s creating a `NibLoadableView` protocol that similarly returns the class name as the nib name.

#### Harnessing the power of Generics
	
Taking this one step further with generics – we can now extend `UITableView` and modularize the code that registers a cell which conforms to both `NibLoadableView` and `ReusableView`. This will allow use to simply call something like `tableView.register(CustomTableViewCell.self)`.

Abstracting things out to this point stops us from focusing that what we're passing in is actually a `UITableViewCell` as we now only care about it being both *nib-loadable* and *reusable*. This is an example of using protocol extensions to abstract out our understanding of the way Apple's frameworks work while decoupling from its semantics.

This also gives us an additional level of security as there are less points of potential errors, in addition to more readability.

#### Simplifying how we dequeue cells

She also talks about fixing the somewhat tedious, legacy concept of dequeuing a cell (for a table view) with this new functionality of having an automated reuse identifier, thus being able to call something like:
	
```swift
if indexPath.row == 0 {
	let cell = tableView.dequeueReusableCell(forIndexPath: indexPath) as DesertTableViewCell
}
let cell = tableView.dequeueReusableCell(forIndexPath: indexPath) as FoodTableViewCell
```

This makes us code in a way that is arguably how we'd rather interact with Apple's interfaces.

> Swift and protocols can help us extract that ugliness and annoyances of UIKit, and hide them, and make our code more cleaner and safer and readable.

#### Credits

She pays homage to the [initial idea by @gonzalezreal on Medium](https://medium.com/@gonzalezreal/ios-cell-registration-reusing-with-swift-protocol-extensions-and-generics-c5ac4fb5b75e#.ktzumn544)

## Beyond Crusty: Real-World Protocols | Rob Napier

## Blending Cultures: The Best of Functional, Protocol-, & Object-Oriented Programming | Daniel Steinberg
