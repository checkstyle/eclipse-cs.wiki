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
9. Upload update site archive to Sourceforge FRS (requires permissions)  
SFTP to `web.sourceforge.net` using your SF credentials  
change directory to `/home/pfs/project/eclipse-cs/Eclipse Checkstyle Plug-in`  
create a new directory for the new version  
upload `net.sf.eclipsecs-updatesite/target/net.sf.eclipsecs-updatesite_X.X.X.YYYYmmDDHHMM.zip` to that directory
10. Set new update site archive as default file download in Sourceforge Files section (requires project admin privileges)  
go to `https://sourceforge.net/projects/eclipse-cs/files/Eclipse%20Checkstyle%20Plug-in/`
navigate into release folder
press "i"-Button for the archive file and select as default download for all platforms. Save.
11. Upload update site binaries to Bintray (requires permissions)  
go to `https://bintray.com/eclipse-cs/eclipse-cs/update-site`
navigate into new version, click "Upload files"
input Target Repository Path `<version>`, add files (5) from local dir `net.sf.eclipsecs-updatesite/target/repository`, save changes
input Target Repository Path `<version>/feature`, add files (2) from local dir `net.sf.eclipsecs-updatesite/target/repository/features`, save changes
input Target Repository Path `<version>/plugins`, add files (8) from local dir `net.sf.eclipsecs-updatesite/target/repository/plugins`, save changes
Bintray will notify about unpublished items, press "Publish"
12. Upload generated website to Sourceforge Web (requires permissions)    
SFTP to `web.sourceforge.net` using your SF credentials 
change directory to `/home/project-web/eclipse-cs/htdocs`  
upload contents of `/net.sf.eclipsecs.doc/target/website`
13. Update information in Eclipse Marketplace listing, required for Marketplace installs (requires permissions)  
Login, navigate to `https://marketplace.eclipse.org/content/checkstyle-plug`
Press "Edit", update version number, save 
14. Uninstall eclipse-cs from Eclipse and re-install via Eclipse Marketplace
15. Bonus: uninstall eclipse-cs and re-install via update site: `http:://eclipse-cs.sourceforge.net/update`