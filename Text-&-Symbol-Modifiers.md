# Autocapitalization
> Sets the autocapitalization style using the appropriate modifier based on the iOS version.

If the device is running iOS 15.0 or later, it uses the [`textinputautocapitalization(_:)`](https://developer.apple.com/documentation/swiftui/view/textinputautocapitalization(_:)) modifier.
For earlier versions, it falls back to the [`autocapitalization(_:)`](https://developer.apple.com/documentation/swiftui/view/autocapitalization(_:)) modifier.

``` swift
VStack {
    TextField("Your Name", text: $fullName)
        .safeAutocapitalization(.words)
            
    TextField("Your Email", text: $email)
        .safeAutocapitalization(.never)
}
```



# Line Limit
> Applies the line limit and reserves space using the appropriate method based on the iOS version.

If the device is running iOS 16.0 or later, it uses the [``lineLimit(_:reservesSpace:)``](https://developer.apple.com/documentation/swiftui/view/linelimit(_:reservesspace:)) modifier.
For earlier versions, it sets a fixed frame height to reserve space for the specified number of lines.

``` swift
Text("Lorem ipsum dolor sit amet, consectetur adipiscing elit.")
    .safeLineLimit(2, reservesSpace: true)
```