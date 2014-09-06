Qt Designer does not support some important things to make use of all our widgets.
Some works has to be done directly into Qt Designer itself.
Here is the noted points to be worked:

- Make QColorDialog::ColorDialogOptions a Q_FLAGS so the enum can be used as a Qt Designer property flag.
- Make QColor::NameFormat a Q_ENUMS in Qt namespace so the enum can be use in Qt Designer as a property enum.
- Create an editor for QPen to allow to edit properties for a pair of QBrush (already existing) / QPen.
- Create a QMargins property editor