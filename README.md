# Old-domain redirect

Serves `learnspanishwithdaniel.xyz` and sends every path to its twin on
https://espanolsimple.online, preserving path, query string and hash.

GitHub Pages cannot issue server-side 301s, so this is a client-side redirect
(meta refresh plus JS). Kept only as long as old links matter.
