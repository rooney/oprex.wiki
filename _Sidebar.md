### [Examples](/rooney/oprex/wiki/Examples)
- [IPv4 Address](/rooney/oprex/wiki/Examples#1-ipv4-address)
- [BEGIN-something-END](/rooney/oprex/wiki/Examples#2-begin-something-end-eg-extracting-title-from-html)
- [Date](/rooney/oprex/wiki/Examples#3-date)
- [Time](/rooney/oprex/wiki/Examples#4-time)
- [Blood Type](/rooney/oprex/wiki/Examples#5-blood-type)
- [Quoted String](/rooney/oprex/wiki/Examples#6-quoted-string-with-escape-support) (with escape support)
- [Comma-Separated Values](/rooney/oprex/wiki/Examples#7-comma-separated-values)
- [Password Checks](/rooney/oprex/wiki/Examples#8-password-checks)
- [Balanced Parentheses](/rooney/oprex/wiki/Examples#9-balanced-parentheses)

### [Installation](/rooney/oprex/wiki/Installation,-How-to-Use#installation)
- [Usage](/rooney/oprex/wiki/Installation,-How-to-Use#usage)
- [As command line tool](/rooney/oprex/wiki/Installation,-How-to-Use#as-command-line-tool)

### [Tutorial](/rooney/oprex/wiki/Tutorial)
- [CSS Color](/rooney/oprex/wiki/Tutorial#css-color)
- [Stuff-inside-brackets](/rooney/oprex/wiki/Tutorial#another-example-stuff-inside-brackets)

### [Examples Explained](/rooney/oprex/wiki/Tutorial#examples-explained)
- [Number-string Range Literal](/rooney/oprex/wiki/Tutorial#1-match-a-range-of-number-strings)
- [Backreference](/rooney/oprex/wiki/Tutorial#2-backreference)
- [Flags](/rooney/oprex/wiki/Tutorial#3-flags)
- [Match-anything-until](/rooney/oprex/wiki/Tutorial#4-match-anything-until)
- [Recursion](/rooney/oprex/wiki/Tutorial#5-recursion)
- [Global Variables](/rooney/oprex/wiki/Tutorial#6-global-variables)
- [Anchors](/rooney/oprex/wiki/Tutorial#7-anchors)

### [Reference Manual](/rooney/oprex/wiki/Reference-Manual)

#### [Built-in Variables](/rooney/oprex/wiki/Reference-Manual#1-built-in-variables)
- [Built-in Character Classes](/rooney/oprex/wiki/Reference-Manual#11-built-in-character-classes)
- [Built-in Expressions](/rooney/oprex/wiki/Reference-Manual#12-built-in-expressions)
- [Special Built-ins](/rooney/oprex/wiki/Reference-Manual#special-built-ins): `WOB`, `wordchar`, `non-linechar`

#### [Main Syntax](/rooney/oprex/wiki/Reference-Manual#2-main-syntax)
- [Flags](/rooney/oprex/wiki/Reference-Manual#21-flags)
  - [Global Flags](/rooney/oprex/wiki/Reference-Manual#211-global-flags)
  - [Scoped Flags](/rooney/oprex/wiki/Reference-Manual#212-scoped-flags)
  - [Flags Example](/rooney/oprex/wiki/Reference-Manual#213-flags-example)
  - [Default Flags](/rooney/oprex/wiki/Reference-Manual#default-flags)
- [Comments](/rooney/oprex/wiki/Reference-Manual#22-comments)
- [Expression](/rooney/oprex/wiki/Reference-Manual#23-expression)

#### [String Literal](/rooney/oprex/wiki/Reference-Manual#3-string-literal)
- [Word Boundaries](/rooney/oprex/wiki/Reference-Manual#31-word-boundaries)

#### [String-of-Digits Range Literal](/rooney/oprex/wiki/Reference-Manual#4-string-of-digits-range-literal)
- [`"min".."max"`](/rooney/oprex/wiki/Reference-Manual#41-between-and-including-two-numbers)
  - [No Leading Zero](/rooney/oprex/wiki/Reference-Manual#no-leading-zero)
  - [With Leading Zero](/rooney/oprex/wiki/Reference-Manual#with-leading-zero)
  - [Optional Leading Zero](/rooney/oprex/wiki/Reference-Manual#optional-leading-zero)
- [`"min"..`](/rooney/oprex/wiki/Reference-Manual#42-greater-than-or-equal-to-a-number-maxless-range)

#### [Variable](/rooney/oprex/wiki/Reference-Manual#5-variable)
- [Assignment/Definition](/rooney/oprex/wiki/Reference-Manual#51-assignmentdefinition)
- [Scoping](/rooney/oprex/wiki/Reference-Manual#52-scoping)
  - [Global Scope](/rooney/oprex/wiki/Reference-Manual#53-global-scope)
  - [Scoping-Error Examples](/rooney/oprex/wiki/Reference-Manual#54-scoping-error-examples)
  - [Recursion](/rooney/oprex/wiki/Reference-Manual#55-recursion)

#### [Character Class](/rooney/oprex/wiki/Reference-Manual#6-character-class)
- [Starts With](/rooney/oprex/wiki/Reference-Manual#6-character-class) `:`
- [Character Literal](/rooney/oprex/wiki/Reference-Manual#61-character-literal)
- [Escape Characters](/rooney/oprex/wiki/Reference-Manual#62-escape-characters)
- [Character Name](/rooney/oprex/wiki/Reference-Manual#62-character-name)
- [Includes](/rooney/oprex/wiki/Reference-Manual#63-includes)
- [Unicode Properties](/rooney/oprex/wiki/Reference-Manual#64-unicode-properties) 
- [Character Range](/rooney/oprex/wiki/Reference-Manual#65-character-range)
- [Character-Class Operation](/rooney/oprex/wiki/Reference-Manual#66-character-class-operation)
  - [Intersection](/rooney/oprex/wiki/Reference-Manual#661-intersection-and): `and`
  - [Subtraction](/rooney/oprex/wiki/Reference-Manual#662-subtraction-not): `not`
  - [Negation](/rooney/oprex/wiki/Reference-Manual#673-negation-not): `not:`

#### [Character-Class Negation](/rooney/oprex/wiki/Reference-Manual#7-character-class-negation)
- [`non-`](/rooney/oprex/wiki/Reference-Manual#non-)
- [`not:`](/rooney/oprex/wiki/Reference-Manual#not)

#### [Lookup Chain](/rooney/oprex/wiki/Reference-Manual#8-lookup-chain)
- [Syntax](/rooney/oprex/wiki/Reference-Manual#8-lookup-chain)
- [Achors](/rooney/oprex/wiki/Reference-Manual#81-sugar-for-achors)
- [Backreference](/rooney/oprex/wiki/Reference-Manual#82-backreference)
- [Match-Until](/rooney/oprex/wiki/Reference-Manual#83-the-match-until-operator)
  - [Auto-Optimization](/rooney/oprex/wiki/Reference-Manual#84-match-until-automatic-optimization)
  - [Lazy Dot Star](/rooney/oprex/wiki/Reference-Manual#85-non-optimized-match-until)
  - [Multiline Dot Star](/rooney/oprex/wiki/Reference-Manual#86-multiline-match-until)

#### [Alternation](/rooney/oprex/wiki/Reference-Manual#9-alternation-block)
- [Backtrackable](/rooney/oprex/wiki/Reference-Manual#91-backtrackable-alternation)
- [Atomic](/rooney/oprex/wiki/Reference-Manual#92-atomic-alternation)
- [Conditional](/rooney/oprex/wiki/Reference-Manual#93-conditional-expression)
  - [Last Branch Must Be Unconditional](/rooney/oprex/wiki/Reference-Manual#last-branch-must-be-unconditional)
  - [`FAIL!`](/rooney/oprex/wiki/Reference-Manual#94-the-fail-command)

#### [Lookaround](/rooney/oprex/wiki/Reference-Manual#10-lookaround-block)
- [Syntax](/rooney/oprex/wiki/Reference-Manual#10-lookaround-block)
- [Examples](/rooney/oprex/wiki/Reference-Manual#101-lookaround-examples)
- [Non-Lookaround in Lookaround Block](/rooney/oprex/wiki/Reference-Manual#102-the-match-things-normally-part)
- [About `<@>`](/rooney/oprex/wiki/Reference-Manual#103-a-note-about-)

#### [Quantification/Repetition](/rooney/oprex/wiki/Reference-Manual#11-quantificationrepetition)
- [The `of` keyword](/rooney/oprex/wiki/Reference-Manual#111-the-of-keyword)
- [Quantifier](/rooney/oprex/wiki/Reference-Manual#112-quantifier)
  - [Repeat N Times](/rooney/oprex/wiki/Reference-Manual#1121-repeat-n-times-n-of): `N of`
  - [Repeat N-or-More](/rooney/oprex/wiki/Reference-Manual#1122-repeat-n-or-more-n-of): `N.. of`
  - [Repeat Min-to-Max](/rooney/oprex/wiki/Reference-Manual#1123-repeat-min-to-max-times-mn-of): `M..N of`
- [Greedy/Lazy/Possessive](/rooney/oprex/wiki/Reference-Manual#113-greedylazypossessive)
- [The `?` Operator](/rooney/oprex/wiki/Reference-Manual#114-the--operator)
- [`?` Applied to `1..`](/rooney/oprex/wiki/Reference-Manual#115--applied-to-1)

#### [Redefining `wordchar`](/rooney/oprex/wiki/Reference-Manual#12-redefining-wordchar)
