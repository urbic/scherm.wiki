
# Methods

## Constructor

* `Scherm`->**`new`**

  Create and return a new `Scherm` object.

## Clear the Screen

* _`$self`_->**`clearScreen`**

  Clear the screen.

* _`$self`_->**`clearToBeginningOfLine`**

  Clear the current line from the beginning to the current cursor position, inclusive.

* _`$self`_->**`clearToEndOfLine`**

  Clear the current line from the current cursor position to the end, inclusive.

## Text Output

* _`$self`_->**`writeString`**(_`$string`_)

  Output _`$string`_ at the current cursor position. The cursor is moved to the position after the last outputted character.

* _`$self`_->**`fillCharacter`**(_`$character`_, _`$height`_, _`$width`_)

  Fill a rectangular area of the screen with a given _`$height`_ and _`$width`_ using a given _`$character`_. The upper left corner of the rectangle is in the current cursor position. The cursor is moved to the position after the lower right corner of the rectangle.

## Cursor Movement and Location

* _`$self`_->**`moveCursor`**(_`$row`_, _`$column`_)

  Move the cursor to the given _`$row`_ and _`$column`_.

* _`$self`_->**`homeCursor`**

  Move the cursor to the upper left corner of the screen.

* _`$self`_->**`saveCursor`**

  Save the current cursor location.

* _`$self`_->**`restoreCursor`**

  Restore previously saved cursor location.

* _`$self`_->**`locateCursor`**

  Return the current cursor location (row and column) in two-element array.

## Cursor Visibility

* _`$self`_->**`setCursorVisibility`**(_`$visibility`_)

  Set cursor visibility mode to _`$visibility`_. Available modes are: **`CURSOR_INVISIBLE`**, **`CURSOR_NORMAL`**, **`CURSOR_VERY_VISIBLE`**.
