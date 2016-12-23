### Bros Encode Auxiliary Module

The Bros Encode module was designed with pentesters in mind that often need to encode and decode various payloads (similar to using Burp Suite's encode/decode feature).

The encode module has two modes, interactive and standard.

#### Bros Encode Interactive Mode

```bros encode```

Will start the encode module in interactive mode with no input to start with.

```bros encode '<script>alert(1)</script>'```

Will start the encode module in interactive mode with the user input already filled.

![](https://i.imgur.com/cAh1K9H.png)

At any time, you can exit and save the <strong>Output</strong> field to your clipboard by pressing the return key.

#### Bros Encode - Encoding Types

Bros Encode supports <b>URL Encoding</b>, <b>HTML</b>, <b>Base64</b>, <b>ASCII hex</b>, <b>MD5</b>, <b>SHA1</b>, and <b>SHA256</b>. In interactive mode, you can cycle through the available encoding types by pressing ```Ctrl + t```

![](https://i.imgur.com/s4sSvZo.png)

##### Changing between Encoding and Decoding

You can flip between encoding and decoding by entering ```Ctrl + f```

##### Apply Output to Input

While Apply Output Value to Input may sound confusing, ```Ctrl + a``` will simply apply the current value of the output field to the input field.

For example, lets say you want to double URL encode ```<script>alert(1)</script>```

You would do that by entering ```bros encode '<script>alert(1)</script>'``` from the command line, then pressing ```Ctrl + a```, then pressing the ```return``` key.

See the following video for a demonstration. 

[![asciicast](https://asciinema.org/a/0mcbx83tc2q4vpgr2hq2cfrbn.png)](https://asciinema.org/a/0mcbx83tc2q4vpgr2hq2cfrbn)
