
# Methods

## Text output

* _`$self`_->**`writeString`**(_`$string`_)

Output _`$string`_ at the current cursor position. The cursor is moved to the position after the last outputted character.

* _`$self`_->**`fillCharacter`**(_`$character`_, _`$height`_, _`$width`_)

Fills a rectangular area of the screen with a given _`$height`_ and _`$width`_ using a given _`$character`_. The upper left corner of the rectangle is in the current cursor position. The cursor is moved to the position after the lower-right corner of the rectangle.
