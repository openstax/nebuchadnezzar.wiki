

## QA branch testing

`pip3 freeze | grep nebuchadnezzar` should show `nebuchadnezzar==1.4.2` or a github url like thing

We're going to change to using a development install of nebuchadnezzar.

`pip3 install -e git+https://github.com/Connexions/nebuchadnezzar.git#egg=nebuchadnezzar`

This will install the latest version of nebuchadnezzar using the `master` branch. If you'd like to test a specific branch add `@branch-name` between the `.git` and `#egg=`. For example, `git+https://github.com/Connexions/nebuchadnezzar.git@branch#egg=nebuchadnezzar`.