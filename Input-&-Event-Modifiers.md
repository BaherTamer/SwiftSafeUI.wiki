# On Change
> Triggers an action when the specified value changes. **Requires iOS 14+**

If the device is running iOS 17.0 or later, it uses the new [``onChange(of:initial:_:)``](https://developer.apple.com/documentation/swiftui/view/onchange(of:initial:_:)-4psgg) modifier.
For earlier versions, it falls back to the old [``onChange(of:perform:)``](https://developer.apple.com/documentation/swiftui/view/onchange(of:perform:)) modifier.

``` swift
struct MyView: View {
    @State private var count = 0

    var body: some View {
        // View code...
    }
    .safeOnChange(count) { oldValue, newValue in
        // Perform an action...
    }
}
```
