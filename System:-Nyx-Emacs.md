* Version: GNU Emacs 28.2

# Eglot
<pre>
apt install eglot elpa-eglot clangd bear
</pre>

### ~/.emacs
<pre>
(require 'eglot)
(add-to-list 'eglot-server-programs '((c++-mode c-mode) "clangd"))
(add-hook 'c-mode-hook 'eglot-ensure)
(add-hook 'c++-mode-hook 'eglot-ensure)
</pre>

### Key bindings
* M-, : xref-find-definitions
