Use `i686-apple-darwin11-gcc-4.2.1 ` not `i686-apple-darwin11-llvm-gcc-4.2`

```bash
$ CC=/usr/local/bin/gcc-4.2 rvm install ruby-1.9.3-p392
```

Ruby 2.0p0 currently [has problems.](http://blog.phusion.nl/2013/02/27/phusion-passenger-4-0-release-candidate-2/)

Mark library as not hidden.

`chflags nohidden ~/Library`