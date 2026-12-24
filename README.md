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

### One server, two ports

I also built [YAMLer](https://www.yamler.com/), a browser-based YAML editor. Its YAML validator flags the second `port` key in this configuration.

```yaml
server:
  port: 8080
  port: 9090
```

Which port should the server use? The file alone can't tell you. YAML Fixer previews both edits so you can choose which value to keep. Your file stays in your browser.

[Try the duplicate-key example in YAMLer →](https://www.yamler.com/yaml-fixer/#example=duplicate-keys)

### One order ID, two numbers

I built [Parqueter](https://parqueter.com/), a free Parquet file viewer and validator that runs in your browser. The first `order_id` in my sample file is just above JavaScript’s safe integer limit.

```js
const id = "9007199254740993"
Number(id).toString() // "9007199254740992"
BigInt(id).toString() // "9007199254740993"
```

Look at the last digit. `Number` rounds the ID down by one. Parqueter displays the exact `BIGINT` value without uploading your file.

[Check the first order ID in Parqueter →](https://parqueter.com/parquet-viewer/?sample=orders)
