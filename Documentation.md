## Models

<details>
    <summary>FT\RFC_ABNF\ABNF</summary>

```mermaid
classDiagram
class ABNF {
    public readonly string $rule
    public readonly string $notation
    public readonly string $definition
    public readonly array $chars
    public readonly string $regexp
}
```
- `rule` - Spec identifier
- `notation` - ABNF notation
- `definition` - Human readable definition
- `chars` - All chars in the respective ABNF rule
- `regexp` - The compiled regexp for a given rule

</details>

<details>
    <summary>FT\RFC_ABNF\Core</summary>

```mermaid
classDiagram
class Core {
    public static function ALPHA() : ABNF;
    public static function BIT() : ABNF;
    public static function CHAR() : ABNF;
    public static function CR() : ABNF;
    public static function CRLF() : ABNF;
    public static function CTL() : ABNF;
    public static function DIGIT() : ABNF;
    public static function DQUOTE() : ABNF;
    public static function HEXDIG() : ABNF;
    public static function HTAB() : ABNF;
    public static function LF() : ABNF;
    public static function LWPS() : ABNF;
    public static function OCTET() : ABNF;
    public static function SP() : ABNF;
    public static function VCHAR() : ABNF;
    public static function WSP() : ABNF;
    public static function OWS() : ABNF;
    public static function RWS() : ABNF;
    public static function BWS() : ABNF;
}
```
</details>

<details>
    <summary>FT\RFC_ABNF\RegexBuilder</summary>

```mermaid
classDiagram
class RegexBuilder {
    public function captureGroup(RegexBuilder | string $value, string $name = null) : RegexBuilder;

    public function group(RegexBuilder | string $value) : RegexBuilder;

    public function optional() : RegexBuilder;

    public function zeroOrMore() : RegexBuilder;

    public function oneOrMore() : RegexBuilder;

    public function repitition(int $min, ?int $max = PHP_INT_MAX) : RegexBuilder;

    public function with(string $spec_identifier) : RegexBuilder;

    public function withCommaSeparated(string $spec_identifier) : RegexBuilder;

    public function text(string $text) : RegexBuilder;

    public function abnf(string $abnf_expression, bool $remove_whitespace = true) : RegexBuilder;

    public function build() : string;
}
```
</details>

## RegexBuilder

### Building with method builder pattern

The following are the two main methods used to build regexps based on ABNF rules in specs:

1. `with(string $spec_identifier)`
2. `withCommaSeparated(string $spec_identifier)`

In other words, build a pattern *with* the given ABNF rule name.

What happens is the RegexBuilder class will use reflection to find a method by the name you provide and invoke it to automatically get the regexp and append it to the builder's pattern.

For example, the following are equivalent:

|A|B|
|--|--|
| `new RegexBuilder(Specs::RFC9110)->with("tchar")->build()` | `RFC9110::TCHAR()->regexp`

This comes in handy when building long and complex ABNF rules

`withCommaSeparated()` is a little different in that it returns the specs regular expression *plus* a group of comma separated values of the same expression

For example, some RFC specs will have the notation of something like this:

`#element`

The pound sign (`#`) indicates a comma separated list => `element *( OWS "," OWS element )`


The following demonstrates:

```
(new RegexBuilder(Specs::RFC9110))
    ->withCommaSeparated("digit")
    ->build()
```

outputs:

```
[\x30-\x39](?:[\x20\x09]*,[\x20\x09]*[\x30-\x39])
```

> If a rule name does not exist in a spec for the given expression, it will be omitted from translation and not throw any errors

### Building with ABNF Expressions

The only way to build using ABNF expressions is `RegexBuilder#abnf`

Just like building via the method builder pattern, experessions are built with 'variables' or templates using the name of the ABNF rule name or identifier.

The syntax to indicate an ABNF rule identifier in an expression is to precede the rule name with a colon `:`. For example, to build an expression with digits you would do the following:

```
(new RegexBuilder(Specs::RFC9110))->abnf(":digit")->build()
```

There is no limit to how many rule names you can specify in an expression.

> Anything that is not prefixed with a `:` will be used as-is text and appended to the builder's pattern

> If a rule name does not exist in a spec for the given expression, it will be omitted from translation and not throw any errors.

A more complex abnf example using the [RFC9110 IMF-fixdate rule](https://www.rfc-editor.org/rfc/rfc9110.html#section-5.6.7-10):

```
 IMF-fixdate  = day-name "," SP date1 SP time-of-day SP GMT
  ; fixed length/zone/capitalization subset of the format
  ; see Section 3.3 of [RFC5322]
```

Is expressed in the following way:

```
(new RegexBuilder(Specs::RFC9110))
    ->abnf(":day-name, :SP :date1 :SP :time-of-day :SP GMT")
    ->build()
```

Notice that anything not prefixed with `:` is considered string literal syntax

Comma separated values in the abnf expression can be expressed using the same syntax used in most specs:

`#<rule name>`

For example:

```
(new RegexBuilder(Specs::RFC9110))->abnf(":#digit")->build()
```

outputs:
```
[\x30-\x39](?:[\x20\x09]*,[\x20\x09]*[\x30-\x39])
```