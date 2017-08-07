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

## 2. Creating a framework dependent on others
1. Create a framework following the [above instructions](#1-creating-a-framework).
2. Create a `Cartfile` in the created framework adding the depedencies.  
3. Run `carthage update` and import the dependency following [Carthage's instructions](https://github.com/Carthage/Carthage#if-youre-building-for-ios-tvos-or-watchos), not forgetting to add the standard **Run Script**.  
   ```
   /usr/local/bin/carthage copy-frameworks.
   Input Files > $(SRCROOT)/Carthage/Build/iOS/*.framework
   Output Files > $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/*.framework
   ```
4. Add a **Copy Files** *Build Phase* with the destination set to **Frameworks** and add the newly imported framework there.
5. Add a [boilerplate `Swift.gitignore`](https://github.com/github/gitignore/blob/master/Swift.gitignore) and push the repo to GitHub.
6. Finally, tag commits to make them available to Carthage.
7. Once imported, you only have to drag in this framework and the dependencies should also become available.

