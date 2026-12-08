# Contribution Guidelines

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project you agree to abide by its terms.

## What belongs on this list

This is a curated list, not a directory. Every entry should be something a Structured Text programmer can rely on today, and that the maintainers can recommend. A suggestion is likely to be accepted when it meets all of the following:

- **It's about Structured Text.** The resource is mainly about, or substantially useful for, writing, testing, analyzing or learning IEC 61131-3 Structured Text, including vendor dialects such as SCL.
- **It has been public for at least 30 days.** Count from its first public release, or from when it was open-sourced, whichever is later.
- **It works with real tools.** Software that generates, transforms, checks or runs ST must have been used with at least one real IEC 61131-3 environment, such as CODESYS, TwinCAT, TIA Portal or OpenPLC. Say which one in your pull request.
- **It has a track record.** It's widely used in the field, or you can show that others use it: for example, stars or forks from people other than the author, package downloads, mentions in forums or articles, or companies or projects that depend on it. A resource with little adoption may still be accepted if it fills a gap nothing else on the list covers. Say which applies in your pull request.
- **It's maintained.** Software should show activity in the past 12 months, or be complete and stable. If you find an entry that no longer works or has been abandoned, a pull request removing it is welcome.

Commercial and closed-source tools are welcome when they meet the same bar. Vendor IDEs qualify because they're the standard toolchain for their controllers; smaller commercial products need the same evidence of use as any other submission.

Submitting your own project is fine. Say that you're the author in your pull request, and expect it to be held to the same bar as everything else.

Meeting these criteria doesn't guarantee inclusion; the maintainers make the final call. If a suggestion is declined because it's too new or not yet proven, you're welcome to open a new pull request once it meets the criteria.

## Choosing a category

- **Development Platforms** - The main IDE or toolchain for a family of controllers or a PLC runtime. Tools that run on top of another platform belong in a different category, usually Extensions or Testing.
- **Testing** - Unit-testing frameworks and other tools for testing ST code.
- **Compilers & Parsers** - Compilers, parsers and static analysis tools.
- **Libraries** - Reusable function blocks and frameworks that you add to a PLC project.
- **Extensions** - Editor support (including syntax grammars), formatters, IDE add-ons and integrations with other tools.
- **DevOps** - Build automation, package management and CI for PLC projects.
- **Resources** - Learning and reference material. Put each entry in the matching subsection: Standards, Lists, Videos, Articles, Books, Courses or Community.

If nothing fits, say so in your pull request and suggest a category. New categories are welcome, but they're usually added once there are several resources that meet the criteria above to fill them. Improvements to the existing categorization, such as moving a misfiled entry, are welcome too.

## Adding to this list

Please ensure your pull request adheres to the following guidelines:

- Search previous suggestions before making a new one, as yours may be a duplicate.
- Make an individual pull request for each suggestion.
- Use [title-casing](https://capitalizemytitle.com/) (AP style) for resource names, but keep a project's own spelling of its name, such as `blark` or `vscode-st`.
- Use the following format: `[Resource Name](link) - Description`
- Keep the description to one line that says what the resource does for ST work. Start it with a capital letter, don't end it with a period, and leave out marketing language.
- Link additions should be added to the relevant category in alphabetical order.
- Check your spelling and grammar.
- Make sure your text editor is set to remove trailing whitespace.
- The pull request and commit should have a useful title.
- The pull request description should say what the resource is, which IEC 61131-3 environments it has been used with, and whether you're affiliated with it.

## Updating your PR

A lot of times, making a PR adhere to the standards above can be difficult. If the maintainers notice anything that we'd like changed, we'll ask you to edit your PR before we merge it. There's no need to open a new PR, just edit the existing one. If you're not sure how to do that, [here is a guide](https://github.com/RichardLitt/knowledge/blob/master/github/amending-a-commit-guide.md) on the different ways you can update your PR so that we can merge it.
