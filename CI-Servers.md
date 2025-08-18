## GitHub Actions

https://github.com/ruby/ruby/actions

* Executed for each commit and pull request

## Appveyor

CI for Windows

https://ci.appveyor.com/project/ruby/ruby

* Executed for each commit and pull request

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
  * <s>"Ubuntu arm neoverse" is supported by Arm and Equinix on their [Works on Arm program](https://github.com/WorksOnArm/equinix-metal-arm64-cluster), and maintained by @jaruga</s> This server is going to be dropped by 10th August 2024. See [this ticket](https://bugs.ruby-lang.org/issues/20658) for details.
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
