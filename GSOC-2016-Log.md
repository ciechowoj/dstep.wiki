
**Jun 02**

* Implemented initial implementation of parser for macro expressions.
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
