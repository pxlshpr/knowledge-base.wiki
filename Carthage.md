# Carthage

Sections
--------
1. [Creating a framework](#1-creating-a-framework)
2. [Nested Dependencies](#2-nested-dependencies)

## 1. Creating a framework
1. File > New > Project… > Cocoa Touch Framework.  
2. Edit Scheme and make sure the *Shared* checkbox is checked.  
3. Add classes and functions, marking those you want exposed as `public`.  
4. Add a boilerplate Xcode .gitignore and push the repo to GitHub.
4. Finally, tag commits to make them available to Carthage.

## 2. Nested Dependencies
1. Create a `Cartfile` in the created framework adding the depedency.  
2. Run `carthage update` and import the dependency as per Carthage's instructions.
3. Add a **Copy Files** *Build Phase* with the destination set to **Frameworks** and add the newly imported framework there *(see if we can replace this with the copy-frameworks build phase instead)*.
4. Add a boilerplate Xcode .gitignore and push the repo to GitHub.
5. Finally, tag commits to make them available to Carthage.
6. Once imported, you only have to drag in this framework and the dependencies should also become available.