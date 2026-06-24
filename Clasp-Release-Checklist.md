The following steps should be followed when releasing a new Clasp version.

1. Update release notes
2. Update debian changelog version
3. Update version.sexp
4. Change branch references in repos.sexp to commit references for ASDF systems in the image, i.e. cando and seqan. `./koga --pin=0`
5. Commit changes and push
6. Make an annotated tag `git tag -a X.Y.Z -m "Clasp vX.Y.Z"`
7. Check the tag with `git describe`. The response should be `X.Y.Z`
8. Push the tag `git push origin X.Y.Z`
9. Create archive via `./koga --extensions=cando --archive=clasp-X.Y.Z --tag=X.Y.Z`
10. Verify that the release tarball builds and passes tests. (Note that this is different from the GitHub tests, which do not use the vendored dependencies.)
11. Create a draft release based on the tag and attach the archive.
12. Verify that the GitHub tests pass
13. Convert the draft release to a current release
14. Restore repos.sexp and commit. `./koga --pin=1`
15. Check `git describe` again. The response should be `X.Y.Z-1-g<HASH>`
16. Start the homebrew version bump action
17. Start the nightly build action
18. Update the versioned Arch packages
19. Update the git Arch packages