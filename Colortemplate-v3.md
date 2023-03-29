# Colortemplate v3: The Future of Vim Color scheme Design

…Or, at least, the future of Colortemplate :-)

**NOTE:** Colortemplate v3 is currently under development and the implementation is incomplete. To experiment with it, clone Colortemplate repository and check out the `v3` branch. Use with care: your passwords will be sucked into a black hole otherwise!

If you are brave enough, here is a few things to know:

- the new code mostly resides in `autoload/v3` (and `test/v3` for tests); old code coexists with new code, but the old code will eventually be removed;
- [vim-devel](https://github.com/lifepillar/vim-devel) is a mandatory dependency;
- to get acquainted with the new syntax, start with the sample templates in the `templates` folder.


## Vision

The goal of Colortemplate is to simplify the development of color schemes for Vim. Colortemplate v3 brings:

- an entirely new and much cleaner codebase written in pure Vim 9 script;
- a thought-out architecture (Colortemplate v2 was born out of a prototype with a messy code base);
- an updated, declarative, syntax;
- faster build times.

The first two points will hopefully attract other developers: it is my intention to make this project a community effort after v3 has reached a more or less stable release, in order to guarantee proper support over time.

The last two points will hopefully attract more users!

**Backward compatibility is not a goal:** older Vim and Neovim are not supported. The syntax, too, is not backward compatible: to use Colortemplate v3 you will have to update your templates (on the good side, unless your template is very complex the changes are fairly simple). Colortemplate v2 is stable, working and still supported: you may still use it if you want!

## Architecture

Colortemplate is essentially a transpiler: it takes the definition of a color scheme in a custom syntax and outputs a color scheme in Vim syntax. As such, its main components are:

- a parser (or “frontend”, to use trendy buzzwords), and
- a color scheme generator (or “backend“).

Typically, a parser returns a more or less abstract and hierarchical representation of the parsed text in the form of a parse tree or abstract syntax tree. **Colortemplate, instead, transforms the parsed text into a Relational database,** which can then be conveniently queried by the generator to produce the output (or by other components for other purposes, e.g., to produce color statistics). This is the database schema (implemented in `autoload/v3/colorscheme.vim`):

![Colortemplate-Data-Model](https://user-images.githubusercontent.com/1193314/224555096-06126acf-cc60-42a5-a699-62882653f67d.png)

But don't worry! You don't need to install PostgreSQL, or even SQLite! The database is a simple Vim 9 script, in-memory, data structure, and the query language is just a Vim 9 script implementation of Relational Algebra.

This architecture has two main advantages: first, it makes it much simpler to reason about the code and to enforce integrity constraints. Second, it is easy to extend. For example, you may write your own generator with a few queries.

Both the parser and the Relational engine are generic components: for that reason, those have been implemented as generic libraries, external to Colortemplate. They reside in the [vim-devel](https://github.com/lifepillar/vim-devel) repository, which is therefore a dependency of Colortemplate v3.

## Differences from Colortemplate v2

The v3 syntax differs from v2 in the following aspects:

- the main difference is that highlight group definitions have a new, declarative, syntax (kudos to @romainl for the original idea!). A mandatory default definition may be followed by zero or more overriding definitions for specific variants and/or based on the value of a *discriminator* variable. For instance:

  ```
  Normal                white black
    /256/8+transp_bg 1  white none

  Title                 red   black
  Title/256             red   black  underline
  ```

defines `Normal` as white on black by default, but in 256-color and 8-color terminals the background is set to `NONE` if the `transp_bg` discriminator is equal to `1`. `Title` is red on black by default, but is also underlined in 256-color terminals. There is some more information in the help file, although the documentation is not fully up to date yet.
- The order of the highlight group declarations does not matter, except that a default definition must be provided before an overriding definition. Space does not matter either (with the exception mentioned below). For instance, the following is equivalent to the snippet above:

  ```
  Title         red    black
  Normal        white  black  /256 +transp_bg 1  white  none
  Title/256     red    black  underline
  Normal/8
    +transp_bg  white  none
  ```
- Space generally does not matter, except that **each highlight group's name must appear at the start of a line**.
- Special colors *must* be defined before attributes, e.g. this is valid:

  ```
  SpellBad  red white s=red bold,underline
  ```
  
  but this is not:

  ```
  SpellBad  red white bold,underline s=red
  ```

- The new syntax makes `term=` and `gui=` obsolete, so they do not exist in v3.
- Similarly, the `Variant` directive has been dropped.
- To define discriminators, a new `#const` keyword has been added, with a syntax that resembles Vim 9 constant assignment: see Colortemplate's help file for details.
- Italic is not dealt with automatically any more, but the same behaviour as in v2 wrt italics detection can be implemented by the user with a discriminator and some overrides. I think that, despite making a template slightly more verbose, explicit definitions are clearer. Besides, users may define the detection method as they like.
- The following keywords have been removed: `#if`, `#else`, `#endif`, `#let`, `#unlet`, `#call`.
- The `Background` directive works as before, but it only accepts `dark` and `light` as valid values; `any` is not valid any more. If there is code common to the dark and light backgrounds, you may put it in a separate file and use `Include` to include it once for each background.
- It is now mandatory to explicitly specify which variants are supported. For that, there is a new directive called `Variants` (with the final `s`). The supported variants must be defined before any color or highlight group definition.
- Some metadata directive now can appear multiple times: `Author`, `Maintainer`, `Description`, `URL`. This allows you to easily define more than one author,  maintainer, URL, and provide longer descriptions. `Website` has been removed, as multiple `URL`s can be used.
- `Term colors` is used only once, and its value must consists of exactly 16 color names. The value may span multiple lines.
- Verbatim blocks are concatenated and put *at the start of the color scheme.* So, a simpler semantics. Verbatim blocks may be used to define some preamble (for example, a function used for the definition of a discriminator). The new declarative syntax for highlight groups combined with discriminators is likely sufficient to cover all the other uses that a `verbatim` block had in v2 templates.
- `documentation`/`enddocumentation` has been renamed `helpfile`/`endhelpfile`.

Some other relatively minor features will probably be dropped: `reset`/`endreset` blocks, RGB values, and other minor things.

As for the color scheme generation, my idea is to provide a few alternatives. For now, there is a backend that generates a color scheme in Vim 9 script format. But, as mentioned above, writing new generators is relatively easy and, eventually, it should become possible to easily “plug” the desired generator.

So, stay tuned!