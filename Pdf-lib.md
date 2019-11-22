To use pdf exporter lib, you need to specify the font in styles and add a font into assets folder. Currently Open Sans is available only.

Html example:
`<style>html{ font-family: 'Open Sans' }</style>`

Java example:
`renderer.getFontResolver().addFont("assets/fonts/openSans.ttf", BaseFont.IDENTITY_H, BaseFont.NOT_EMBEDDED);`

TODO: pass font into Java handler to allow more dynamic change of fonts.