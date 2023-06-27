[![CircleCI](https://dl.circleci.com/status-badge/img/gh/lelalexi/MLMini/tree/master.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/gh/lelalexi/MLMini/tree/master)

In the beginning, app navigation was handled by Storyboard Segues. It doesn't took so much until problems arrived and a new solution was needed.

First let's talk about Storyboard `Segues`, Apple introduced this feature with storyboard to make app navigation visible in some way. Each Segue has an identifier, conects only two VC's and each VC that uses segues needs a `performSegue()` method.

Disadvantages of Segues:
- Only connects a single VC.
- Needs to be declared to be ready to use.
- Static declaration, so no ability to change it on the fly.
- Mess up with our screens building (Instanciating complex dependencies).
- Solid SRP is not posible due to the point above.

In the way of a solution, the features instances were moved to a Builder scheme, solving and simplifying each screen instance creation.

And then a solution came closer, by using a root Coordinator class which handles all navigation for us. The coordinator does our app navigation, isolating and taking out routing responsability from our screens VC's.



