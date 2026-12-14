# PdfCraft HU – local Hungarian catalogs

Source baseline: PdfCraft `fcf423fc1e1e4a9da9ad37181c488ba2fe4f80fe`.
Original Hungarian catalogs: craft-i18n `77115ea683cd5139d01c4596d59420fe5ee24745`.
The original translators' work is retained under the upstream licenses and attribution included here.
The gap-fill changes add missing Hungarian wording and replace untranslated English copies; other Hungarian rows and the common catalog are retained.

The build script uses these two local catalogs for `hu` whenever a valid `CRAFT_I18N_DIR` checkout is supplied. Other locales still use the external checkout pinned by `craft-i18n.rev`. No installed document contents, PDF identifiers, OCR recognition or processing behavior are changed by these catalogs. Unknown runtime strings still fall back to English.
