# MLMini

MLMini is a lightwheight app of the well known Mercadolibre app available on the Apple's AppStore. Its pretty simple to use and also gets data from their public available API's, so what you are seeing is the same data used by the app on the AppStore.

At this moment there are 3 screens: `SearchScreen`, `ProductListScreen` and `ProductDetailScreen`. With more comming soon!

## App Flow

<Insertar diagrama de flujo aqui>

### Search Screen

[20230626_224807_Simulator_Screen Shot - iPhone 14 Pro - 2023-06-20 at 03.26.19.png](assets/20230626_224807_Simulator_Screen Shot - iPhone 14 Pro - 2023-06-20 at 03.26.19.png)

Simple screen with a text field and a search button, the main purpose is to allow a user input and then search it.

It is swiftUI based and has been integrated into this UIKit project by wrapping it with a [UIHostingViewController](https://developer.apple.com/documentation/swiftui/uihostingcontroller)

### Product List Screen

[20230626_224833_Simulator_Screen Shot - iPhone 14 Pro - 2023-06-20 at 03.26.33.png](assets/20230626_224833_Simulator_Screen Shot - iPhone 14 Pro - 2023-06-20 at 03.26.33.png)

This shows a list of products for a given search result and gives users the ability to select one of those selected items to display the detail of that item.

It is UIKit based with programmatic views and xibs for tableview rehusable cells.

### Product Detail Screen

[20230626_224848_Simulator_Screen Shot - iPhone 14 Pro - 2023-06-20 at 03.26.49.png](assets/20230626_224848_Simulator_Screen Shot - iPhone 14 Pro - 2023-06-20 at 03.26.49.png)

This shows a detail of the product/item itself, showing:

- A carousel of thumbnails.
- Price
- Item title
- How many items are availailable to buy
- If it has free shipping of not
- How many items has been sold


## User Feedback

To give the user a clear idea of what the app is doing at every moment, the app make use of **loading spinners** and a **Feedback component**.


Loadings Spinners are used at the time data is being requested. After this, if the result is successful, the correspondent screen is showed. Otherwise, a feedback screen with some informative data of the error is showed to the user.

### Feedback Component

This is one of the key component of the app. It consist of two cases: **No found** and **Misc Error**.

Both screens re built with the same UI/UX in mind. So everytime the users see one, they can recognice that something has happened when doing their business.

Technically speaking this component is UIKit based with a `type` and a `callback` configuration available to choose between feedback options dynamically and to give the user an option to handle the feedback in a propper way. Every time the `type` value is updated, the component redraw itself to match the expected feedback.

To ensure quality this component has been tested using snapshots on 3 differents screen sizes.

#### No Found

[20230626_225116_verifySnapshotfor-viewController-withDelay-withName-devices.FeedbackItemNotFoundViewSnapshot_iPhone-Xs-Max.png](assets/20230626_225116_verifySnapshotfor-viewController-withDelay-withName-devices.FeedbackItemNotFoundViewSnapshot_iPhone-Xs-Max.png)

No Found feedback screen is used when the user was trying to search for a list of items and the request returns and empty list as a result. If this screen was not shown here, the user might see an empty list without knowing exactly whats going on. So having its allows the user to know that their search result has zero items.


#### Misc Error

[20230626_225137_verifySnapshotfor-viewController-withDelay-withName-devices.FeedbackErrorViewSnapshot_iPhone-Xs-Max.png](assets/20230626_225137_verifySnapshotfor-viewController-withDelay-withName-devices.FeedbackErrorViewSnapshot_iPhone-Xs-Max.png)

Misc Error feedback screen is shown everytime and anywhere in the app when requests fails getting data for an specific screen.

Again, and in the same way as **No Found** feedback screen, this feedback makes the user aware of an error that has happened and the wanted screen could not be shown at that specific moment.
