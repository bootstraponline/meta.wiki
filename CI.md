### Travis CI

- **Positive**
 - [Hosted service (travis-ci.org)](travis-ci.org)
 - Configuration via YAML file
 - Simple UI
 - [JDK 7 support](https://github.com/travis-ci/travis-cookbooks/issues/35)
 - [Open source](https://github.com/travis-ci/travis-ci)
 - Root access (passwordless sudo)

- **Negative**
 - Difficult local server setup
 - Chrome is not preinstalled
 - Unable to cancel builds

- **Notes**
 - Ubuntu operating system

---

### Jenkins & CloudBees

- **Positive**
 - [Hosted service (cloudbees buildhive)](http://blog.cloudbees.com/2012/05/buildhive-build-github-projects-in.html)
 - Easy local server setup
 - JDK 7 support
 - [Open source](https://github.com/jenkinsci/jenkins)
 - Chrome preinstalled
 - Easy to cancel builds

- **Negative**
  - Config via webpage
  - Complicated UI
  - No root (CloudBees)

- **Notes**
 - Fedora operating system
      - Updating from Fedora 13 to 17 on 2012/11/20
 - Runs Sonatype Nexus Maven Repository mirror and will not always be up to date on Maven artifacts causing build failures.

**CloudBees Links**

* [GitHub Commit Hooks](http://wiki.cloudbees.com/bin/view/DEV/GitHub+Commit+Hooks+HOWTO)
* [Ruby & Bundler](http://wiki.cloudbees.com/bin/view/DEV/Ruby+Builds)