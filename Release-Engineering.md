# Release Engineering

## Versioning Policy

### since release of 2.1.0(includes 2.1.0)

 Format: X.Y.Z
 X: major version; increased when incompatible change which can’t be released in MINOR
 Y: minor version;  increased every christmas, may be API incompatible (always ABI incompatible)
 Z: teeny; security or bug fix which maintains API compatibility

### before 2.1.0
 Format: X.Y.ZpP
 X: major version; may increment in the future
 Y: minor version; incremented with large improvement
 Z: teeny; incremented with each release
 P: patch level; incremented with each patch for the release

### Glossary

* preview: It is alpha or beta release. Feedback is welcome, it can be reflect to the final release.
* rc: Release Candidate; The feature of the final release is already frozen (feature freeze).
  Bug reports are still welcome.
  Feedback for newly added feature is also welcome.
* RTM: Release to Manufacture; p0 (patch level 0); GM (Golden Master); the final release.

## Active branch

* Information on the official website: <https://github.com/ruby/www.ruby-lang.org/blob/master/_data/branches.yml>

### master

* Status: developing
* release manager: naruse
* ABI Version: 3.2.0
* [Release Engineering 3.2](Release-Engineering-3.2)

### ruby\_3\_1

* Status: maintained
* release manager: nagachika
* ABI Version: 3.1.0
* [Release Engineering 3.1](Release-Engineering-3.1)

### ruby\_3\_0

* Status: maintained
* release manager: usa
* ABI Version: 3.0.0
* [Release Engineering 3.0](Release-Engineering-3.0)
* Normal maintenance: will finish on 2023-03-31


### ruby\_2\_7

* Status: maintained (security only)
* release manager: usa
* ABI Version: 2.7.0
* [Release Engineering 2.7](Release-Engineering-2.7)
* Normal maintenance: finished on 2022-03-31
* Security maintenance: will finish on 2023-03-31

### ruby\_2\_6

* Status: EOL
* release manager: usa
* ABI Version: 2.6.0
* [Release Engineering 2.6](Release-Engineering-2.6)
* Normal maintenance: finished on 2021-03-31
* Security maintenance: finished on 2022-03-31

### ruby\_2\_5

* Status: EOL
* release manager: usa
* ABI Version: 2.5.0
* [Release Engineering 2.5](Release-Engineering-2.5)
* 2017-12-25: 2.5.0 released
* Normal maintenance: finished on 2020-03-31
* Security maintenance: finished on 2021-03-31

### ruby\_2\_4

* Status: EOL
* release manager: usa
* ABI Version: 2.4.0
* [Release Engineering 2.4](Release-Engineering-2.4)
* 2016-12-24: 2.4.0 released
* Normal maintenance: finished on 2019-03-31
* Security maintenance: finished on 2020-03-31

### ruby\_2\_3

* Status: [EOL](https://www.ruby-lang.org/en/news/2019/03/31/support-of-ruby-2-3-has-ended/)
* release manager: usa
* ABI Version: 2.3.0
* [Release Engineering 2.3](Release-Engineering-2.3)
* 2015-12-25: 2.3.0 released
* Normal maintenance: finished on 2018-03-31
* Security maintenance: finished on 2019-03-31

### ruby\_2\_2

* Status: [EOL](https://www.ruby-lang.org/en/news/2018/03/28/ruby-2-2-10-released/)
* ABI Version: 2.2.0
* 2014-12-25: 2.2.0 released
* Normal maintenance: finished on 2017-03-31
* Security maintenance: finished on 2018-03-31
* [Release Engineering 2.2](Release-Engineering-2.2)

### ruby\_2\_1

* Status: [EOL](https://www.ruby-lang.org/en/news/2017/04/01/support-of-ruby-2-1-has-ended/)
* ABI Version: 2.1.0
* 2013-12-26: 2.1.0 released
* Normal maintenance: finished on 2016-03-30
* Security maintenance: finished on 2017-03-31
* [Release Engineering 2.1](Release-Engineering-2.1)

### ruby\_2\_0_0

* Status: [EOL](https://www.ruby-lang.org/en/news/2016/02/24/support-plan-of-ruby-2-0-0-and-2-1/)
* ABI Version: 2.0.0
* 2013-02-24: 2.0.0-p0 released
* Normal maintenance: finished on 2015-02-24
* Security maintenance: finished on 2016-02-24
* [[ruby-master:20SupportedPlatforms|Supported Platforms]]

see also [[ruby-master:Main|version dependent topics]].

### The old stable series of Ruby.

* [[ruby-master:SupportedPlatforms|Supported Platforms]]
* [[ruby-master:SupportedPlatformsJa|Supported Platforms]] \(日本語)

see also [[ruby-master:Main|version dependent topics]].

### ruby\_1\_9_3

* Status: [EOL](https://www.ruby-lang.org/en/news/2015/02/23/support-for-ruby-1-9-3-has-ended/)
* Maintainer: usa
* ABI Version: 1.9.1
* Normal maintenance: finished on 2014-02-23
* Security maintenance: finished on 2015-02-23

### ruby\_1\_9_2

* Status: [EOL](https://twitter.com/ayumin/status/340699195134595072/photo/1)
* Maintainer: hone
* ABI Version: 1.9.1
* Normal maintenance: finished on June 2012
* Security fixes: finished on 2013-06-01
* Extended maintenance: finished on 2014-06-30

### The very old stable series of Ruby.

* [[Ruby 1.8:ReleasePlan|Release Plan]] and [[Ruby 1.8:BranchPolicy|Branch Policy]]
* [[Ruby 1.8:ReleasePlanJa|Release Plan]] and [[Ruby 1.8:BranchPolicyJa|Branch Policy]] \(日本語)

see also [[ruby-18:Main|version dependent topics]].

### ruby\_1\_8_7

* Status: [EOL](https://www.ruby-lang.org/en/news/2013/06/30/we-retire-1-8-7/)
* Maintainer: hone
* ABI Version: 1.8
* Extended maintenance: finished on 2014-06-30

## Obsoleted branch

### ruby\_1\_9_1

* Status: [EOL](http://blade.nagaokaut.ac.jp/cgi-bin/scat.rb/ruby/ruby-core/40523)
* ABI Version: 1.9.1

### ruby\_1\_8

* Status: EOL
* ABI Version: 1.8

### ruby\_1\_8_6

* Status: [EOL](http://www.engineyard.com/blog/2011/engine-yards-plans-for-ruby-1-8-6/)
* ABI Version: 1.8

### ruby\_1\_8_5

* Status: [EOL](http://blade.nagaokaut.ac.jp/cgi-bin/scat.rb/ruby/ruby-talk/305727)
* ABI Version: 1.8

## History

[The History of Ruby](https://gist.github.com/3038095)

## Discussion

* The latest (unofficial) release plan discussion (2012/06/01) memo: https://twitter.com/mrkn/status/220044401433513984/photo/1/large  It's only discussion.  Not decided.
