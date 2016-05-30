**May 29**

* Finished implementing translation of comments.
* Pull request with translating preprocessor constants was merged to main repository.

**May 30**

* Rebased branches `comments` and `issue_2` to HEAD of new master.
* WIP: Extending `Output` class to handle adaptive line breaking. It would be nice to have long declarations of functions broken to multiple lines. E.g:

    CINDEX_LINKAGE CXIndex clang_createIndex(int excludeDeclarationsFromPCH, int displayDiagnostics);

    CXIndex clang_createIndex(
        int excludeDeclarationsFromPCH, 
        int displayDiagnostics);
