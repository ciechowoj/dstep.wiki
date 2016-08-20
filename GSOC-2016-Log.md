**Aug 21**
**Aug 20**
* Fixed the rest of issues with Windows port (actually with CI scripts).

**Aug 19**
* Nothing here.

**Aug 18**
* CI tests are passing for both win32 and win64...

**Aug 17**
**Aug 16**
* Working on improving windows support.

**Aug 15**
* Rebased windows branch to chages made by dicebot.
* Fixed linux and macos tests in windows branch.
* Been working on fixing test runner for windows.

**Aug 14**
**Aug 13**
* Nothing here.

**Aug 12**
* Tried to fix Tango for win x64 but it doesn't seem like viable solution for dependencies problem.

**Aug 11**
* Created appveyor.yml script, made sure that tests are passing on windows (on AppVeyor).

**Aug 10**
* Helped to close issue #20.

**Aug 09**
* Fixed issue #85.

**Aug 08**
* PRs #84, #82, #38, #75 made their ways to mainline. It was quite a lot of rebasing.

**Aug 07**
* Rebased the rest of code to the new master.
* Tried to replace the underlying array type of `TokenRange` back with range-like structure but it doesn't seem viable.

**Aug 06**
* Pulled a request that fixes building of dstep on Windows.
* issue_46 is merged with mainline now.
* Rebased most of the branches to new master.

**Aug 05**
* Working on bringing dstep to windows. It seems that without replacing dependencies (e.g merging #78) it isn't much possible.
* I used Dicebot PR and changed a few details there. dstep compiles but it fails on linking. OPTILINK says libclang.lib is invalid library file :(.

**Aug 04**
**Aug 03**
* Fixed some issues with the `issue_46` PR. Updated the other PRs.

**Aug 02**
* Fixed #83 and #30.

**Aug 01**
* Rebased the rest of branches to the new master. Maintaining a lot of parallel branches is quite problematic :/. I hope they are accepted soon...

**Jul 31**
* Nothing here.

**Jul 30**
* Created fix for issues #59 and #28.
* Created PR with Code Style guidelines for contributors.

**Jul 29**
* Fixed issue #38, added another library to dstep-examples.
* I created a summary of existing github issues.
```
#65 Handling advanced pre-processor macros.
[WIP] Created by me, work in progress.

#59 Shouldn't dstep exit with status code when there is some kind of error?
[WIP] Created by me, work in progress.

#58 Symbol selection
[PR] PR is awaiting a review.

#46 Generating code that will not compile
[PR] PR is waiting to be merged with mainline.

#38 spurious generation of variadic args rather than implicit void ie () argument list
[PR] PR is awaiting a review.

#34 va_list missing import
[N/A] Seems like a problem with obsolete libclang.

#32 const attribute is removed from parameter of a function pointer
[N/A] Not sure if an issue, the problem is in some weird C behavior.

#30 Single space inserted after function names
[N/A] Not a real issue.

#28 Crashes if fed nonexistent header
[WIP] Work in progress.

#25 dstep throws exception analysing ruby.h on Arch Linux 64-bit
[WIP] Work in progress.

#21 wchar_t should be tranlsated to core.stdc.stddef.wchar_t bug
[PR] PR is awaiting a review.

#20 #define (simplest cases only?)
[DONE] Seems like already fixed.

#18 tango
[PR] Will be irrelevant after mering #78 to mainline.

#17 Undefined symbol: clang_getEnumConstantDeclValue when running dstep
[N/A] Seems like a problem with obsolete libclang or system configuration.

#10 Embedded struct not generated.
[PR] PR is awaiting a review.

#9 Build procedure on README file may needs update.
[N/A] Not a real issue.

#8 typedef and anonymous structs enhancement
[DONE] Seems like already fixed.

#7 Generated content is only "extern(C):".
[N/A] Not a real issue, I have no idea how to reproduce it.

#3 Option for turning off preprocessor errors (#error) enhancement
[N/A] Currently not solvable. All solutions I considered are ugly and not perfect. The best would be to have it fixed as a CLI switch for clang/libclang.
```
I marked completed issues with [DONE], issues that are being reviewed with [PR] and issues that aren't real issues, are broken, no more relevant or unsolvable (the last one) with [N/A].

**Jul 28**
* I've been improving library tests for dstep.

**Jul 27**
* Added a new PR, which is a fix for issue #56.
* `packages` PR is merged to mainline : )

**Jul 26**
**Jul 25**
* Rebased all of the branches to the new master (someone other (Dicebot) added some improvements to dstep).
* Done some minor improvements.

**Jul 24**
* Improved error reporting from unit tests.
* Fixed libclang tests on MacOS. Fixing bugs on MacOS through Travis logs isn't the fastest thing in the world ; P

**Jul 23**
* Fixed some issues with already requested pulls.
* Pulled a request to add libclang tests to dstep (it still doesn't work (the tests doesn't pass for some reason) on MacOS, I'm working on it) (PR: `clang-c`).
* Fixed an issue with translation of function pointers.
* I successfully replaced existing libclang bindings with the translated ones: they seems to work fine.
* Improved test in `issue_46` PR.

**Jul 22**
* Fixed some issues with already requested pulls (there is hope they will be merged soon).
* I was preparing a PR with libclang tests to add it to dstep test suite.

**Jul 21**
* Did more testing.
* Fixed few minor issues with PR's.
* The packages PR was partially reviewed, but is seems that it is not good enough in current state. I will need to rethink and improve its implementation.

**Jul 20**
* Fixed an issue with `##` operator.
* Did some testing (with mathgl library). There is an open issue on github (#38) with problem coming from mathgl library, I'm working to fix this.

**Jul 19**
* Implemented translation of `##` operator.
* Fixed a few bugs.

**Jul 18**
**Jul 17**
* Created partial implementation of parser for conditional directives. Used created parsed to get locations of include guard locations and improve handling of header comments. Created appropriate PR.

**Jul 16**
Nothing here.

**Jul 15**
* I've finished the first version of parser for pre-processor directives. The next step would be to integrate it with the rest of code and use it to improve deciding which comments are header comments.

**Jul 14**
**Jul 13**
* There was no bug, I made stupid mistake in the code. I implemented range that iterates over directives (and unit tests for it) in source file. The next step will be to use that range to get the position of header guard and use that position to decide which comments are header comments.

**Jul 12**
**Jul 11**
**Jul 10**
* Nothing here.

**Jul 09**
* Trying to improve handling of header comments. I got stuck on some, I believe, bug in dmd.

**Jul 08**
* Nothing here.

**Jul 06**
* `defines` branch was merged to mainline.
* Rebased all other branches to new master.

**Jul 05**
* Implemented type dependent sizeof operator (in macro parser/translator).

**Jul 03**
**Jul 04**
* Nothing here.

**Jul 02**
* Working on defines PR.
* Did some work to build dstep on windows.

**Jun 30**
**Jul 01**
* Still working on the `defines` PR :(.

**Jun 29**
* Fixing issues with the `defines` PR and `packages` PR.

**Jun 28**
* Fixed issue #21. Fixing some problems with my defines PR.

**Jun 27**
* Fixed #10 and #46 . Hope, there won't be problems with review of those.

**Jun 26**
* Fixed few issues.
* Another PR is merged with mainline.

**Jun 25**
* Fixed issue #29.

**Jun 24**
* Working on improving enum translation (there is the issue on github).
* All the tests in `dstep-tests` works (that doesn't mean correctly), I'll upload them soon.
* Fixes small problem with comments (found thanks to `dstep-tests`).

**Jun 23**
* Nothing here.

**Jun 22**
* Nothing here.

**Jun 21**
* Fixed an error with translation of anonymous structures.
* Added script for running tests to `dstep-tests`, some libraries do not want to easily compile : /.

**Jun 20**
* Improved handling of functional macro translation.

**Jun 19**
* Nothing here.

**Jun 18**
* Nothing here.

**Jun 17**
* Created new repository `dstep-test` aimed to contains some open-source libraries to conduct the tests of dstep on them.

**Jun 16**
* Fixed the rest of issues with `comments` PR.
* Comments support is in mainline : ).
* Rebased other branches to the new master.

**Jun 15**
* Implemented some translation of type dependent macros (e.g. macros that has type names in them).
* Fixed bug with parsing argument list of macro (there cannot be a space between macro name an a param from parameter list).
* Fixed most of the issues from review of `comments` PR.

**Jun 14**
* Improved translation of functional macros (member access operators, post-increment, index operator).
* Started working on improved translation of casts inside macros (the type names need to be known beforehand).

**Jun 13**
* Nothing here.

**Jun 12**
* Fixed unit tests issue (from yesterday).

**Jun 11**
* Improved translation of includes, however I need to add tests for that, which is not so simple, as there are some issues with getting output from multiple files it have to be fixed first. 
* If all changes so far are merged together, dstep should correctly translate clang bindings.

**Jun 10**
* Nothing here, unfortunately :( .

**Jun 09**
* Working on improving `#include`s translation.

**Jun 08**
* Created PR with macro-definition translator.
* Created PR with `--package` switch.

**Jun 07**
* Did some research how to handle packages and modules.

**Jun 06**
* Extended macrodefinition translator to handle more binary operators, ternary operator and correctly handle casting to basic types.

**Jun 05**
* Developed a define directive parser/translator. DStep now translates such a code:

```C
#define CINDEX_VERSION_MAJOR 0
#define CINDEX_VERSION_MINOR 34

#define CINDEX_VERSION_ENCODE(major, minor) ( \
      ((major) * 10000)                       \
    + ((minor) *     1))

#define CINDEX_VERSION CINDEX_VERSION_ENCODE( \
    CINDEX_VERSION_MAJOR,                     \
    CINDEX_VERSION_MINOR )

#define CINDEX_VERSION_STRINGIZE_(major, minor)   \
    #major"."#minor
#define CINDEX_VERSION_STRINGIZE(major, minor)    \
    CINDEX_VERSION_STRINGIZE_(major, minor)

#define CINDEX_VERSION_STRING CINDEX_VERSION_STRINGIZE( \
    CINDEX_VERSION_MAJOR,                               \
    CINDEX_VERSION_MINOR)
```

to

```D
enum CINDEX_VERSION_MAJOR = 0;
enum CINDEX_VERSION_MINOR = 34;

int CINDEX_VERSION_ENCODE(int major, int minor)
{
    return (((major) * 10000) + ((minor) * 1));
}

enum CINDEX_VERSION = CINDEX_VERSION_ENCODE(CINDEX_VERSION_MAJOR, CINDEX_VERSION_MINOR);

string CINDEX_VERSION_STRINGIZE_(T)(in T major, in T minor)
{
    import std.conv;

    return to!string(major) ~ "." ~ to!string(minor);
}

T CINDEX_VERSION_STRINGIZE(T)(in T major, in T minor)
{
    return CINDEX_VERSION_STRINGIZE_(major, minor);
}

enum CINDEX_VERSION_STRING = CINDEX_VERSION_STRINGIZE(CINDEX_VERSION_MAJOR, CINDEX_VERSION_MINOR);
```

Changes are in the branch `defines`.

**Jun 04**
* Nothing here :P

**Jun 03**
* Added modification for line breaking code, now functions are broken only if they was broken in original file.

**Jun 02**

* Implemented scaffolding of parser for macro expressions.
* Is seems promising, however I'm wondering what is the best way to handle '#' and '##' operators (especially '##' is troublesome).

**Jun 01**

* Sent pull request to dstack with changes required to fix #59.
* Started implementing macro-definition parser.

**May 31**

* Sent final version of line breaking code to review.
* Cleaned up commits (rebased some stuff).
* Researched what can be done with translating macros.
    + Checked the output of libclang `tokenize` function on macrodefinition (the results seem promising).
    + Looked through different libraries what pre-processor constructs are common in them.
    + Sometimes they seem easy to translate (like in libclang).
    + Sometimes the situation is very complicated (like in libpng).

**May 30**

* Rebased branches `comments` and `issue_2` to HEAD of new master.
* WIP: Extending `Output` class to handle adaptive line breaking. It would be nice to have long declarations of functions broken to multiple lines. E.g:
```C
    CINDEX_LINKAGE CXIndex clang_createIndex(int excludeDeclarationsFromPCH, int displayDiagnostics);
```
should translate to:
```D
    CXIndex clang_createIndex(
        int excludeDeclarationsFromPCH, 
        int displayDiagnostics);
```

**May 29**

* Finished implementing translation of comments.
* Pull request with translating preprocessor constants was merged to main repository.
