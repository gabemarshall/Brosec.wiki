## Bros Encode Auxiliary Module

The Bros Encode module was designed with pentesters in mind who are often needing to encode and decode various payloads (similar to using Burp Suite's encode/decode feature).

The encode module has two modes, standard and interactive. Both modes currently support <b>URL</b>, <b>HTML</b>, <b>Base64</b>, <b>ASCII hex</b>, <b>MD5</b>, <b>SHA1</b>, and <b>SHA256</b>. 

<br>
### Bros Encode Standard Mode

The Bros Encode Standard Mode allows for quick encoding/decoding/hashing for an input string. 

For example, to URL encode an XSS payload, you can enter the following:

```
bros encode '<script>alert(1)</script>' url
```
![](https://i.imgur.com/EgTMG88.png)

You can double url encode the string with

```
bros encode '<script>alert(1)</script>' url 2
```

Which can be abbreviated as

```
bros enc '<script>alert(1)</script>' u2
```

You can perform the reverse by entering

```
bros decode '%253Cscript%253Ealert%25281%2529%253C%252Fscript%253E' url 2
```

See ```bros 63``` for more examples.

<br>
### Bros Encode Interactive Mode

```bros encode```

Will start the encode module in interactive mode with no input to start with.

```bros encode '<script>alert(1)</script>'```

Will start the encode module in interactive mode with the user input already filled.

![](https://i.imgur.com/cAh1K9H.png)

At any time, you can exit and save the <strong>Output</strong> field to your clipboard by pressing the return key.

#### Changing Encoding Types

In interactive mode you can cycle through the available encoding types by pressing ```Ctrl + t```

![](https://i.imgur.com/s4sSvZo.png)

##### Changing between Encoding and Decoding

You can flip between encoding and decoding by entering ```Ctrl + f```

##### Apply Output to Input

While Apply Output Value to Input may sound confusing, ```Ctrl + a``` will simply apply the current value of the output field to the input field.

For example, lets say you want to double URL encode ```<script>alert(1)</script>```

You would do that by entering ```bros encode '<script>alert(1)</script>'``` from the command line, then pressing ```Ctrl + a```, then pressing the ```return``` key.

See the following video for a demonstration. 

[![asciicast](https://asciinema.org/a/0mcbx83tc2q4vpgr2hq2cfrbn.png)](https://asciinema.org/a/0mcbx83tc2q4vpgr2hq2cfrbn)
