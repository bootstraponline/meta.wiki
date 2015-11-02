Random notes about browser testing on Sauce Labs

-

**[Element is not clickable at point](https://code.google.com/p/selenium/issues/detail?id=2766)**

Chrome will only allow clicking on screen elements. On Sauce, this is difficult when the default screen resolution is very low. The solution is to use Windows or OS X < 10.9 and set the [screen resolution](https://docs.saucelabs.com/reference/test-configuration/#specifying-the-screen-resolution). Linux is not currently supported. Note that driver calls to resize the window larger than the default screen resolution of 1024x768 won't work unless the screen res cap is set. The screen resolution must be higher than the requested browser size.


```ruby
# ruby
driver.manage.window.resize_to 1024, 768
```

--

**Running in parallel**

- [Java](https://docs.saucelabs.com/tutorials/java/#running-tests-in-parallel)
- [Ruby](https://github.com/saucelabs/sauce_ruby/wiki/Cucumber-Parallel-Tutorial)
  - File based. [parallel_tests](https://github.com/grosser/parallel_tests)
  - Test based. [parallel_split_test](https://github.com/grosser/parallel_split_test)

--

Manually specify the version of Chrome on Sauce. Setting version to an empty string will default to version 35.

--

Set value on an input directly to avoid change event firing which happens on element.clear.
Some apps require the change event to fire so this won't work universally.

```ruby
# Code from stackoverflow
# http://stackoverflow.com/questions/25583641/set-value-of-input-instead-of-sendkeys-selenium-webdriver-nodejs
driver.execute_script("arguments[0].setAttribute('value', arguments[1])", inputField, longstring);
```

--

#### Mobile web on Sauce (selendroid via appium)

Android `screen-resolution` desired capability is locked at 1024x768. The page load timeout (`driver.manage.timeouts.page_load`) is not supported for Android. It's better to define a white list of supported browsers for the page_load timeout. `driver.manage.window.resize_to` is not supported in Selendroid.

Android emulators do not support executing JavaScript. It's not clear how to install a webdriver compliant browser (google chrome) on the Sauce emulators.
```
Selenium::WebDriver::Error::UnsupportedOperationError:
     underlying webdriver instance does not support javascript
```

Must whitelist appium specific caps or they won't be sent to Sauce.

```ruby
config.whitelist 'deviceName'
```

#### appium iOS Safari simulator notes

- `nativeWebTap` may be required to automate [video elements](https://github.com/appium/appium/issues/3246)
- `readyState` may [have some issues](https://github.com/appium/appium/issues/5140)

--

#### New resolutions

Sauce expanded the available OS X resolutions [in response to customer feedback](https://saucelabs.ideas.aha.io/ideas/SLIDEA-I-72). As of Nov 2 2015, there are [two resolutions](https://gist.github.com/bootstraponline/be4114b54395ae1c4e3b) that work on all platforms. They are 1024x768 and 1280x1024.