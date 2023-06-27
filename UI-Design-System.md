In order to deliver an app uniform experience its pretty important to have an UI/UX design system library.
As this is just a demo app, it's not intended to have a strong, well made with an endless amount of ready to use components available. However, a couple of topics have been brought to the table.

As a design system, on our projects is really important to have it as an **only source of truth** for our commonly UI resources used all over the app. 
This means having just one Color, Fonts and Component definition, and in the case, one of those change its value, it does not require a huge amount of work and time to update it on each place that have been used.

Having a UI design system, makes ours app to gains scalability over time and save us the most precious thing we have... _**Time**_!!. A  standard set of components, avoids devs to create "new" components every time for the features they are working on. Keep in mind by having a collection of the same component over the app, means work, time and a poor user experience. 

- Colors
- Fonts
- Components

> **Note:** Currently the design system is a work in progress and some definitions might be missing

# Colors
A `UIColor` and `Color` extension has been added to the project to support UIKit and SwiftUI respectably. They both have the same colors definitions.

One key point here, its having color definition by their semantic use case. For example, a screen background should use `.primaryBackground`, however a label should use `.primaryText`.

# Fonts
The chosen typography for this app is `Avenir` in their variations:
- Avenir-Light
- Avenir-Medium
- Avenir-Heavy

At the time today, a font definition with semantic usage is missing.
> **Note:** Work in progress

# Spacings
> **Note:** Work in progress

# Components

## MLButton 
Simple SwiftUI configurable button with 3 posible configurations.

| Primary | Secondary | Tertiary |
| --------- | ----------- | ---------- |
|![PrimaryButtonGif](https://github.com/lelalexi/MLMini/assets/32463563/c269bcd2-e1eb-4dcf-ad98-80624b374a31)|![SecondaryButton](https://github.com/lelalexi/MLMini/assets/32463563/3ee1da1a-64bb-4139-9ec8-c6d193a9f27e)|![TertiaryButton](https://github.com/lelalexi/MLMini/assets/32463563/98768e3a-b130-4939-abf1-1640632829cc)|


### Usage

```Swift
MLButton(label: "Search", style: .primary){
            print("Button Was Pressed")
        }
```


## Feedback Screen
For more info refers to [Feedback Screen Component](https://github.com/lelalexi/MLMini/wiki/The-App-design#feedback-component)

