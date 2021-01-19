
https://stackoverflow.com/questions/15414678/how-to-decode-a-base64-string

```
PS > [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String("YmxhaGJsYWg=")
```