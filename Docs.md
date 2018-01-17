_Welcome to the AMP-HTML Documentation. If you want to contribute to the docs, refer to the [guidelines for contribution](https://github.com/jonhue/amphtml/blob/master/CONTRIBUTING.md)._
<br><br>
* [About amp-html components](#about-amp-html-components)
    * [Rendering a component](#rendering-a-component)
* [Components Reference](#components-reference)
<br><br>
## About amp-html components

amp-html components allow you to use AMP specific tags and features in your Ruby on Rails views.

### Rendering a component

amp-html utilizes [Mozaic](https://github.com/jonhue/mozaic) to specify components:

```haml
= component "amp/#{name}"
```
<br><br>
## Component References

* [Forms](https://github.com/jonhue/amp-html/blob/master/components/form.md)