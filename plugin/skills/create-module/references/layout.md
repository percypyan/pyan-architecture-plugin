# First module layout

Keep the app's existing layout. For a fresh project start with one feature directory per module. A module can live in the app target. Split out a package only when the project needs that boundary.

```text
App/
  LibraryApp.swift
  Dependencies.swift
  Modules/
    Library/
      LibraryBuilder.swift
      LibraryPreviewer.swift
      Screens/
        LibraryRoute.swift
        Shelf/
          ShelfPresenter.swift
          ShelfScreen.swift
      Modals/
        LibraryModal.swift
        DeleteBook/DeleteBookModal.swift
      Services/
        Catalog/
          Catalog.swift
          ProductionCatalog.swift
          MockCatalog.swift
    Settings/
      SettingsBuilder.swift
      Screens/...
```

Omit unused folders, mocks and previewers. Move services shared across features to their common owner.
