git diff --color-words 06dccd07959a2117a19b4b14df8466d2d645bbc3 675609c2cdb73c8eac0dbe6c2b239150282960a3 > compare.diff

cat compare.diff | ./ansi2html.sh > compare.html

[ansi2html](https://raw.github.com/pixelb/scripts/master/scripts/ansi2html.sh)
[license is an open issue](https://github.com/pixelb/scripts/issues/7)
