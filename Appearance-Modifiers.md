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
    /// For earlier versions, the [``accentcolor(_:)``](https://developer.apple.com/documentation/swiftui/view/accentcolor(_:)) modifier is used as a fallback.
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
//  Created by @BaherTamer.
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



# Overlay
``` swift
//
//  ViewOverlay.swift
//
//  Created by @BaherTamer.
//
//  Check out more modifiers at: https://github.com/BaherTamer/SwiftUIDeprecationHandler
//

import SwiftUI

extension View {
    /// Layers the views that you specify in front of this view.
    ///
    /// Use this method to handle the deprecation logic.
    ///
    /// If the device is running iOS 15.0 or later, the [``overlay(alignment:content:)``](https://developer.apple.com/documentation/swiftui/view/overlay(alignment:content:)) modifier is used.
    /// For earlier versions, the [``overlay(_:alignment:)``](https://developer.apple.com/documentation/swiftui/view/overlay(_:alignment:)) modifier is used as a fallback.
    ///
    /// - Parameters:
    ///   - alignment: The alignment that the modifier uses to position the
    ///     implicit ``ZStack`` that groups the foreground views. The default
    ///     is ``Alignment/center``.
    ///   - content: A ``ViewBuilder`` that you use to declare the views to
    ///     draw in front of this view, stacked in the order that you list them.
    ///     The last view that you list appears at the front of the stack.
    func viewOverlay<OverlayContent: View>(
        alignment: Alignment = .center,
        @ViewBuilder overlayContent: @escaping () -> OverlayContent
    ) -> some View {
        modifier(ViewOverlay(alignment: alignment, overlayContent: overlayContent))
    }
}

fileprivate struct ViewOverlay<OverlayContent: View>: ViewModifier {
    let alignment: Alignment
    let overlayContent: () -> OverlayContent
    
    @ViewBuilder
    func body(content: Content) -> some View {
        if #available(iOS 15.0, *) {
            content.overlay(alignment: alignment, content: overlayContent)
        } else {
            content.overlay(overlayContent(), alignment: alignment)
        }
    }
}
```



# Background
``` swift
//
//  ViewBackground.swift
//
//  Created by @BaherTamer.
//
//  Check out more modifiers at: https://github.com/BaherTamer/SwiftUIDeprecationHandler
//

import SwiftUI

extension View {
    /// Layers the views that you specify behind this view.
    ///
    /// Use this method to handle the deprecation logic.
    ///
    /// If the device is running iOS 15.0 or later, the [``background(alignment:content:)``](https://developer.apple.com/documentation/swiftui/view/background(alignment:content:)) modifier is used.
    /// For earlier versions, the [``background(_:alignment:)``](https://developer.apple.com/documentation/swiftui/view/background(_:alignment:)) modifier is used as a fallback.
    ///
    /// - Parameters:
    ///   - alignment: The alignment that the modifier uses to position the
    ///     implicit ``ZStack`` that groups the background views. The default
    ///     is ``Alignment/center``.
    ///   - content: A ``ViewBuilder`` that you use to declare the views to draw
    ///     behind this view, stacked in a cascading order from bottom to top.
    ///     The last view that you list appears at the front of the stack.
    func viewBackground<BackgroundContent: View>(
        alignment: Alignment = .center,
        @ViewBuilder backgroundContent: @escaping () -> BackgroundContent
    ) -> some View {
        modifier(ViewBackground(alignment: alignment, backgroundContent: backgroundContent))
    }
}

fileprivate struct ViewBackground<BackgroundContent: View>: ViewModifier {
    let alignment: Alignment
    let backgroundContent: () -> BackgroundContent
    
    @ViewBuilder
    func body(content: Content) -> some View {
        if #available(iOS 15.0, *) {
            content.background(alignment: alignment, content: backgroundContent)
        } else {
            content.background(backgroundContent(), alignment: alignment)
        }
    }
}
```