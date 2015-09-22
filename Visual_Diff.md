- [SeConf 2015 presentation on visual testing](https://www.youtube.com/watch?v=CHUuLdkFfm0)

- [VisualReview](https://github.com/xebia/VisualReview) integrates with protractor. [conf talk](https://www.youtube.com/watch?v=myhaGaAtrL8). simple [Java pixel comparison](https://github.com/xebia/VisualReview/blob/master/src/main/java/com/xebia/visualreview/PixelComparator.java)
- [gatling](https://github.com/gabrielrotbart/gatling) ?? another abandonware yet interesting approach to visual testing
- [dpxdt](https://github.com/bslatkin/dpxdt) is actively maintained, deploys to app engine.
- ImageMagick is used to [compare the images](https://github.com/bslatkin/dpxdt/blob/9c1b8d49d595950bb2d5a7509a538d49d2360357/dpxdt/tools/local_pdiff.py#L204)
- http://www.idreamofuni.com/2015/05/how-shift-is-using-depicted.html

- [backstopjs](https://garris.github.io/BackstopJS/) looks cool. does dom snapshots
- [galen](http://galenframework.com/) spec language and framework for visual testing.

--

[webdrivercss](https://github.com/webdriverio/webdrivercss) node.js based. uses GraphicsMagick for comparison. advanced features such as defining specific areas to include or exclude. integrates with applitools. used by http://webdriver.io/ selenium bindings for node.js

--

[PhantomCSS](https://github.com/Huddle/PhantomCSS) node.js based, relies on custom javascript based [resemble.js](https://github.com/Huddle/Resemble.js) for image comparison
 
--

[gemini](https://github.com/gemini-testing/gemini) node.js based, relies on custom javascript based [looks-same](https://github.com/gemini-testing/looks-same/blob/13f016110c110a964afe3dfc7397d636e2a33459/index.js) image diff. used by yandex. 

--

[csscritic](https://github.com/cburgmer/csscritic) node.js based uses javascript based [imagediff](https://www.npmjs.com/package/imagediff) for comparison

--

- [wraith](https://github.com/BBC-News/wraith) uses [ImageMagick compare](https://github.com/BBC-News/wraith/blob/da96f037d1f3f7dcf522d70521dfea9d1bca5b79/lib/wraith/compare_images.rb#L30)
    - not easy to setup & deploy, not well maintained (many bugs)

- [wraith-selenium](https://github.com/andrewccadman/wraith-selenium) is abandonware

- [needle](https://github.com/bfirsh/needle) based on 2009 abandonware [pdiff project.](pdiff.sourceforge.net)

- [huxley](https://github.com/facebookarchive/huxley/blob/master/huxley/images.py) is officially abandonware and used a simple python PIL based algorithm for comparison

- [visualception](https://github.com/DigitalProducts/codeception-module-visualception/blob/master/module/VisualCeption.php#L412) 100% php based, uses ImageMagick geometry comparison and the compare images function. difficult to setup.

- [FBSnapshotTestCase](https://github.com/facebook/ios-snapshot-test-case/blob/master/FBSnapshotTestCase/UIImage%2BCompare.m#L85) actively maintained, objective c, compares images bytes. expects pixel perfect accuracy, any deviation will fail. not suitable for regular web diffing.

---

[applitools blog post of [17 frameworks for visual testing.](http://testautomation.applitools.com/post/105435804567/how-to-do-visual-testing-with-selenium)