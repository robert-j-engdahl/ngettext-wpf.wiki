Translations work in debug but not when I release a ClickOnce
---
If translations seem to work when debugging, but not when publishing with, say ClickOnce, it may be necessary to change the properties of the ".mo" files (which you did include in your project) to type: "Content" and build action: "Copy if newer"