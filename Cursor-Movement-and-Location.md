* _`$self`_->**`moveCursor`**(_`$row`_, _`$column`_)

  Move the cursor to the given _`$row`_ and _`$column`_.

* _`$self`_->**`moveCursorToRow`**(_`$row`_)

  Move the cursor to the given _`$row`_.

* _`$self`_->**`moveCursorToColumn`**(_`$column`_)

  Move the cursor to the given _`$column`_.

* _`$self`_->**`shiftCursor`**(_`$direction`_, _`$n`_)

  Move cursor relative to the current position in the given _`$direction`_ in _`$n`_ steps. Valid directions are **`DIR_RIGHT`**, **`DIR_UP`**, **`DIR_LEFT`**, **`DIR_DOWN`**.

* _`$self`_->**`moveCursorHome`**

  Move the cursor to the upper left corner of the screen.

* _`$self`_->**`saveCursor`**

  Save the current cursor location.

* _`$self`_->**`restoreCursor`**

  Restore previously saved cursor location.

* _`$self`_->**`locateCursor`**

  Return the current cursor location (row and column) in two-element array.