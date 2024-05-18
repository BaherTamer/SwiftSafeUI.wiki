# Autocapitalization
``` swift
//
//  TextAutocapitalization.swift
//
//  Created by @BaherTamer.
//
//  Check out more modifiers at: https://github.com/BaherTamer/SwiftUIDeprecationHandler
//

import SwiftUI

extension View {
    /// Sets how often the shift key in the keyboard is automatically enabled.
    ///
    /// Use this method to handle the deprecation logic.
    ///
    /// If the device is running iOS 15.0 or later, the [``textinputautocapitalization(_:)``](https://developer.apple.com/documentation/swiftui/view/textinputautocapitalization(_:)) modifier is used.
    /// For earlier versions, the [``autocapitalization(_:)``](https://developer.apple.com/documentation/swiftui/view/autocapitalization(_:)) modifier is used as a fallback.
    ///
    /// - Parameter style: One of the capitalizing behaviors defined in the `TextAutocapitalizationType`.
    func textAutocapitalization(_ style: TextAutocapitalizationType) -> some View {
        modifier(TextAutocapitalization(style: style))
    }
}

fileprivate struct TextAutocapitalization: ViewModifier {
    let style: TextAutocapitalizationType
    
    func body(content: Content) -> some View {
        if #available(iOS 15.0, *) {
            content
                .textInputAutocapitalization(style.modernValue)
        } else {
            content
                .autocapitalization(style.deprecatedValue)
        }
    }
}

/// The kind of autocapitalization behavior applied during text input.
enum TextAutocapitalizationType {
    /// Capitalizes the first letter of each sentence.
    case sentences
    /// Capitalizes the first letter of each word.
    case words
    /// Capitalizes all characters.
    case characters
    /// Disables autocapitalization.
    case never
    
    @available(iOS 15.0, *)
    var modernValue: TextInputAutocapitalization {
        switch self {
        case .sentences: .sentences
        case .words: .words
        case .characters: .characters
        case .never: .never
        }
    }
    
    var deprecatedValue: UITextAutocapitalizationType {
        switch self {
        case .sentences: .sentences
        case .words: .words
        case .characters: .allCharacters
        case .never: .none
        }
    }
}
```