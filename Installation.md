To install Get-Page, you have many options.

We're made of JavaScript (proxies are made of node.js and python though, but you do not need to worry about that), so you can add it to your website via a LOT of ways.

## 1. CDN
The easiest way and maybe the fastest is to use the jsdelivr cdn. You just need to add the URL in the script tag:

```
<script src="https://cdn.jsdelivr.net/gh/carrotscript/get-page/install.min.js"></script>
```

If you want a readable version, you can use the `.js` file.

```
<script src="https://cdn.jsdelivr.net/gh/carrotscript/get-page/install.js"></script>
```

By default, it uses the latest LTS version, but you can specify a different version like this:

```
<script src="https://cdn.jsdelivr.net/gh/carrotscript/get-page@<version>/install.min.js"></script>
```

NOTE: New versions may take time to load onto the CDN.

To get the beta version, you have to add the `beta` in the place of the version. So like this:

```
<script src="https://cdn.jsdelivr.net/gh/carrotscript/get-page@beta/install.min.js"></script>
```

## 2. Host it yourself

If you want to modify the code, you need to host it yourself. You can do that by downloading the source code link:

<a href="https://carrotscript.github.io/get-page/install.js">Download LTS</a>
<a href="https://cdn.jsdelivr.net/gh/carrotscript/get-page@beta/install.js">Download BETA</a>

NOTE: The source code is not minified