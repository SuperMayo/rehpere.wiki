Except from the [[biliography|bibliography]], the databases are all in [YAML](https://en.wikipedia.org/wiki/YAML) format. YAML is a *data serialization language*, which just means that YAML is a language aimed to store data and to be *human readable* in text files.

# Introduction

When you think about data, you are probably thinking about a kind of spreadsheet with columns as variables and rows as observations. YAML is **not** like this.

Here is an example. You have a database with members and some infos on theme, like their age and their origin. A standard database would look like this:

| Name | Origin | Hero |
|------|--------|------|
| Ford | Betelgeuse | |
| Zaphod | Betelgeuse | |
| Arthur | Earth | True |
| Trillian | Earth | |

In YAML you would write:
```YAML
- name: Ford
  origin: Betelgeuse
- name: Zaphod
  origin: Betelgeuse
- name: Arthur
  origin: Earth
  hero: True
- name: Trillian
  origin: Earth
```

# Syntax

Each new element of a list is indexed by a hyphen `-` (*don't forget to leave space between the hyphen `-` and the data*):
```YAML
- Mercury
- Venus
- Earth
- Mars
```

You can add `key: pair` values by adding semicolumn:
```YAML
- name: Mercury
- name: Venus
- name: Earth
- name: Mars
```

If you want to add extra properties, just go to newline and **keep the same indentation with spaces (no tabs)**:
```YAML
- name: Mercury
  hasLife: False
- name: Venus
  hasLife: False
- name: Earth
  hasLife: True
- name: Mars
  hasLife: False
```

You can already have some complex structure:
```YAML
- name: Mercury
  hasLife: False
  symbol: "☿"
- name: Venus
  hasLife: False
  symbol: "♀"
- name: Earth
  hasLife: True
  symbol: "⊕"
  continents:
    - Asia
    - Africa
    - North America
    - South America
    - Antarctica
    - Europe
    - Australia
  nickname:
    - fr: "La planète bleue"
    - en: The big blue
- name: Mars
  hasLife: False
  symbol: "♂"
  color: red
```
> Look that when using special characters you should write it between quotation marks.


If you want to write text on multiple lines you have 2 choices:
```YAML
multiline: |
  I am a poet
  Who wants to keep
  All the line breaks
  When this text will be rendered
  Therefore I use "|"
  To preserve the newlines

oneline: >
  This is a very long text and I want to write it on
  multiple lines in my yaml file but
  I want it to be rendered as a single paragraph.
  When using ">" all
  the newlines are folded together.

```

Ok, you know all the basics. Just remember that **all the structure depends on the indentation** (*ie* the amount of space at the beginning of the line). If you screw the indentation you could **break everything**.