# Navigation Bar Hidden
> Config navigation bar visibility whether it should be hidden or not.

If the device is running iOS 18.0 or later, it uses the new [``toolbarVisibility(_:for:)``](https://developer.apple.com/documentation/swiftui/view/toolbarvisibility(_:for:)) modifier.
If the device is running iOS 16.0 or later, it uses the new [``toolbar(_:for:)``](https://developer.apple.com/documentation/swiftui/view/toolbar(_:for:)) modifier.
For earlier versions, it falls back to the old [``navigationBarHidden(_:)``](https://developer.apple.com/documentation/swiftui/view/navigationbarhidden(_:)) modifier.

``` swift
struct MyView: View {
    @State private var count = 0

    var body: some View {
        NavigationView {
            ScrollView {
                // View Code
            }
            .safeNavBarHidden(true)
        }
    }
}
```