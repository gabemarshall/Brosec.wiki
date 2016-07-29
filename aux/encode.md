### Bros Encode Auxiliary Module

The Bros Encode module was designed with web pentesters in mind that often need to encode and decode various payloads (similar to using Burp Suite's encode/decode feature).

The encode module can be accessed from the command line by the following two ways.

```bros encode```

Which will start the encode module with no input.

or

```bros encode '<script>alert(1)</script>'```

Which will start the encode module with the user input already filled.

![](http://i.imgur.com/wxFpA7o.png)

At any time, you can exit and save the <strong>Output</strong> field to your clipboard by pressing the return key.

#### Bros Encode - Encoding Types

By default Bros Encode will start with <b>URL Encoding</b> as the default. Also available are <b>HTML</b>, <b>Base64</b>, and <b>ASCII hex</b>. To cycle through encoding types, use ```Ctrl + e```

![](http://i.imgur.com/wKFHIdh.png)

#### Bros Encode - Modes

Modes simply means switching between Encoding and Decoding. This can be toggled via ```Ctrl + t```

![](http://i.imgur.com/LhE8iRc.png)

#### Bros Encode - Apply Output to Input

While this may sound confusing, all it is doing is applying the current value of the output field to the input field.

For example, lets say you want to double URL encode ```<script>alert(1)</script>```

You would do that by entering ```bros encode '<script>alert(1)</script>'``` from the command line, then pressing ```Ctrl + a```, then pressing the ```return``` key.

![](http://i.imgur.com/5JGkBsl.png)

See the following video for a demonstration.

[![asciicast](https://asciinema.org/a/0mcbx83tc2q4vpgr2hq2cfrbn.png)](https://asciinema.org/a/0mcbx83tc2q4vpgr2hq2cfrbn)
