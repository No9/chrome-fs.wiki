# v10.0.0

### Support File Chooser
When a chrome [FileEntry](https://developer.mozilla.org/en-US/docs/Web/API/FileEntry) is passed to [fs.open](https://github.com/No9/chrome-fs/blob/master/chrome.js#L441) as the first parameter [fs.open](https://github.com/No9/chrome-fs/blob/master/chrome.js#L441) will internally convert it to a chrome-fs file descriptor. 

This is to make integration with the [filechooser object](https://developer.chrome.com/apps/fileSystem#method-chooseEntry) a little more straight forward. 

