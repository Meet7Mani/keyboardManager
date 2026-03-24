# Managing Keyboard in iOS with a Reusable Toolbar Manager (Swift + UIKit)

Handling the keyboard in iOS seems simple at first—but in real apps, it quickly becomes repetitive and messy.

In one of my projects, I needed a clean way to:

* add a **Done button** above the keyboard
* automatically handle both `UITextField` and `UITextView`
* prevent the keyboard from covering input fields
* avoid writing the same logic in every screen

To solve this, I created a reusable utility: **KeyboardToolbarManager**.

---

## 🚀 What This Solves

This implementation:

* Adds a **Done button toolbar automatically**
* Works with both `UITextField` and `UITextView`
* Tracks the active input field
* Adjusts UI when keyboard overlaps content
* Keeps your view controllers clean

---

## 🧠 Key Idea

Instead of manually managing keyboard logic in every screen, this approach uses:

* `NotificationCenter` to track editing events
* A **singleton manager** to centralize logic
* Automatic toolbar attachment
* Dynamic UI shifting when keyboard appears

---

## 🔧 Core Implementation

The manager listens for:

* text field / text view editing
* keyboard show / hide events

```swift
NotificationCenter.default.addObserver(self,
                                       selector: #selector(textFieldDidBeginEditing(_:)),
                                       name: UITextField.textDidBeginEditingNotification,
                                       object: nil)
```

When editing starts, it:

* tracks the active field
* attaches a toolbar

---

## 🧩 Adding Done Toolbar

Instead of repeating code everywhere, toolbar is injected automatically:

```swift
private func makeDoneToolbar() -> UIToolbar {
    let toolbar = UIToolbar()
    
    let flexSpaceLeft = UIBarButtonItem(barButtonSystemItem: .flexibleSpace, target: nil, action: nil)
    let flexSpaceRight = UIBarButtonItem(barButtonSystemItem: .flexibleSpace, target: nil, action: nil)
    
    let doneButton = UIBarButtonItem(title: "✓", style: .prominent, target: self, action: #selector(doneTapped))
    
    toolbar.items = [flexSpaceLeft, flexSpaceRight, doneButton]
    toolbar.sizeToFit()
    
    return toolbar
}
```

Tapping Done simply dismisses the keyboard:

```swift
getKeyWindow()?.endEditing(true)
```

---

## 📱 Handling Keyboard Overlap (Important Part)

This is where most implementations fail.

The manager:

1. Detects keyboard height
2. Calculates overlap with active field
3. Moves the view dynamically

```swift
let overlap = (fieldFrameInWindow.maxY) - (screenHeight - kbFrame.height)
guard overlap > 0 else { return }
```

Then animates:

```swift
vcView.frame.origin.y = self.originalViewY - overlap - 16
```

This ensures the input field is always visible.

---

## 🔄 Reset on Keyboard Hide

When keyboard disappears:

```swift
vcView.frame.origin.y = self.originalViewY
```

This restores the original layout smoothly.

---

## 🧠 Small but Important Detail

To safely access the active window (iOS 15+ compatible):

```swift
UIApplication.shared.connectedScenes
```

This avoids deprecated APIs and ensures future safety.

---

## 📦 Usage

No setup needed in every screen.

Just initialize once (it auto-registers observers):

```swift
KeyboardToolbarManager.shared
```

That’s it—everything works automatically.

---

## 💡 Why This Approach Works Well

* No repetitive code in view controllers
* Handles edge cases like keyboard overlap
* Works across entire app
* Clean and maintainable

---

## 🔗 Full Implementation

👉 Drag and drop file to project and start using it.

---

## ✍️ Final Thoughts

Keyboard handling is often treated as a small detail—but it directly impacts user experience.

By centralizing this logic into a reusable manager, you not only improve UX but also keep your codebase clean and scalable.

---

Built with 💙 by Manpreet Singh
