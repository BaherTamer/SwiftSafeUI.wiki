# Tint Color
``` swift
//
//  TintColor.swift
//
//  Created by @BaherTamer.
//
//  Check out more modifiers at: https://github.com/BaherTamer/SwiftUIDeprecationHandler
//

import SwiftUI

extension View {
    /// Sets the tint color within this view.
    ///
    /// Use this method to handle the deprecation logic.
    ///
    /// If the device is running iOS 16.0 or later, the [``tint(_:)``](https://developer.apple.com/documentation/swiftui/view/tint(_:)-23xyq) modifier is used.
    /// For earlier versions, the [``accentcolor(_:) ``](https://developer.apple.com/documentation/swiftui/view/accentcolor(_:)) modifier is used as a fallback.
    ///
    /// - Parameter tint: The tint ``Color`` to apply.
    func tintColor(_ color: Color) -> some View {
        modifier(TintColor(color: color))
    }
}

fileprivate struct TintColor: ViewModifier {
    let color: Color
    
    func body(content: Content) -> some View {
        if #available(iOS 16.0, *) {
            content.tint(color)
        } else {
            content.accentColor(color)
        }
    }
}
```



# Foreground Color
``` swift
//
//  ViewForegroundColor.swift
//
//  Created by @bahertamer.
//
//  Check out more modifiers at: https://github.com/BaherTamer/SwiftUIDeprecationHandler
//

import SwiftUI

extension View {
    /// Sets the color of the foreground elements displayed by this view.
    ///
    /// Use this method to handle the deprecation logic.
    ///
    /// If the device is running iOS 15.0 or later, the [``foregroundstyle(_:) ``](https://developer.apple.com/documentation/swiftui/view/foregroundstyle(_:)) modifier is used.
    /// For earlier versions, the [``foregroundcolor(_:) ``](https://developer.apple.com/documentation/swiftui/view/foregroundcolor(_:)) modifier is used as a fallback.
    ///
    /// - Parameter color: The foreground color to use when displaying this view.
    func viewForegroundColor(_ color: Color) -> some View {
        modifier(ViewForegroundColor(color: color))
    }
}

fileprivate struct ViewForegroundColor: ViewModifier {
    let color: Color
    
    func body(content: Content) -> some View {
        if #available(iOS 15.0, *) {
            content.foregroundStyle(color)
        } else {
            content.foregroundColor(color)
        }
    }
}
```