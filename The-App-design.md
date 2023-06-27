# App Flow

<Insertar diagrama de flujo aqui>

## Search Screen <a name="SearchScreenID"></a>
<img src="https://github.com/lelalexi/MLMini/assets/32463563/d1ac0427-0a01-4870-a686-4ce9da2b5de9" alt="MLMini Search Screen" width="250"/>


Simple screen with a text field and a search button, the main purpose is to allow a user input and then search it.

It is swiftUI based and has been integrated into this UIKit project by wrapping it with a [UIHostingViewController](https://developer.apple.com/documentation/swiftui/uihostingcontroller)

## Product List Screen <a name="ProductListScreenID"></a>
<img src="https://github.com/lelalexi/MLMini/assets/32463563/2dc3bc8a-2449-494f-af8f-98ff84cefc69" alt="MLMini Product List Screen" width="250"/>

Shows a list of products for a given search result and gives users the ability to select one of those selected items to display the item detail.

It is UIKit based with programmatic views and xibs for tableview rehusable cells. 


## Product Detail Screen <a name="ProductDetailScreenID"></a>

<img src="https://github.com/lelalexi/MLMini/assets/32463563/f66dddad-c33c-4a4c-9faa-d3f13c70b3de" alt="MLMini Search Screen" width="250"/>


Shows a detail of the product/item itself, showing:

- A carousel of thumbnails.
- Price
- Item title
- How many items are availailable to buy
- If it has free shipping of not
- How many items has been sold


# User Feedback

To give the user a clear idea of what the app is doing at every moment, the app make use of **loading spinners** and a **Feedback component**.


Loadings Spinners are used at the time data is being requested. After this, if the result is successful, the correspondent screen is showed. Otherwise, a feedback screen with some informative data of the error is showed to the user.

### Feedback Component <a name="UserFeedbackComponentID"></a>

This is one of the key component of the app. It consist of two cases: **No found** and **Misc Error**.

Both screens re built with the same UI/UX in mind. So everytime the users see one, they can recognice that something has happened when doing their business.

Technically speaking this component is UIKit based with a `type` and a `callback` configuration available to choose between feedback options dynamically and to give the user an option to handle the feedback in a propper way. Every time the `type` value is updated, the component redraw itself to match the expected feedback.

To ensure quality this component has been tested using snapshots on 3 differents screen sizes.

### No Found

<img src="https://github.com/lelalexi/MLMini/assets/32463563/1ac9e74a-d110-4403-995b-0fd87f85e660" alt="MLMini Search Screen" width="250"/>

No Found feedback screen is used when the user was trying to search for a list of items and the request returns and empty list as a result. If this screen was not shown here, the user might see an empty list without knowing exactly whats going on. So having its allows the user to know that their search result has zero items.


### Misc Error

<img src="https://github.com/lelalexi/MLMini/assets/32463563/a74af8dd-9d75-4956-8674-c7e9160323e7" alt="MLMini Search Screen" width="250"/>

Misc Error feedback screen is shown everytime and anywhere in the app when requests fails getting data for an specific screen.

Again, and in the same way as **No Found** feedback screen, this feedback makes the user aware of an error that has happened and the wanted screen could not be shown at that specific moment.

# Models
To be able to handle data obtained from the API's, a couple of models have been created.

All this models conform to `Codable` protocol, making so easy to parse json data and encode in case of needing it (Like CoreData needs).

All the models used around the app have two parts:
- Infrastructure Model
- Domain Model

The different could not be obvious on simpler screens. However, on a large scale feature the json required could be amazingly big. To deal with this, an infrastructure model is created to fetch all data the feature requires at once and then to obtains smaller domains models with just the amount of required data (no more!!).

# Builders
Builder pattern is used every time a screen/feature is instantiated. It helps up to create new instances and take care of complex objects/structs that are required due to our feature architecture.
This builder is commonly used by our app `Main Coordinator` when navigating between screens.



