`com.sciencesquad.health.core.ui.BottomSheet;`

### New methods:

`addTextInput(String tag, String hint)` - adds a text input to the BottomSheet with the given hint value and tag

`addTextInput(String tag, String hint, String value)` - adds a text input to the BottomSheet with the given hint value, tag, and default value

`addAction(String tag, String text, int icon)` - adds an action button (just some clickable text) with the given tag and icon. If icon is set 0, no icon will be displayed

`setOnAction(String tag, Runnable onAction)` - what to do when the action button is pressed. Use the same tag as in addAction. May not work properly if called before the tag is added via addAction.

`getViewByTag(String tag)` - returns the view of View type corresponding to the tag. I recommend not trying to get a tag that you haven't set. Text inputs should be cast to EditText, and action buttons should be cast to LinearLayout - although you really shouldn't ever need to mess with the action button.

`getTextInputValue(String tag)` - returns the String in the text input with the tag. Does some of the dirty work for you.

### Example

    BottomSheet dialog = new BottomSheet(getActivity());
    dialog.addTextInput("name", "Name")
        .addTextInput("age", "Age")
        .addAction("save", "Save", saveIcon)
        .setOnAction("save", () -> {
            name = dialog.getTextInputValue("name");
            age = Integer.parseInt(dialog.getTextInputValue("age"));
            // Do something with the information
        })
        .addAction("cancel", "Cancel", cancelIcon) // No need to setOnAction, dialog will automatically close
        .show();