# Reminders
This documentation is updated as of v0.26.2.     
If this document is not updated in time, please refer to the latest release note.     
'Pre-release' releases are **not** supported by the Wiki. Only use Pre-release versions to test new & unstable features; read any potential release notes come with these versions as guidance.

# Learn About the Variables
Merger is written in HTML, a markup langauge, and its main customisation options are defined through embeded JavaScript scripts, as variables. Below is a introduction to said variables.

## 'Config Section' - All you'll need to customise everything
The 'Config Section' of Merger is located in the upper part of the [merger.html](https://github.com/hifocus/merger/blob/master/merger.html), at the start of the `<body>` tag, below the `<head>` tag.

It looks like this (simplified, view full code [here](https://github.com/hifocus/merger/blob/master/merger.html#L31-L67)):
```html
    <script>
        // Config Section - Please follow the instruction

        var myname = "something";
        var profile = "https://example.com/example.png";
     // var profile = "im.hx@live.cn";

        var usage = "something";
        var wechat = "{wechat_link}";
        var alipay = "{alipay_link}";
        var tenpay = "{tenpay_link}";
        var paypal = "{paypal_link}";

        // Multilingual Support
        var multilingual = true;
        var myname_hans = myname;
        var myname_hant = "{Chinese traditional name}";
        var myname_eng = "{English name}";

        // Dynamic Page Title Supoort
        var branding = true;

        // Customise pay instruction
        var title = "some_custom_title";
        var subtitle = "some_texts" + myname + "some_texts"; // Do not change the `myname` variable here

        var qrcodeapi = "https://www.zhihu.com/qrcode?url=";
        var gravatar_url = "https://gravatar.loli.top/avatar/";
    </script>
```