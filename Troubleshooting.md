Translations work in debug but not when I release a ClickOnce
---
If translations seem to work when debugging, but not when publishing with, say ClickOnce, it may be necessary to change the properties of the ".mo" files (which you did include in your project) to type: "Content" and build action: "Copy if newer"

Translations work in debug but not when I release a ClickOnce that merely references the project with the translations
---
Same as above, but content files are only considered from the project being published.  

Inspired by this https://github.com/dotnet/sdk/pull/1246 you may add the following to your csproj


`<Content Include="..\..\..\Utilities\CommonUtilities\Locale\**\*.mo" Link="Locale\%(RecursiveDir)%(Filename)%(Extension)">`
      `<CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>`
`</Content>`