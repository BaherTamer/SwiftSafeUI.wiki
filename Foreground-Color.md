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
    /// If the device is running iOS 15.0 or later, the [``foregroundStyle``](https://developer.apple.com/documentation/swiftui/view/foregroundstyle(_:)) modifier is used.
    /// For earlier versions, the [``foregroundColor``](https://developer.apple.com/documentation/swiftui/view/foregroundcolor(_:)) modifier is used as a fallback.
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