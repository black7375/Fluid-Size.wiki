<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Font](#font)
- [Box](#box)
- [Options](#options)
    - [unit](#unit)
    - [max](#max)
    - [limit](#limit)

<!-- markdown-toc end -->

## Font
| API                                          | CSS                                                                               |
|----------------------------------------------|-----------------------------------------------------------------------------------|
| font-size($size, $options or $max-size)      | [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size)           |
| line-height($size, $options or $max-size)    | [line-height](https://developer.mozilla.org/en-US/docs/Web/CSS/line-height)       |
| text-indent($size, $options or $max-size)    | [text-indent](https://developer.mozilla.org/en-US/docs/Web/CSS/text-indent)       |
| letter-spacing($size, $options or $max-size) | [letter-spacing](https://developer.mozilla.org/en-US/docs/Web/CSS/letter-spacing) |
| word-spacing($size, $options or $max-size)   | [word-spacing](https://developer.mozilla.org/en-US/docs/Web/CSS/word-spacing)     |
| tab-size($size, $options or $max-size)       | [tab-size](https://developer.mozilla.org/en-US/docs/Web/CSS/tab-size)             |


## Box

| API                                          | CSS                                                                           |
|----------------------------------------------|-------------------------------------------------------------------------------|
| width($size, $options or $max-size)          | [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width)               |
| height($size, $options or $max-size)         | [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height)             |
| border-width($size, $options or $max-size)   | [border-width](https://developer.mozilla.org/en-US/docs/Web/CSS/border-width) |
| margin($size, $options or $max-size)         | [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin)             |
| margin-top($size, $options or $max-size)     | [margin-top](https://developer.mozilla.org/en-US/docs/Web/CSS/margin)         |
| margin-bottom($size, $options or $max-size)  | [margin-bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/margin)      |
| margin-left($size, $options or $max-size)    | [margin-left](https://developer.mozilla.org/en-US/docs/Web/CSS/margin)        |
| margin-right($size, $options or $max-size)   | [margin-right](https://developer.mozilla.org/en-US/docs/Web/CSS/margin)       |
| padding($size, $options or $max-size)        | [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding)           |
| padding-top($size, $options or $max-size)    | [padding-top](https://developer.mozilla.org/en-US/docs/Web/CSS/padding)       |
| padding-bottom($size, $options or $max-size) | [padding-bottom](https://developer.mozilla.org/en-US/docs/Web/CSS/padding)    |
| padding-left($size, $options or $max-size)   | [padding-left](https://developer.mozilla.org/en-US/docs/Web/CSS/padding)      |
| padding-right($size, $options or $max-size)  | [padding-right](https://developer.mozilla.org/en-US/docs/Web/CSS/padding)     |


## Options

Options consist of global and scoped options.

- Global Option: Setting it as a `variable` changes the default value of the whole.
- Scoped Option: It is provided as an argument(`map` type) to the function, and when used, applies only to the current value.

```scss
// Global Option
$option1: value1;
$option2: value2;

// Scoped Option
body {
  @include font-size(16px, (option1: value1, option2: value2));
}
```


| API   | Description                   | Default | Types             | Global Variable | Scoped Key        | Dependency      |
|-------|-------------------------------|---------|-------------------|-----------------|-------------------|-----------------|
| unit  | Unit of result                | `each`  | `each` or Units   | $fls-unit       | unit              | None            |
| max   | Max size                      | `null`  | `null` or Length  | $fls-max        | max <br> max-size | None            |
| limit | A method of limiting the size | `size`  | `size` or `break` | $fls-limit      | limit             | max: not `null` |

### unit

The units of results can be set.

- `each`(default): Font(`rem`), Box(`px`);
- Units: `px`, `pt`, `em`, `rem` , ...Etc. Please refer to [sass-unitconverter](https://github.com/black7375/sass-unitconverter).


### max

Limit the maximum size.

- `null`(default): Do not limit the size.
- Length: A number with units. (It should be instantiated.)


### limit

A method of limiting the size.

- `size`(default): Limit the size assigned to each brake. (Changing slowly)
- `break`: Leave the size assigned to each brake and add a brake point. (Changes rapidly and stops)
