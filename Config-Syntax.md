The default config (located at `/config/defaultserverlist.json`) looks like this:
```json
{
  "useURL": false,
  "url": "",
  "servers": {}
}
```
#### `"servers"`
Between the curly braces `{}` you can add a list of name/ip pairs. If the server is using a the default port (25565), you do not have to include it. You can use [formatting codes](https://minecraft.fandom.com/wiki/Formatting_codes) in the server-name.
*Example:*
```json
{
  "useURL": false,
  "url": "",
  "servers": {
    "My Server 1": "myserver.example.com",
    "My Server 2": "myserver.example.com:1337",
    "§4§k__ §5My §6Special §2Server §4§k__": "other.example.com"
  }
}
```
#### `"useURL"` and `"url"`
You can provide a JSON file via an URL. set `"useURL": true` and paste the direct link to `url`. The contents of `servers` will be ignored. *Example:*
```json
{
  "useURL": true,
  "url": "https://gist.githubusercontent.com/glowredman/c353ffe1ec49c7afb832b3f24be21171/raw/a19bac25b00df415666c9faffd4a56a6701be1f5/servers.json",
  "servers": {}
}
```