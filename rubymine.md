# Ruby Mine IDE Setup

[TOC]

## Key Mappings

| Action                         | Change to..      |
| :----------------------------- | ---------------- |
| paste                          | Ctrl + Shift + v |
| copy                           | Ctrl + Shift + c |
| Refactor->Extract->Variable... | nil              |

## Vim Support

* [ideaVim github page](https://github.com/JetBrains/ideavim)
* [All available vim commands](https://github.com/JetBrains/ideavim/blob/master/src/com/maddyhome/idea/vim/package-info.java)
* [All available actions](https://gist.github.com/zchee/9c78f91cc5ad771c1f5d) - produced by `:actionlist`
* [Mouseless Driven Development by Hadi Hariri](https://www.youtube.com/watch?v=UH6YVv9js3s)
* [.ideavimrc 1](https://github.com/danidiaz/miscellany/blob/master/windows/.ideavimrc), [.ideavimrc 2](https://github.com/junegunn/dotfiles/blob/master/ideavimrc), [.ideavimrc 3](https://github.com/beloglazov/vimrc/blob/master/.ideavimrc)

### Plugin Settings

| Shortcut | IDE Action          | Handler |
| -------- | ------------------- | ------- |
| Ctrl+r   | Redo                | Vim     |
|          |                     |         |
| Ctrl+a   | Select All          | IDE     |
| Ctrl+b   | GotoDeclaration     | IDE     |
| Ctrl+c   | Copy                | IDE     |
| Ctrl+f   | Find                | IDE     |
| Ctrl+q   | Quick Documantation | IDE     |
| Ctrl+s   | Save All            | IDE     |
| Ctrl+w   | Extend Selection    | IDE     |



## Without Vim

You can set a shortcut for record / play macros. seems to work fine.