This page collects known issues and workarounds.

## Do not use output paramters with the name "result"!
Creating an ``OUTPUT`` with the name "result" does not work. These are curently filtered
out to circumvent a ~~bug~~ feature in scijava-scripting that adds an aditional
Output with that name. See also  [#78](https://github.com/knime-ip/knip-scripting/issues/78)

