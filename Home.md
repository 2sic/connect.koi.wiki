# Connect.Koi

Koi is a solution for CMS components to dynamically adjust their output to the CSS-Framework of the current page. In other words, a component can ask the page "what CSS framwork are you using?" and based on that vary the output accordingly.

It is built with all .net CMS-Solutions (or stores etc.) in mind. The current release includes an implementation for DNN 7 to 9, but it can easily ported to any other .net CMS/store, even if it runs on .net core.

## Add Koi Configuration to any DNN Skin/Theme

Any DNN-Skin/Theme can support Koi - without installing anything. Just add a **koi.json** configuration file into the skin/theme folder. As this has no side-effects, we urge all skin/theme makers to include the appropriate koi.json. This is a sample **koi.json** for Bootstrap 3:

```json
{
  "default": {
    "cssFramework": "bs3"
  }
}
```

Here are pre-built koi.json files for the most common css frameworks (just copy into your theme/skin folder): [Bootstrap 3](koi.json/bs3/koi.json), [Bootstrap 4](koi.json/bs4/koi.json), [Foundation 6](koi.json/fnd6/koi.json), [Materialize 1](koi.json/mtz1/koi.json), [Semantic UI 2](koi.json/smt2/koi.json), [UI Kit 2](koi.json/uik2/koi.json). 

For a list of other standardized CSS Framework names, read on.

## Using Koi with DNN/DotNetNuke 7 to 9

<details>
  <summary>
      <strong>Install the Connect.Koi Extension on DNN...</strong>
   </summary>

You can find the latest installable ZIP in the [releases section of this github project](https://github.com/DNN-Connect/connect.koi/releases). Install it as you would any DNN extension.

</details>

## Customizing Components

<details>
  <summary>
      <strong>Koi.Css - get the current CSS framework</strong>
   </summary>

In most situations this isn't even necessary, but if you want to know what framework is currently used, just ask for `Koi.Css`.

Here's a trivial example in a razor file:

```c#
@using Connect.Koi;
<span>Currently using the @Koi.Css framework</span>
```

This will show

```html
<span>Currently using the bs3 framework</span>
```

You can now use this in your code, like in `switch(Koi.Css) {...}` or `if` statements. 
</details>

<details>
  <summary>
      <strong>Koi.If(...) - choose a value</strong>
   </summary>

```c#
@using Connect.Koi;
<span>Bootstrap3 status is @Koi.If("bs3", "true", "false")</span>
```

_Note that you won't use this a lot, because of more helpers - read on._

</details>

<details>
  <summary>
      <strong>Koi.IsUnknown - detect an unknown / undefined framework</strong>
   </summary>

If the skin doesn't publish what it has, then `Koi.Css` will return `unk` for _unknown_. But in most cases, you'll actually have something in mind - so the most common commands will be:

```html
@using Connect.Koi;
<span>@(Koi.IsUnknown ? "unknown" : "it's known!")</span>
```

This will show _unknown_ or _it's known!_ depending on the situation. But there's more.

</details>

<details>
  <summary>
      <strong>Koi.IfUnknown(...) - output if not known</strong>
   </summary>

This syntax is used to explicitly insert something if we have an unknown framework - for example, to include Bootstrap3 if we just don't know what's included:

```c#
@using Connect.Koi;
@Koi.IfUnknown("<link rel='stylesheet' href='https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css'>")
```

</details>

<details>
  <summary>
      <strong>Manually Coding the a Class Attribute (not recommended)</strong>
   </summary>

This manual way is included for those wanting more control - later on I'll show the most efficient way to do the same.

```c#
@using Connect.Koi;
@{
  var mainDivClass = "ga-albums";
  var innerDivClass = "ga-album sc-element";
  switch(Koi.Css) {
    case "bs3":
      mainDivClass += "row";
      innerDivClass += "col-xs-6 col-sm-4 col-md-4 col-lg-4";
      break;
    case "bs4":
      mainDivClass += "row4";
      innerDivClass += "col-xs-6 col-sm-4 col-md-4 col-lg-4";
      break;
    default: // unknown or any other one
      mainDivClass = "row";
      innerDivClass += "col-xs-6 col-sm-4 col-md-4 col-lg-4";
  }
}
<div class="@mainDivClass")>
  @foreach (var album in AsDynamic(Data["Default"]))
  {
    <div class="@innerDivClass">
        ...
    </div>
  }
</div>
```

</details>

<details>
  <summary>
      <strong>Koi.Class - quickly create a Class attribute (recommended)</strong>
   </summary>

Now here's the probably easiest way to build such a class attribute:

```c#
<div @Koi.Class("all='ga-albums' bs3,unk='row' bs4='row4'")>
</div>
```

This does the same as above, basically containing the rules like:

1. all frameworks get the class _ga-albums_
1. bootstrap 3 will also get _row_ added
1. bootstrap 4 will get _row4_ added
1. in case the framework isn't known, it'll do the same thing as bootstrap 3

</details>

## Standardized CSS Framework Codes

These codes are standardized so that theme-developers use the same keys to identify CSS frameworks. These are the most widespread frameworks as of now:

* `all` reserved to mark things that apply to all frameworks
* `bs3` [Bootstrap 3](https://getbootstrap.com/docs/3.3/) - download [koi.json](koi.json/bs3/koi.json)
* `bs4` [Bootstrap 4](https://getbootstrap.com/) - download [koi.json](koi.json/bs4/koi.json)
* `fnd6` [Foundation 6](https://foundation.zurb.com/) - download [koi.json](koi.json/fnd6/koi.json)
* `mtz1` [Materialize 1](http://materializecss.com/) - download [koi.json](koi.json/mtz1/koi.json)
* `smt2` [Semantic UI 2](https://semantic-ui.com/) - download [koi.json](koi.json/smt2/koi.json)
* `uik2` [UI Kit 2](https://getuikit.com/v2/) - download [koi.json](koi.json/uik2/koi.json)
* `unk` reserved to mark things that apply when the framework isn't known

Review the [full list of css framework codes](css-framework-codes) for more.

## FAQ

<details>
  <summary>
      <strong>How to use Koi with private CSS frameworks?</strong>
   </summary>

You can always use your own code. Let's say you have your company internal CSS-Framework called **Blast**. You can just make up a code for it - like _blst_ and use that in your `koi.json` and in your code. Prefer longer codes, because others may some day clash with a public code, like _bs1_ would eventually clash with **Bootstrap**.

The public codes will always be 2-3 characters + version number, so use something different and you'll be safe.

</details>

<details>
  <summary>
      <strong>How to Use Koi if a public framework code is not yet standard?</strong>
   </summary>

If the public framework has a minimum adoption according to the [rules](css-framework-codes#rules-for-adding-css-frameworks), please post an issue. Otherwise, please make up a code which likely would become the standard and work with that, until it becomes standardized. 

</details>

