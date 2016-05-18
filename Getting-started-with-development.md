## Downloading and building the files
Node & npm
Gulp

## Testing

### BrowserSync

### Local Ghost & SymLink
Personally I recommend having Saga in a separate folder and then SymLinking the folder into the Ghost theme folder. This works great when working with other themes as well and makes it easy to keep the two separate.

```
Ghost/
|– core/
|– content/
|   |– /themes/           # Theme folder
|   |   |– /Casper/       # Default Ghost theme
|   |   |– /Saga/         # Symlinked Saga Folder
|   |– /apps/                       ↑
|   |...                         SymLink
|...                                ↑
Saga/                     # Saga Project Folder
|– assets/
|– sass/
|– partials/
|...
```
For this to work optimally Ghost needs to be started in development mode, meaning it will continously refresh theme files when they are changed, this pairs very well with BrowserSync.