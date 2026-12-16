## Hi, I’m DigitalGardenSK 👋

I build web tools for people who work with product catalogs and data imports. My current project is [**XMLer**](https://xmler.com/), a free XML viewer and editor that runs entirely in your browser.

### One product ID, two prices

A feed can be well-formed XML and still list the same product twice. In my sample catalog, `A1` appears first at `19` and then at `21`. This XPath query picks out the second entry.

```xpath
//product[@id = preceding-sibling::product/@id]
```

[Run the example in XMLer →](https://xmler.com/xml-viewer/#example=duplicates)

### How I built the editor

When you rename a tag across a feed, XMLer changes the opening and closing tags in the source. It preserves attributes, comments and spacing, and you can undo the entire batch in one step.

I use **JavaScript**, **CodeMirror** and **saxes** for the editor, with **Node.js** and **Playwright** for testing.
