# Low Cortisol Changelog

[Low Cortisol Changelog] is a style guide for changelogs, made by kitty.satnic.belyah so he can keep everything 
organized, systemized and understandable.  
It embraces the guiding principles of [Keep a Changelog](https://keepachangelog.com/), improving them with moderate strictness of
[Common Changelog](https://github.com/vweevers/common-changelog/blob/main/README.md) and adding more space for variation and freedom to achieve middle ground.


## Table of Contents

<details><summary>Click to expand</summary>

- [1. Introduction](#1-introduction) 
- [2. Basic Formating](#2-basic-formating)
- [3. Categories, notices and Subcategories](#3-categories-notices-and-subcategories)
- [4. Changes, references and authors](#4-changes-references-and-authors)
- [5. Tags](#5-tags)
- [6. License](#6-license)

</details>

## 1. Introduction

### What is a changelog?

Changelog is a file that contains a curated, ordered list of notable concrete changes for each version of a project. 
Its purpose is to make it easier for users and contributors to see what changes have been made. You would like them to 
be able to understand the impact of a release.

Spending a little time on writing a changelog saves every reader twice as much time.

### Guiding principles

- Changelogs are for humans, not machines.
- Communicate the impact of changes.
- Record history of your project.
- The same types of changes should be grouped.
- Link each change to further information.
- Keep learning curve of your project smoother.
- Humans are not equal in their ability to understand certain things.

### Personal recommendations

If you publishing it on sites like curseforge, modrinth or just have any kind of README analogue, it can be nice to have
a very short chapter about 3-4 latest small/major updates.

## 2. Basic Formating
Filename must be `CHANGELOG.md`. File content must be [Markdown](https://daringfireball.net/projects/markdown/) and start with a first-level heading
and intro:

```md
# Changelog

<Project name> - later on - Project (*can be changed to, for example, Mod or anything else*)

All notable changes to Project will be documented in this file.

The format is based on [Low Cortisol Changelog 0.2.0] guideline. 

<Modifications and subcategories implementation declaration> (*if you have any, take a look at 3. Categories, notices and Subcategories*).

<Used tags> (*if you have any, take a look at 5. Tags*).

Project adheres to [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). (*if you using it*)
```
Releases must be sorted latest-first: latest release is at the top of the changelog. There must be 
an entry for every new stable release.

A release must start with second-level Markdown heading in the following format: ## [Version] - Date

The `<Version>` is a version name, number, etc. It is a good practice to follow [Semantic Versioning](https://semver.org/) but not required.
It can lead to further information but it is not required. GitHub repository, for example. Like this:
```md
[1.1.1](https://github.com/kittysatanicbelyah/random_bu-shi_go) - 05-08-2026
...
*or put link somewhere in the end:*
[1.1.1]: https://github.com/kittysatanicbelyah/random_bu-shi_go
```

The `<Date>` must be in the form  of `YYYY-MM-DD` ([ISO 8601](http://www.iso.org/iso/home/standards/iso8601.htm)). For example: 2026-06-02 i.e. 2026th June 2nd.

You can also use [Unreleased] (upcoming changes) and [Planned] / [TODO] (a general plan for changes to remind yourself and tease others)
instead of [Version] - Date. They go at the top of the changelog in order: [Planned] -> [Unreleased] -> else.

[Planned] additionaly implements [since Version] at the start of line to keep track of when did you decide to do that.

One or both [Planned] and [Unreleased] can be omitted to your willing.

<details>
<summary>Full example</summary>

```md
## [Planned]
## Fixed
- [since 1.0.0] Correct of text called upon `NullException`

## [Unreleased]
### Added
- Translate to German

## [1.0.1] - 2019-08-24
### Fixed
- Prevent segmentation fault upon `close()`

## [1.0.0] - 2019-08-23
### Added
- Add following text: `We are going down` upon `NullException`

[1.0.1]: https://github.com/owner/name/releases/tag/v1.0.1
[1.0.0]: https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

</details>

## 3. Categories, notices and Subcategories
After the first-level heading and intro, a release must have either:

1. One or more categories;
2. A special case _notice_ followed by one or more categories.

Category starts with third-level Markdown header. The category must be one of (in order):
- `Added` for new functionality.
- `Changed` for changes in existing functionality.
- `Removed` for removed functionality. In case of [Planned] it has equal power to `Deprecated`.
- `Fixed` for bug fixes.

You can use your own subcategories to group changes inside categories if you feel to as fourth-level 
Markdown header. Omitt them if they are unused or there is only 1 subcategory used per category.
Example:
```md
### Added
#### Blocks
- Add Dirt Block
#### Items
- Add Stick
#### Textures&Models
- Add Stick model

### Changed
#### Blocks
- Decreased Stone Block's durability from 6.0 to 5.5
#### Textures&Models
- Changed color scheme of Diamond ore to more blueish

### Fixed
Fix incorrect display of Stone Block
```
Be sure to declare subcategories and other changes to guideline in the beginning of `CHANGELOG.md`. You can add any
modification, alteration or additional rules, conventions etc. to guideline.
```md
The format is based on [Low Cortisol Changelog] guideline. 

Implements following modifications:
 1) All links are Rick Rolls >:]

Implements following subcategories in order: 
 1) Subcategory1 - description (`optional`)
 2) Subcategory2
```
A release might have a separate upgrade guide or blog post that is considered essential reading. For these purposes a 
_notice_ must be used. It should be short. For example:

```md
## [2.0.0] - 2020-07-23
_If you are upgrading: please see [`UPGRADING.md`](https://www.youtube.com/watch?v=dQw4w9WgXcQ)._

### Removed
- **Breaking:** remove `write()` method from public API

## [1.0.0] - 2019-08-23

_Initial release._
```
# 4. Changes, references and authors

In `CHANGELOG.md` the heading must be followed by an unnumbered Markdown list. Each item in the list should be a single 
line with following order: one **_change_** -> (one or more **_references_**) -> (zero or more **_authors_**)

It is a good practice to use imperative mood and a present-tense verbs for _**changes**_. Examples: `Add`, `Refactor`, `Bump`, `Document`, 
`Fix`, `Deprecate`. Each change must be self-describing, as if no category heading exists. Consistent usage of words is
a good practice.

Exclude maintenance _**changes**_ that are not interesting or highly insignificant. To name a few:
- Dotfile changes (`.gitignore`, `.github`, `.gitlab` and so forth)
- "Changed letter 'o' to 'u' in 'dock'";
- "Had to adapt to MoMmYdEsTrOyEr1234 coding style bruh".

Evade duplicates and bloat. Example: 

bad practice:
- bump version of A from 1 to 2
- bump version of A from 2 to 3

good practice:
- bump version of A from 1 to 3

For **_references_** you can use links to GitHub's issue tracker and pull requests, any kind of links to changed file or
detailed description of change, reason of change, whatever. Good practice to have them publically available and in form of link.

References can be omitted if it's an initial release and if it's for [Planned] change.

You can omitt **_authors_** if there is only 1 author in project or in case there is 1 major author and some much smaller
contributors.

Example: Let's say there are a main contributor or project owner kitty.satanic.belyah and a small contributor Indinyah
```md
## Change
- **Breaking:** Overhaul Enchanting Table (#28, #29) (kitty.satanic.belyah, Indinyah)
- Increase magic number from 13 to 42 (`or ...number: Old: 13; New: 42`) (satans_deco/net/satan/deco/Config.java)
- Modify behaviour of the animals - they are flying now (https://www.youtube.com/watch?v=hYoFmZLeJE0 `not a good 
practice if its not your video`) (Indinyah)
```
**Breaking:** are changes that would not allow normal work of previous versions. Usual signs are: no backside 
compatibility, has a ripple effect on dependent projects, break previously worked features. Can be omitted in [Planned]
as you might not have a full scope of understanding is change breaking or not.

The list should be sorted: breaking changes first, then everything else

## 5. Tags

Sometimes you need to remove release due to security or any other reasons, mark it as *special* one or something else.
In that case you can use tags.

By default, [Low Cortisol Changelog] Guideline implements following tag:

1) YANKED - are versions that had to be pulled because of a serious bug, security issue or doesn't follow your development 
direction. Often these versions don't even appear in changelogs. They should.

You also would like to commit a _notice_ with explanation.

Example:
```md
## [0.0.5] - 2014-12-13 [YANKED]
_Contains major bug, causing crashes (#333, #334, #335)_
```

To add your own tags implement them using following example:

```md
The format is based on [Low Cortisol Changelog 0.1.0] guideline. 
<Modifications and subcategories implementation declaration>

Implements following release tags:
1) tag1 
2) tag2
```

## 6. License

[MIT](LICENSE)
