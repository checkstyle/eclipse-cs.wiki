This page describes the process to release a new eclipse-cs version.

# Preconditions:
* eclipse-cs Git repo is cloned
* eclipse-cs projects are imported into an Eclipse workspace (PDE recommended)
* project can be built locally with Maven

# Prepare and build release
1. Update the plugin/project versions to the new target version. Run `mvn tycho-versions:set-version -DnewVersion="X.X.X-SNAPSHOT"` in root directory.
2. Search workspace for remaining references to the previous release version, likely the source feature in `net.sf.eclipsecs-updatesite/category.xml` will need to be updated
3. Update `<eclipse-cs-repo-dir>/net.sf.eclipsecs.doc/src/main/resources/partials/index.html` to reflect new release version and potentially the upgraded Checkstyle core version
4. Create a new release notes partial page under `<eclipse-cs-repo-dir>/net.sf.eclipsecs.doc/src/main/resources/partials/releases/` and fill it accordingly.  
Add the new release notes page in `<eclipse-cs-repo-dir>/net.sf.eclipsecs.doc/src/main/resources/releases.json`. Only set the latest few releases to "initially opened".
5. Build eclipse-cs locally, run `mvn package` in root directory
6. Test installation and basic functionality of the update site archive `net.sf.eclipsecs-updatesite/target/net.sf.eclipsecs-updatesite_X.X.X.YYYYmmDDHHMM.zip`
7. Commit/Push local changes to Git master branch
8. Create release tag on latest commit, push tag to origin

# Publish update site archive binary 

**Requires "Release Technician" privileges on Sourceforge**

1. SFTP to `web.sourceforge.net` using your SF credentials  
2. Change directory to `/home/pfs/project/eclipse-cs/Eclipse Checkstyle Plug-in`  
3. Create a new directory for the new version  
4. Upload `net.sf.eclipsecs-updatesite/target/net.sf.eclipsecs-updatesite_X.X.X.YYYYmmDDHHMM.zip` to that directory

## Set new update site archive as default file download 

1. Go to `https://sourceforge.net/projects/eclipse-cs/files/Eclipse%20Checkstyle%20Plug-in/`
2. Navigate into release folder
3. press "i"-Button for the archive file and select as default download for all platforms. Save.

# Publish update site

**Requires permission for "eclipse-cs" organisation on Bintray**

1. Go to `https://bintray.com/eclipse-cs/eclipse-cs/update-site`
2. Create a new version
3. Navigate into new version, click "Upload files"
4. input "Target Repository Path" `<version>`, add files (5) from local dir `net.sf.eclipsecs-updatesite/target/repository`, save changes
5. Input "Target Repository Path" `<version>/feature`, add files (2) from local dir `net.sf.eclipsecs-updatesite/target/repository/features`, save changes
6. input "Target Repository Path" `<version>/plugins`, add files (8) from local dir `net.sf.eclipsecs-updatesite/target/repository/plugins`, save changes
7. Bintray will notify about unpublished items, press "Publish"

## Update Eclipse Marketplace listing

**Requires permission for the listing**

This is needed to make the new version visible and installable via the Eclipse Marketplace

1. Navigate to `https://marketplace.eclipse.org/content/checkstyle-plug`, Log in
2. Press "Edit", update version number or other information as necessary, save 

# Update project website 

**Requires permission**
   
1. SFTP to `web.sourceforge.net` using your SF credentials 
2. Change directory to `/home/project-web/eclipse-cs/htdocs`  
3. upload contents of `/net.sf.eclipsecs.doc/target/website`

# Test installations

1. Uninstall eclipse-cs from Eclipse and re-install via Eclipse Marketplace
2. Bonus: uninstall eclipse-cs and re-install via update site: `http:://eclipse-cs.sourceforge.net/update`