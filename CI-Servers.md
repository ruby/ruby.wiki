## GitHub Actions

https://github.com/ruby/ruby/actions

The main CI. It is executed for each commit and pull request, and covers the following cases. 

* Linux: x86_64, arm64, ppc64le, s390x
* MacOS: x86_64, arm64
* Windows: x86_64, arm64

The GitHub Actions x86_64 and arm64 are GitHub hosting CI provided by GitHub. The supported runner images are [here](https://github.com/actions/runner-images). The GitHub Actions ppc64le and s390x are a self hosting CI provided by [IBM/actionspz](https://github.com/IBM/actionspz) project.

The following projects use the GitHub Actions ppc64le/s390x.

* [ruby/ruby](https://github.com/ruby/ruby)
* [ruby/fiddle](https://github.com/ruby/fiddle)
* [ruby/openssl](https://github.com/ruby/openssl)  (working in progress)
* [ruby/prism](https://github.com/ruby/prism)
* [ruby/psych](https://github.com/ruby/psych)
* [ruby/zlib](https://github.com/ruby/zlib)

## Launchable CI

A test failure analysis tool triggered by pull-requests and pushes.

### How to create your account to run Launchable on your forked repository

1. Click "Sign up/ Sign in" link at the left bottom on [the Launchable organization: ruby, workspace: ruby page](https://app.launchableinc.com/organizations/ruby/workspaces/ruby/data/test-sessions).
2. Click "Sign up" link on the "Log in to Launchable" page.
3. Set your ID (email address) and password.
4. You receive an email from Launchable.
5. Set your organization as the same name with your account name on GitHub.
6. Set your workspace as the same name with the repository name such as "ruby" (for ruby/ruby), or "debug" (for ruby/debug).
7. Create your API key by clicking "Create your API key" button on the workspace setting page: <https://app.launchableinc.com/organizations/your_organization/your_workspace/ruby/settings>.
8. Copy and paste the API key into your GitHub settings - Secrets and variables - Repository secrets - Name: LAUNCHABLE_TOKEN, Scret: the API key value.

### References

* Launchable Docs: https://www.launchableinc.com/docs/
* Test Sessions: https://app.launchableinc.com/organizations/ruby/workspaces/ruby/data/test-sessions
* Unhealthy Tests: https://app.launchableinc.com/organizations/ruby/workspaces/ruby/insights/unhealthy-tests - [the document](https://www.launchableinc.com/docs/features/unhealthy-tests/)

## Ruby CI

This is a curation site of test results of [chkbuild](https://github.com/ruby/chkbuild) (Ruby's own CI program).

https://rubyci.org/

Most CI servers run on AWS, and are maintained by (mainly) @hsbt and @mame

* amd64 (x86_64)
  * "ArchLinux+clang" is maintained by @naruse
  * "macOS" series is maintained by @hsbt and @ko1
  * "WSL2" runs on Azure, and is maintained by @mame
  * "SPARC" series is supported by Fujitsu, and maintained by @mame
* arm64 (aarch64), arm32
  * "Ubuntu armv7l eabihf" is maintained by @naruse
  * "Android" runs on [GitHub Actions](https://github.com/mame/rubyci-android), and is maintained by @mame
  * "Raspbian" series is maintained by @znz
* ppc64le
  * "ppc64le" (Ubuntu) is supported by IBM and [Oregon State University (OSU) Open Source Lab (OSL) Power Development Hosting](https://osuosl.org/services/powerdev/), and maintained by @jaruga
* s390x
  * "s390x" (Ubuntu) is supported by IBM on [LinuxOne Community Cloud](https://developer.ibm.com/articles/get-started-with-ibm-linuxone/). Note the hosting is not by [Oregon State University (OSU) Open Source Lab (OSL) IBM-Z Development Hosting](https://osuosl.org/services/ibm-z/), and maintained by @jaruga
  * "s390x" (RHEL 7.1) is maintained by @ReiOdaira

You can check [How To Maintain RubyCI Servers](How-To-Maintain-RubyCI-Servers) to know how to setup the servers.

## ci.rvm.jp

This is yet another CI service to aim to produce the test result as quickly as possible, maintained by @ko1

http://ci.rvm.jp/latest
