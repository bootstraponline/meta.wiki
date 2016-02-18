## Grant docker user root

Used only for debugging.

```
# *************************** grant docker user root ***************************
# must install sudo or will get "sudo: not found" error
# todo: remove this before publishing
USER root
RUN set -x \
    && apt-get update -qq \
    && apt-get install -y -qq --no-install-recommends sudo \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* \
    && echo 'docker:docker'|chpasswd \
    && adduser docker sudo

USER docker
RUN set -x \
    && echo "docker" | sudo -S echo "hi"
# ************************* end grant docker user root *************************
```