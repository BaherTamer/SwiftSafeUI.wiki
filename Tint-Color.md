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
    /// If the device is running iOS 16.0 or later, the [``tint``](https://developer.apple.com/documentation/swiftui/view/tint(_:)-23xyq) modifier is used.
    /// For earlier versions, the [``accentColor``](https://developer.apple.com/documentation/swiftui/view/accentcolor(_:)) modifier is used as a fallback.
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