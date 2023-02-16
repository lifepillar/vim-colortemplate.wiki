1. How to install?

- If you're using a plugin manager, use `"lifepillar/vim-colortemplate"` as the installation slug. For example, for vim-plug users, `Plug 'lifepillar/vim-colortemplate'` inside your `.vimrc` will do the trick.

- It's simple even without a plugin manager because vim-8+ has the _package_ feature, see: [`:help package`](https://vimhelp.org/repeat.txt.html#packages) . Simply clone/download the repository and put it in `~/.vim/pack/foo/start/vim-colortemplate` (create `foo` and `foo/start` if necessary: `foo` can be replaced by any other name). To make the plugin optional instead, the directory should be `~/.vim/pack/foo/opt/vim-colortemplate`: then the plugin can be sourced when needed with `:packadd vim-colortemplate`.

2. Hey, where's the documentation?!

- See `:help colortemplate.txt`.