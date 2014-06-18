It seems no-one has used tidal in any other editor apart from emacs so far, for some reason, but it shouldn't be hard..

### how to use tidal from ghci directly (without emacs)

    ghci -XOverloadedStrings
    :m Sound.Tidal.Context
    d1 <- dirtStream
    d1 $ sound "bd sn sn sn"

### how to use tidal in emacs using a cabal sandbox and `cabal repl`

Install tidal

    cd ~/projects/tidal
    cabal sandbox init
    cabal install tidal

In `~/.emacs` 

    (add-to-list 'load-path "~/projects/tidal")
    (require 'tidal)
    (setq tidal-interpreter "cabal")
    (setq tidal-interpreter-arguments (list "repl"))

The ghci options now have to be put into `.ghci`

    :set -XOverloadedStrings
