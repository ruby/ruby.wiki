[Japanese version](Developer-How-To-JA)

## Bug report

* [Redmine](https://bugs.ruby-lang.org)
  * project:ruby-master
* [Debian](http://bugs.debian.org/cgi-bin/pkgreport.cgi?src=ruby-defaults)
* [FreeBSD](http://www.freebsd.org/cgi/query-pr-summary.cgi?category=&severity=&priority=&class=&state=&sort=none&text=ruby&responsible=&multitext=&originator=&release=)
* [NetBSD](http://www.NetBSD.org/cgi-bin/query-pr-list.pl?numbers=&originator=&responsible=&state=open&state=analyzed&state=feedback&state=suspended&arrival_start=&arrival_end=&closed_start=&closed_end=&last_modified_start=&last_modified_end=&text=ruby)
* [Fedora](https://bugzilla.redhat.com/bugzilla/buglist.cgi?bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED&bug_status=MODIFIED&short_desc_type=allwordssubstr&short_desc=ruby&long_desc_type=allwordssubstr&long_desc=)
* [MacPorts](http://trac.macports.org/query?status=assigned&status=new&status=reopened&order=priority&port=~ruby&col=id&col=summary&col=port&col=status&col=owner&col=type&col=priority&col=milestone)

## Coding style

* indent
  * 4 for C
  * 2 for Ruby
* tab/space
  * Do not use TABs in ruby codes [ruby-dev:19388](http://blade.nagaokaut.ac.jp/cgi-bin/scat.rb/ruby/ruby-dev/19388)
  * Also for C code, use only spaces (don't use TAB) [Bug #14246]
* Line breaks
* Style of declaration of function
  * ANSI C style for 1.9+
* Standard
  * C99
     * But limited to features that can be built on our Travis/AppVeyor/RubyCI. See https://github.com/ruby/ruby/wiki/C99-Usage-Guidelines for details.
  * See also: https://github.com/ruby/ruby/wiki/Assumptions
* coding style for Ruby codes [ruby-dev:19388](http://blade.nagaokaut.ac.jp/cgi-bin/scat.rb/ruby/ruby-dev/19388)
  * Do not use TABs. 2 spaces.
  * RDoc should be written at last.
  * <code>camelCase</code> is deprecated for variable/method names.
  * <code>PascalStyle</code> for class/module names.
  * <code>UNDERSCORE_SEPARATED_UPPER_CASE</code> for other constants.
* naming rule [ruby-list:12517](http://blade.nagaokaut.ac.jp/cgi-bin/scat.rb/ruby/ruby-list/12517)
  * Capitalize words.
  * ABBRs should be all upper case.
* Do as others do

### For Emacs

Use misc/ruby-style.el and misc/ruby-mode.el

### For Vim

Add following to .vimrc

<pre>autocmd FileType c setlocal ts=8 sw=4 expandtab
autocmd FileType ruby setlocal nowrap tabstop=8 tw=0 sw=2 expandtab
autocmd BufRead */ruby/*.c   setlocal cinoptions=:2,=2,l1
</pre>

Or, use [mrkn/vim-cruby](https://github.com/mrkn/vim-cruby).

## How to build

### Prerequisite

* C compiler
* autoconf (2.67 or later, without VC++ environment)
* bison (3.0 or later)
* (gperf - for generating lex.c)
* ruby  - Ruby 2.3+ is prerequisite in order to build Ruby from the repository.

Note that on cross compiling BASERUBY should be the same version of the building ruby. Even if BASERUBY is the same version but can't build because of platform dependency, it is a bug and please report it.

If you use Debian, you can do this to install all necessary dependencies:

<pre>aptitude build-dep ruby1.9.1</pre>

Otherwise you should also install:

* GNU MP (gmp)
* OpenSSL
* readline/editline(libedit)
* zlib
* libffi
* libyaml
* libexecinfo (FreeBSD)

### Procuring machines

<dl>
<dt>[Linux on pa-risc](http://www.parisc-linux.org/cluster.html)</dt>
<dd>see [ruby-dev:36732](http://blade.nagaokaut.ac.jp/cgi-bin/scat.rb/ruby/ruby-dev/36732)</dd></dl>

* Ask Debian Project whether we can borrow a machine to run and test ruby as above.

### UNIX compatible systems

~~~
$ git clone https://github.com/ruby/ruby /path/to/source/directory
$ cd /path/to/source/directory
$ autoconf
$ cd /path/to/build/directory
$ /path/to/source/directory/configure
$ make
~~~

If you are a Ruby committer, Please use the canonical repository instead of the GitHub repository.

~~~
$ git clone git@git.ruby-lang.org:ruby.git /path/to/source/directory
~~~

and you can see entirely history before svn with the following commands

```
$ git fetch origin --tags
$ git replace --graft v1_0_r2 v1_0_971225
```

You can see @nagachika's note by `git log` with the following commands

```
git remote add ruby-trunk-changes https://github.com/nagachika/ruby.git
git fetch ruby-trunk-changes refs/notes/commits:refs/notes/ruby-trunk-changes
```

note is available with:

```
git log --show-notes=ruby-trunk-changes
```

or add the following configuration into your git-config.

```
[notes]
    displayRef = *
```

### mswin systems (VC)

~~~
> git clone https://github.com/ruby/ruby drv:\path\to\source\directory
> cd drv:\path\to\build\directory
> drv:\path\to\source\directory\win32\configure
> nmake
~~~

### build directory

Of course you can specify paths in relative form.

## Make targets

### TERMINOLOGY: various ruby interpreters

Some different versions of ruby processor are used in build process.

* BASERUBY
  * Uses <kbd>ruby</kbd> command which is installed in your system.
  * Its version may be different from one of Ruby being built.
  * Current Ruby requires BASERUBY to be Ruby 1.9+.

* MINIRUBY
  * Uses <kbd>miniruby</kbd>
  * <kbd>miniruby</kbd> will be built in build process.
  * You can pass arguments to <kbd>miniruby</kbd> via variable <code>MINIRUBYOPT</code>.

    ~~~
    % make loadpath
    ./miniruby -I../../lib -I.ext/common -I./- -r../../ext/purelib.rb -e 'p $:'
    ["/Users/yugui/src/ruby/mri/lib", "/Users/yugui/src/ruby/mri/tmp/array/.ext/common", "."]
    % make loadpath MINIRUBYOPT=-v
    ./miniruby -I../../lib -I.ext/common -I./- -r../../ext/purelib.rb -v -e 'p $:'
    ruby 1.9.0 (2008-10-09 revision 0) [i386-darwin9.5.0]
    ["/Users/yugui/src/ruby/mri/lib", "/Users/yugui/src/ruby/mri/tmp/array/.ext/common", "."]
    ~~~

* RUNRUBY
  * Uses the ruby just built. Mainly we uses it for tests or benchmarks.
  * It will be spawned by <kbd>$(srcdir)/runruby.rb</kbd>.
  * You can pass arguments to <kbd>runruby.rb</kbd> via variable <code>RUNRUBYOPT</code>.
    
    ~~~
    % make test-all RUNRUBYOPT=--debugger
    ~~~

    This executes test-all using Ruby under gdb's control.

### Build

Building interpreters

<dl>
<dt>all</dt>
<dd>(default) builds ruby</dd>
<dt>golf</dt>
<dd>builds goruby</dd>
<dt>miniruby</dt>
<dd>builds miniruby, which is the minimal interpreter, does not contain extension libraries/encoding classes.</dd></dl>

Components

<dl>
<dt>prereq</dt>
<dd>executes srcs, incs, and preludes.</dd>
<dt>srcs</dt>
<dd>generates some C source codes from definition files.</dd>
<dt>preludes</dt>
<dd>generates C source codes from <kbd>*prelude.rb</kbd>.</dd>
<dt>incs</dt>
<dd>generates some C source fragments and headers, which are in short something <code>#include</code>d.Mainly it means YARV and transcode.

<dl>
<dt>incs-enc</dt>
<dd>generates translators from codepoint mapping tables.</dd></dl></dd>
<dt>encs</dt>
<dd>builds encoding classes.</dd>
<dt>exts</dt>
<dd>builds extension libraries.</dd></dl>

Documents

<dl>
<dt>rdoc</dt>
<dd>processing rdocs and generates documents</dd></dl>

### Installation

<dl>
<dt>install</dt>
<dd>installs the ruby you built.</dd>
<dt>install-nodoc</dt>
<dd>ditto, but not documents.</dd>
<dt>install-ext</dt>
<dd>installs only extension libraries.</dd>
<dt>install-lib</dt>
<dd>installs only libraries.</dd>
<dt>install-doc</dt>
<dd>installs only documents.</dd>
<dt>install-man</dt>
<dd>installs only manual pages.</dd></dl>

### Clean

<dl>
<dt>clean</dt>
<dd>deletes some outputs, mainly object files. Generated source codes still remain.

<dl>
<dt>clean-local</dt>
<dd>cleans only ruby and miniruby.</dd>
<dt>clean-ext</dt>
<dd>cleans only extension libraries.</dd>
<dt>clean-enc</dt>
<dd>cleans only encoding classes and transcode related matters.</dd>
<dt>clean-golf</dt>
<dd>cleans only goruby related matters.</dd></dl></dd>
<dt>distclean</dt>
<dd>In addition to clean, deletes outputs of the configure script, automatically generated source codes which depend on the configure script, and Makefile.

<dl>
<dt>distclean-local</dt>
<dt>distclean-ext</dt>
<dt>distclean-enc</dt>
<dt>distclean-golf</dt></dl></dd>
<dt>realclean</dt>
<dd>In addition to distclean, deletes all of automatically generated source codes.

<dl>
<dt>realclean-local</dt>
<dt>realclean-ext</dt>
<dt>realclean-enc</dt>
<dt>realclean-golf</dt></dl></dd></dl>

Making clean, distclean or realclean under an extension build directory, files related to the extension library will be cleaned.

### Test

<dl>
<dt>test</dt>
<dd>executes test scripts.

<dl>
<dt>btest-ruby</dt>
<dd>see bellow.</dd>
<dt>test-sample</dt>
<dd>executes and checks <kbd>sample/*.rb</kbd> with MINIRUBY</dd>
<dt>test-knownbug</dt>
<dd>executes <kbd>KNOWNBUGS.rb</kbd> with MINIRUBY</dd></dl></dd>
<dt>test-all</dt>
<dd>tests more with RUNRUBY.

* all tests should work without <kbd>make install</kbd>'ing before.
  * But some tests might need <kbd>make install</kbd> in practice.
* you can use -j for parallel test-all, see also test/lib/test/unit.rb
* You can pass arguments to <kbd>test/runner.rb</kbd> via variable <code>TESTS</code>.    e.g. You can get detail of test progress as
  <pre>% make test-all TESTS=-v</pre>
  And you can test a test case you want as
  <pre>% make test-all TESTS=test_foo</pre></dd>
<dt>check</dt>
<dd>executes both of test and test-all.</dd>
<dt>btest</dt>
<dd>executes the lightweight tests by MINIRUBY. This is useful when the unittest library does not work correctly.

You can pas arguments to <kbd>bootstraptest/runner.rb</kbd> via variable <code>OPTS</code>.</dd>
<dt>btest-ruby</dt>
<dd>executes btest by ruby.</dd></dl>

### Analysys, trial and error.

<dl>
<dt>run</dt>
<dd>executes <kbd>$(srcdir)/test.rb</kbd> by MINIRUBY. You can specify another script as <kbd>TESTRUN_SCRIPT=path/to/script.rb</kbd>.</dd>
<dt>runruby</dt>
<dd>executes <kbd>$(srcdir)/test.rb</kbd> by RUNRUBY. You can specify another script as <kbd>TESTRUN_SCRIPT=path/to/script.rb</kbd>.</dd>
<dt>gdb</dt>
<dd>executes <kbd>$(srcdir)/test.rb</kbd> by <kbd>miniruby</kbd> under gdb. You can specify another script as <kbd>TESTRUN_SCRIPT=path/to/script.rb</kbd>.

You can define breakpoints in <kbd>$(srcdir)/breakpoints.gdb</kbd>.</dd>
<dt>gdb-ruby</dt>
<dd>executes <kbd>$(srcdir)/test.rb</kbd> by ruby under gdb. You can specify another script as <kbd>TESTRUN_SCRIPT=path/to/script.rb</kbd>.

You can define breakpoints in <kbd>$(srcdir)/breakpoints.gdb</kbd>.</dd>
<dt>parse</dt>
<dd>parses <kbd>$(srcdir)/test.rb</kbd> by <kbd>miniruby</kbd>, and dumps disassembled YARV opcodes. You can specify another script as <kbd>TESTRUN_SCRIPT=path/to/script.rb</kbd>.</dd>
<dt>benchmark</dt>
<dd>executes benchmarks. You can pass arguments to benchmark/driver.rb via variable <code>OPTS</code>.</dd></dl>

### [RubySpec](http://www.rubyspec.org)

<dl>
<dt>update-rubyspec</dt>
<dd>updates specs which RubySpecs team wrote.</dd>
<dt>test-rubyspec</dt>
<dd>verifies if the interpreter conforms specs.</dd></dl>

### Misc.

<dl>
<dt>up</dt>
<dd>updates your working copy. This does "git pull" and regenerates <kbd>revision.h</kbd>.</dd>
<dt>love</dt>
<dd>execute up, all, test, install and test-all.</dd>
<dt>dist</dt>
<dd>retrieves a snapshot from the repository and generates tarballs.</dd>
<dt>help</dt>
<dd>prints a summary of make targets</dd></dl>

## Make variables

Some variables you may want to set to customize behaviors.

### For tests

<dl>
<dt><code>RUBY_TESTOPTS</code></dt>
<dd>
the default value of <code>TESTOPTS</code>.
This is intentionally kept unset, so that you can pass as the environment variable.
</dd>
<dt><code>RUN_OPT</code></dt>
<dd>used to run built ruby in test processes.</p>
This is defaulted to <kbd>--disable=gems</kbd> in common.mk, you have to pass in the command line.
</dd>
<dt><code>TESTOPTS</code></dt>
<dd>used to run various tests.</p>
This is defaulted to <code>RUBY_TESTOPTS</code>.
</dd>
</dl>

## How to write a benchmark

1. Put your code into <kbd>$(srcdir)/benchmark</kbd>.
2. Run it with benchmark_driver.gem

For more details, see benchmark/README.md. https://github.com/ruby/ruby/blob/trunk/benchmark/README.md 

## Communication

* You should subscribe mailing lists - ruby-core, ruby-cvs and ruby-dev(Japanese).
* Sometimes we takes offline meetings in Japan.

## Resources

<dl>
<dt>[Ruby Hacking Guide](http://i.loveruby.net/ja/rhg/) (Japanese)</dt>
<dd>explanation which is based on Ruby 1.7. Little old but useful.[English version](http://hawthorne-press.com/WebPage_RHG.html)</dd>
<dt>[RHG strikes back](http://qwik.jp/rhg-strikes-back/) (in Japanese)</dt>
<dd>Reading the implementation of Ruby 1.9.</dd></dl>

## See also

* [Committer How To](Committer-How-To)
* [CI Servers](CI-Servers)
