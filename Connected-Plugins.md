# Related Tools

This page contains Vim plugins and external tools that can be used with Vimwiki.
These lists are incomplete so please _help update them_ if you know of something
that is missing!

## Vim Plugins

- [calendar-vim](https://github.com/mattn/calendar-vim)
    - Select a date to open a diary page.
- [taskwiki](https://github.com/tbabej/taskwiki)
    - Integration with [taskwarrior](https://taskwarrior.org/) for task
      management. This only supports the default syntax.
- [Tagbar](https://github.com/majutsushi/tagbar)
    - Creates a sidebar to view generated tags. For Vimwiki this can be
      used to display links to headers.
    - For this to work an [additional script](https://raw.githubusercontent.com/vimwiki/utils/master/vwtags.py)
      is needed which is available in the [utility repository](https://github.com/vimwiki/utils).
      Additional instructions are in the comments of the script.
    - If using Markdown syntax `#` symbols used within code blocks are
      recognized as a header i.e. in a shell script snippet. An alternative
      version that works for Markdown can be found
      [here](https://raw.githubusercontent.com/jszakmeister/markdown2ctags/master/markdown2ctags.py).
- [vimwiki-tasks](https://github.com/teranex/vimwiki-tasks)
    - Another integration with [taskwarrior](https://taskwarrior.org/). This
      plugin does not seem to be maintained any longer.

## External Tools

- [customwiki2html.sh](https://github.com/vimwiki/vimwiki/blob/master/autoload/vimwiki/customwiki2html.sh)
    - Script available in the official repository to convert Markdown to HTML.
    - See the comments for more information and usage instructions.
- [Pandoc](https://pandoc.org/MANUAL.html)
    - Convert Vimwiki to various other formats such as HTML, PDF, etc.
- [vimwiki_markdown](https://github.com/patrickdavey/vimwiki_markdown)
    - A Ruby gem to convert vimwiki Markdown files to HTML. Still being actively
    developed.
- [vimwiki_markdown Python](https://github.com/WnP/vimwiki_markdown)
    - A Python script to convert Markdown files to HTML.
    - Also see [Issue #578](https://github.com/vimwiki/vimwiki/issues/578)
- [vimwiki-skel](https://github.com/sstallion/vimwiki-skel)
    - Uses [MDWiki](https://dynalon.github.io/mdwiki/#!index.md) to convert
    Markdown files to HTML.
- [wiki2html.sh Gist](https://gist.github.com/maikeldotuk/54a91c21ed9623705fdce7bab2989742)
    - Uses Pandoc to convert Markdown files to HTML.
- [vimwiki2org](https://github.com/fasheng/vimwiki2org)
    - Convert vimwiki to [Emacs orgmode](https://orgmode.org/). Has not been
    updated in 6 years.
- [vwweb](https://github.com/ycpei/vwweb)
    - Python script to generate a website from Vimwiki files.
- [vimwiki-todo-jabberbot](https://box.matto.nl/vimwikijabberbot.html)
    - Todo management using Jabberbot. The linked GitHub repository seems to
    have been removed.
- [vimwiki-tools](https://github.com/zweifisch/vimwiki-tools)
    - Python tool to generate an index and convert wiki files to Markdown
    format. This has not been updated in 6 years.
