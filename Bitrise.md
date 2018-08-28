## Android debugging

- `docker pull docker pull bitriseio/docker-android`
- `docker run -it bitriseio/docker-android /bin/bash`

## iOS code signing

- Delete local provisioning profiles `~/Library/MobileDevice/Provisioning\ Profiles`
- Remove expired/invalid provisioning profiles `https://developer.apple.com/account/ios/profile/`
- Generate IPA locally for app store/ad hoc/development. Copy `ExportOptions.plist` into `Custom export options plist content`.

## Debug Linux build issues

- `docker pull quay.io/bitriseio/android-ndk:latest`
  - `docker run -it quay.io/bitriseio/android-ndk:latest /bin/bash`
- https://hub.docker.com/r/bitriseio/android-ndk/
- https://github.com/bitrise-docker/android-ndk
- https://github.com/bitrise-docker/android


## Install `bitrise CLI`

- `brew update; brew install bitrise; brew upgrade bitrise`
- `bitrise setup --full --clean`

## Run the `workflow editor`

- `bitrise :workflow-editor`

## Create a new step

- `bitrise :step create`

## Go deps management

- `go get github.com/tools/godep`
- `godep save`

## Go environment management

[gows](https://github.com/bitrise-tools/gows) is used by bitrise to manage the go environment.

- `go get -u github.com/bitrise-tools/gows`

```
export GOPATH="$HOME/go"
export PATH="$PATH:$GOPATH/bin"
```

- `gows -version`
- `gows init`

---

## Run only on build failure


```yaml
  - slack:
        is_always_run: true
        run_if: ".IsBuildFailed"
```