# Colortemplate v3: The Future of Vim Color scheme Design

…Or, at least, the future of Colortemplate :-)

**NOTE:** Colortemplate v3 is currently under development and the implementation is incomplete. To experiment with it, clone Colortemplate repository and check out the `v3` branch. Use with care: your passwords may be deleted otherwise!

## Vision

The goal of Colortemplate is to simplify the development of color schemes for Vim. Colortemplate v3 brings:

- an entirely new and much cleaner codebase written in pure Vim 9 script;
- a thought-out architecture (Colortemplate v2 was born out of a prototype with a messy code base);
- an updated, declarative, syntax;
- faster build times.

The first two points will hopefully attract other developers: it is my intention to make this project a community effort after v3 has reached a more or less stable release, in order to guarantee proper support over time.

The last two points will hopefully attract more users!

**Backward compatibility is not a goal:** older Vim and Neovim are not supported. Colortemplate v2 is stable and working, you may still use that if necessary.

## Architecture

Colortemplate is essentially a transpiler: it takes the definition of a color scheme in a custom syntax and outputs a color scheme in Vim syntax. As such, its main components are:

- a parser (or “frontend”, to use trendy buzzwords), and
- a color scheme generator (or “backend“).

Typically, a parser returns a more or less abstract and hierarchical representation of the parsed text in the form of a parse tree or abstract syntax tree. *Colortemplate, instead, transforms the parsed text into a Relational database,* which can then be conveniently queried by the generator to produce the output. This is the database schema:

![Colortemplate-Data-Model](https://user-images.githubusercontent.com/1193314/224555096-06126acf-cc60-42a5-a699-62882653f67d.png)

But don't worry! You don't need to install PostgreSQL, or even SQLite! The database is in-memory data structure, and the query language is just a Vim 9 script implementation of Relational Algebra.

This architecture has two main advantages: first, it makes it much simpler to reason about the code and to enforce integrity constraints. Second, it is easy to extend. For example, you may write your own generator with a few queries.

Both the parser and the Relational engine are generic components: for that reason, that have been implemented as generic libraries, external to Colortemplate. They reside in the [vim-devel](https://github.com/lifepillar/vim-devel) repository, which is therefore a dependency of Colortemplate v3.

## Differences from Colortemplate v2

