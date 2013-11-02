Welcome to the Tidal wiki!

For the moment, it contains just a few notes, mostly from a programmer's standpoint.

### how to use tidal from ghci directly (without emacs)

    ghci -XOverloadedStrings
    :m Sound.Tidal.Stream Sound.Tidal.Dirt Sound.Tidal.Pattern Sound.Tidal.Strategies
    d1 <- dirtstream "d1"
    d1 $ sound "bd sn sn sn"

### how to silence a track

    d1 $ silence

### what is a Pattern?

in ghci, type `"bd sn sn sn" :: Pattern String` (the type is needed for disambiguation of the overloaded string literal) which gives

    [((0 % 1,1 % 4),"bd"),((1 % 4,1 % 2),"sn"),((1 % 2,3 % 4),"sn"),((3 % 4,1 % 1),"sn")]

this shows that during the first quarter of the period, the "bd" sample will be played, and in the following three quarters, the "sn" sample.

### there are two kinds of patterns, really

there are probably more, but most often we use `Pattern String` (e.g., `"bd sn sn sn" :: Pattern String`)
and `OscPattern` which is actually `Pattern OscMap`. For conversion, use

    sound :: Pattern String -> OscPattern

Most of the pattern transformers are generic, like 

    rev :: Pattern a -> Pattern a 

but some are specific, like 

    interlace :: OscPattern -> OscPattern -> OscPattern
