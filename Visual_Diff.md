- [dpxdt](https://github.com/bslatkin/dpxdt) is actively maintained, deploys to app engine.
- ImageMagick is used to [compare the images](https://github.com/bslatkin/dpxdt/blob/9c1b8d49d595950bb2d5a7509a538d49d2360357/dpxdt/tools/local_pdiff.py#L204)
- http://www.idreamofuni.com/2015/05/how-shift-is-using-depicted.html

--

- [wraith](https://github.com/BBC-News/wraith) uses [ImageMagick compare](https://github.com/BBC-News/wraith/blob/da96f037d1f3f7dcf522d70521dfea9d1bca5b79/lib/wraith/compare_images.rb#L30)
- not easy to setup & deploy, not well maintained (many bugs)

-- 

- [wraith-selenium](https://github.com/andrewccadman/wraith-selenium) is abandonwar

- [needle](https://github.com/bfirsh/needle) based on 2009 abandonware [pdiff project.](pdiff.sourceforge.net)

- [huxley](https://github.com/facebookarchive/huxley/blob/master/huxley/images.py) is officially abandonware and used a simple python PIL based algorithm for comparison

- [visualception](https://github.com/DigitalProducts/codeception-module-visualception/blob/master/module/VisualCeption.php#L412) 100% php based, uses ImageMagick geometry comparison and the compare images function. difficult to setup.

- [FBSnapshotTestCase](https://github.com/facebook/ios-snapshot-test-case/blob/master/FBSnapshotTestCase/UIImage%2BCompare.m#L85) actively maintained, objective c, compares images bytes. expects pixel perfect accuracy, any deviation will fail. not suitable for regular web diffing.