Qt Designer does not support some important things to make use of all our widgets.
Some works has to be done directly into Qt Designer itself.
Here is the noted points to be worked:

- Make QColorDialog::ColorDialogOptions a Q_FLAGS.
- Make QColor::NameFormat a Q_ENUMS.
- Create a QPen property editor.
- Create a QMargins property editor.
- Make QDir::Filters a Q_ENUMS.