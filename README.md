<div align="center">

# Otterraft

<p align="center">
  <a href="https://rubygems.org/gems/otterraft"><img src="https://img.shields.io/gem/v/otterraft?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/otterraft"><img src="https://img.shields.io/gem/dt/otterraft?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="otterraft.gemspec"><img src="https://img.shields.io/badge/Ruby-2.7%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 2.7"></a>
  <a href="https://github.com/ydah/otterraft/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/otterraft/ci.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/otterraft/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/otterraft/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/otterraft/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/otterraft/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/otterraft/issues"><img src="https://img.shields.io/github/issues/ydah/otterraft?style=flat-square&amp;label=issues" alt="Open issues"></a>
  <a href="https://www.rubydoc.info/gems/otterraft"><img src="https://img.shields.io/badge/%F0%9F%93%9ARubyDoc-documentation-informational.svg" alt="RubyDoc"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> · <a href="#usage">Usage</a> · <a href="#contributing">Contributing</a> · <a href="#license">License</a>
</p>

</div>

Simple [YAML Frontmatter](https://pandoc.org/MANUAL.html#extension-yaml_metadata_block) parser for Ruby.

## Installation

Otterraft's installation is simple:

```console
gem install otterraft
```

If you'd rather install Otterraft using `bundler`, add a line for it in your Gemfile:

```ruby
gem 'otterraft'
```

## Usage

Otterraft is a simple YAML Frontmatter parser for Ruby. It can be used to parse YAML Frontmatter from a string.

```ruby
text = <<~MARKDOWN_TEXT
---
title: Hello, World!
date: 2021-01-01 12:00 JST
tags:
- hello
- world
- ruby
---

# Hello, World!
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
- First item
- Second item
MARKDOWN_TEXT

Otterraft.parse(text)
# => { "title" => "Hello, World!", "date" => "2021-01-01 12:00 JST", "tags" => ["hello", "world", "ruby"] }
```

Otterraft can also be used to parse YAML Frontmatter from a file.
If you have a file named `hello.md` with the following content:

```markdown
---
title: How to use parse from file
date: 2024-12-31 23:59 JST
tags:
- how-to
- parse
---

# Hello, World!
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
```

You can parse the file like this:

```ruby
Otterraft.parse_file('hello.md')
# => { "title" => "How to use parse from file", "date" => "2024-12-31 23:59 JST", "tags" => ["how-to", "parse"] }
```

### Options

Otterraft supports several options to control the returned structure.

```ruby
Otterraft.parse(text, symbolize_keys: true)
# => { title: "Hello, World!", date: "2021-01-01 12:00 JST", tags: ["hello", "world", "ruby"] }

Otterraft.parse(text, format: :open_struct)
# => #<OpenStruct title="Hello, World!", date="2021-01-01 12:00 JST", tags=["hello", "world", "ruby"]>
```

Available options:

- `symbolize_keys`: Convert hash keys to symbols
- `format`: Return format (`:hash` or `:open_struct`)
- `multiple`: Parse multiple frontmatter blocks and return an array
- `strict`: When `false`, return `nil` (or `[]` for `multiple: true`) if no frontmatter is found

### Parsing With Body

You can also parse the frontmatter and retrieve the remaining body.

```ruby
result = Otterraft.parse_with_body(text)
result.frontmatter # => { "title" => "Hello, World!", ... }
result.body        # => "# Hello, World!\nLorem ipsum..."
```

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/ydah/otterraft. This project is intended to be a safe, welcoming space for collaboration, and contributors are expected to adhere to the [code of conduct](./CODE_OF_CONDUCT.md).

## License

The gem is available as open source under the terms of the [MIT License](./LICENSE.txt).

## Code of Conduct

Everyone interacting in the Otterraft project's codebases, issue trackers, chat rooms and mailing lists is expected to follow the [code of conduct](./CODE_OF_CONDUCT.md).
