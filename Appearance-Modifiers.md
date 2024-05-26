# Tint Color
> Applies the tint color using the appropriate modifier based on the iOS version.

If the device is running iOS 16.0 or later, it uses the [`tint(_:)`](https://developer.apple.com/documentation/swiftui/view/tint(_:)-23xyq) modifier.
For earlier versions, it falls back to the [`accentcolor(_:)`](https://developer.apple.com/documentation/swiftui/view/accentcolor(_:)) modifier.

``` swift
Button("Increment", systemImage: "plus.circle.fill") {
    counter += 1
}
.safeTintColor(.green)
```



# Foreground Color
> Applies the foreground color using the appropriate modifier based on the iOS version.

If the device is running iOS 15.0 or later, it uses the [`foregroundstyle(_:)`](https://developer.apple.com/documentation/swiftui/view/foregroundstyle(_:)) modifier.
For earlier versions, it falls back to the [`foregroundcolor(_:)`](https://developer.apple.com/documentation/swiftui/view/foregroundcolor(_:)) modifier.

``` swift
HStack {
    Image(systemName: "clock.fill")
    Text("Current Time: 9:00 AM")
}
.font(.title.bold())
.safeForegroundColor(.secondary)
```



# Overlay
> Applies the overlay views using the appropriate modifier based on the iOS version.

If the device is running iOS 15.0 or later, it uses the [`overlay(alignment:content:)`](https://developer.apple.com/documentation/swiftui/view/overlay(alignment:content:)) modifier.
For earlier versions, it falls back to the [`overlay(_:alignment:)`](https://developer.apple.com/documentation/swiftui/view/overlay(_:alignment:)) modifier.

``` swift
HStack(spacing: 24) {
    Text("Tag")
    Text("Selected Tag")
        .safeOverlay {
            RoundedRectangle(cornerRadius: 5)
                .fill(.blue)
                .opacity(0.5)
                .padding(-8)
        }
    Text("Tag")
}
```



# Background
> Applies the background views using the appropriate modifier based on the iOS version.

If the device is running iOS 15.0 or later, it uses the [`background(alignment:content:)`](https://developer.apple.com/documentation/swiftui/view/background(alignment:content:)) modifier.
For earlier versions, it falls back to the [`background(_:alignment:)`](https://developer.apple.com/documentation/swiftui/view/background(_:alignment:)) modifier.

``` swift
Text("SwiftSafeUI")
    .font(.title)
    .padding(35)
    .safeBackground {
        LinearGradient(
            colors: [.teal, .mint],
            startPoint: .topLeading,
            endPoint: .bottomTrailing
        )
    }
```