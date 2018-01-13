This page describes the process to release a new eclipse-cs version.

### Preconditions:
* eclipse-cs Git repo is cloned
* eclipse-cs projects are imported into an Eclipse workspace (PDE recommended)
* project can be built locally with Maven

### Release procedure
1. Update the plugin/project versions to the new target version. Run `mvn tycho-versions:set-version -DnewVersion="X.X.X-SNAPSHOT"` in root directory.
2. Search workspace for remaining references to the previous release version, likely the source feature in `net.sf.eclipsecs-updatesite/category.xml` will need to be updated
3. Update `<eclipse-cs-repo-dir>/net.sf.eclipsecs.doc/src/main/resources/partials/index.html` to reflect new release version and potentially the upgraded Checkstyle core version
4. Create a new release notes partial page under `<eclipse-cs-repo-dir>/net.sf.eclipsecs.doc/src/main/resources/partials/releases/` and fill it accordingly. Add the new release notes page in `<eclipse-cs-repo-dir>/net.sf.eclipsecs.doc/src/main/resources/releases.json`. Only set the latest few releases to "initially opened".
5. Build eclipse-cs locally, run `mvn package` in root directory
6. Test installation and basic functionality of the update site archive `net.sf.eclipsecs-updatesite/target/net.sf.eclipsecs-updatesite_X.X.X.YYYYmmDDHHMM.zip`
7. Commit/Push local changes to Git master branch
8. Create release tag on latest commit, push tag to origin
7. Upload update site archive to Sourceforge FRS - TBD
8. Set new update site archive as default file download in Sourceforge Files section
8. Upload update site binaries to Bintray - TBD
9. Upload generated website to Sourceforge Web - TBD
10. Update information in Eclipse Marketplace listing (mostly update to version). This is needed to make installs of the new version via Marketplace Client work.
11. Uninstall eclipse-cs from Eclipse and re-install via Eclipse Marketplace
12. Bonus: uninstall eclipse-cs and re-install via update site: `http:://eclipse-cs.sourceforge.net/update`