This trick is only meant to be used when a previous CI in the PR passes all tests and that
the new changes are only made for documentation or are non source code related. 
Before pushing your commits you can put the tag "[Docs]" (without the "" of course) in your PR title
such that the next CI test run skips all tests. 
If after a future change you touch non documentation code and you still have [Docs] in your title
you NEED to remove it. Otherwise all tests will be skipped and some maybe wrong tests will not be re-evaluated.