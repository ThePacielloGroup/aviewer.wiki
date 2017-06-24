# Accessibility Viewer (aViewer)

[[images/aviewer-overview.png|alt=aViewer interface overview]]

## Features

- Exposes MSAA, iAccessible2, ARIA, HTML DOM and [UI Automation](https://en.wikipedia.org/wiki/Microsoft_UI_Automation) properties. **Note:** UIA properties will only be displayed for browsers that support it i.e. Internet Explorer, same goes for IA2 which is supported in FireFox and Chrome, but not IE.
- Displays a navigable [accessibility tree](https://www.w3.org/TR/wai-aria-implementation/#def_accessibility_tree). The tree scope can be customized via the ‘view’ menu.
- Accessibility properties, accessibility tree and HTML code panes.
- Customize which MSAA, IAccessible2 and UIA properties to display via the settings dialog.
 
  [[images/aviewer-settings.png|alt=aViewer's settings, showing the various MSAA/IAccessible2/UIA properties that can be selectively displayed]]
- Show balloon tip with MSAA, IA2 and HTML code information on element hover, focus or as you navigate the accessibility tree. Information to display in the balloon tip can be customized by using the View <kbd>ALT + V</kbd> menu – ‘balloon tips’ sub menu.

  [[images/aviewer-balloon.png|alt=A focused submit button in a web page, with a ballon tooltip showing its relevant MSAA properties]]
- Customize what to display via the view menu <kbd>ALT + V</kbd>:

  [[images/aviewer-view-select-display.png|alt=aViewer's 'View > Select Display' menu]]
- [IAccessible2 relations](http://accessibility.linuxfoundation.org/a11yspecs/ia2/docs/html/interface_i_accessible_relation.html) are  listed in the object information tree view. What this means is that if an element has an associated label which is associated using the IA2 labelledby relation type (for example, this relation is used extensively in FireFox) or it has any of the [ARIA relationship attributes](https://www.w3.org/TR/wai-aria-1.1/#attrs_relationships) (also supported in FireFox) you can select the relation  target in the tree view and the element it is referenced by will be highlighted in the page.

  [[images/aviewer-relation2.png|alt=aViewer showing an outline to denote relationship between two elements associated via aria-labelledby and aria-describedby]]

## The aViewer toolbar

1. Watch Focus <kbd>F4</kbd> – Information will be displayed for the element that has focus
2. Watch Cursor <kbd>F5</kbd> – Information will be displayed for the element that is under the cursor
3. Show Highlight Rectangle <kbd>F6</kbd> – places a visible highlight rectangle around the element that is currently being inspected
4. Show tooltip <kbd>F3</kbd> – displays tooltip in context with MSSA information (note: accessible name for this button is not currently user friendly)
5. Copy Text to Clipboard <kbd>F7</kbd> – copies all the information currently displayed to the clipboard
6. Focus Rectangle Only <kbd>F8</kbd> – disables all features except the keyboard focus rectangle
7. Navigate to Parent Object <kbd>F9</kbd>
8. Navigate to First Child Object <kbd>F10</kbd>
9. Navigate to Previous Sibling Object <kbd>F11</kbd>
10. Navigate to Next Sibling Object <kbd>F12</kbd>
11. Show Online Help <kbd>F1</kbd> – opens the Aviewer help in a browser window.
12. Desktop Mode – Disables HTML and ARIA inspection features.
13. Settings
  1. Modify displayed properties via the check boxes
  2. Change font and size
  3. In order to inspect IAccessible2 information the DLL needs to be registered on initial use.
    - Register
    - Unregister
 
## Keyboard Shortcuts

For moving focus to:

- Treeview: <kbd>SHIFT + F1</kbd>
- Listview: <kbd>SHIFT + F2</kbd>
- Editbox: <kbd>SHIFT + F3</kbd>

**Note:** the settings and desktop mode don’t currently have keyboard shortcuts, but can be activated using the keyboard by tabbing to the toolbar then using the arrow keys, then spacebar/enter to enable/disable.

**Note:** this version does play better with screen readers and  we are working on improvements.

**Note:** the HTML view works in FireFox and IE, but not Chrome as Chrome not expose the required information.

## Issues

There are still issues for screen reader users, that we are working on, but we hope this is a step in the right direction.

- When navigating the page content (not via the accessibility tree), the balloon tips can only be displayed using keyboard navigation on focusable elements (any element will display a balloon tips using the mouse). I have created a simple bookmarklet that adds tabindex=0 to every element on a page:
Add `tabindex=0` This can be used by keyboard only users to allow in page navigation of all elements. We will look also at adding this as a feature of aViewer.
- Appears to work better on windows Vista than windows 7, especially with NVDA.

You can try aViewer out on a [test page](http://www.html5accessibility.com/tests/form-test.html) which includes all the HTML/HTML5 form controls. **Note:** the level of implementation support for new HTML5 controls varies by browser.

**Note:** the HTML code view works in FireFox and IE, but not Chrome as Chrome does not expose the required information. In Firefox the code view displays the inner HTML for the currently focused element. In IE it displays the outer HTML for the currently focused element.