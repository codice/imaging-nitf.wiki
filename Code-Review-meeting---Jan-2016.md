# Writing branch
See https://github.com/codice/imaging-nitf/tree/writing for the main work
I also have some more experimental stuff on https://github.com/bradh/imaging-nitf/tree/writehacks

There are a range of fixes and API changes that I'll look to merge once the main repackaging work is finished.

## Data source
We need something to read data from, for writing, and as an interface for applications. Right now that is the SlottedNitfParseStrategy, which is a big class, and only works if you are parsing (not constructing anew). I extracted a NitfDataSource interface: https://github.com/bradh/imaging-nitf/blob/writehacks/core/src/main/java/org/codice/imaging/nitf/core/NitfDataSource.java
I can live with the basic header stuff (IEnumerable instead of List, perhaps), but the data interfaces may need more work, because they pre-suppose you have the entire thing in a set of byte[].

##

# Big test files - Github LFS
I have some really large test files from the JITC RSM set - 90MB each. Github warns on committing those, and suggests LFS. 100MB is apparently the hard limit, and we'll eventually want to have very large tests (if only to check we don't blow up on them, but there will likely be functionality that requires multi GB tests). Is LFS OK? I think I'll split it off into a separate repo, and have a dependency on a fixed (not snapshot) release. At least the RSM files will zip up really well.