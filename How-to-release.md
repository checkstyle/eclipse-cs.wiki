This page describes the process to release a new eclipse-cs version.

# Preconditions:
* eclipse-cs Git repo is cloned
* eclipse-cs projects are imported into an Eclipse workspace (PDE recommended)
* project can be built locally with Maven
* all PRs intended for the release have been merged to master

# Prepare and test release build
1. Check out eclipse-cs master branch
2. Update the plugin/project versions to the new target version. Run `mvn tycho-versions:set-version -DnewVersion="X.X.X-SNAPSHOT"` in root directory.
3. Search workspace for remaining references to the previous release version, likely the source feature in `net.sf.eclipsecs-updatesite/category.xml` will need to be updated
4. Update `net.sf.eclipsecs.doc/src/main/resources/partials/index.html` to reflect new release version and potentially the upgraded Checkstyle core version
5. Create a new release notes partial page under `net.sf.eclipsecs.doc/src/main/resources/partials/releases/` and fill it accordingly.  
Add the new release notes page in `net.sf.eclipsecs.doc/src/main/resources/releases.json`. Only set the latest few releases to "initially opened".
6. Build eclipse-cs locally, run `mvn package` in root directory - this will also update the website content in project root `docs`
7. Test installation and basic functionality of the update site archive `net.sf.eclipsecs-updatesite/target/net.sf.eclipsecs-updatesite_X.X.X.YYYYmmDDHHMM.zip`

***

# Deploy binaries to bintray

**Requires permissions on Bintray to the eclipse-cs organisation**

**Requires this setup in your Maven `settings.xml` (see below)**

**Deploying to Sourceforge has been discontinued**

1. Run `mvn deploy -Pbintray` in the project root
2. Got to https://bintray.com/eclipse-cs/eclipse-cs/update-site-archive#files/update-site-archive and add the update site archive file to the download list (Actions -> Show in download list)

# Commit/Push local changes to master

7. Commit/Push local changes to Git master branch, this will also publish the project website (`docs` folder)
8. Create release tag on latest commit, push tag to origin

# Update Eclipse Marketplace listing

**Requires permission for the listing**

This is needed to make the new version visible and installable via the Eclipse Marketplace

1. Navigate to `https://marketplace.eclipse.org/content/checkstyle-plug`, Log in
2. Press "Edit", update version number or other information as necessary, save 

# Test installations

1. Uninstall eclipse-cs from Eclipse and re-install via Eclipse Marketplace
2. Bonus: uninstall eclipse-cs and re-install via update site: `http:://eclipse-cs.sourceforge.net/update`

# Appendix: Maven `settings.xml`

Needed for automated deployment of binaries to Bintray

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" 
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
      xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <servers>
	<server>
	    <id>bintray</id>
	    <username>YourBintrayAccount</username>
	    <password>YourBintrayApiToken</password> <!-- Get it here: https://bintray.com/profile/edit (section API Key) -->
	</server>
    </servers>
	  
    <profiles>
        <profile>
	    <id>bintray</id>
            <repositories>
                <repository>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                    <id>central</id>
                    <name>bintray</name>
                    <url>http://jcenter.bintray.com</url>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                    <id>central</id>
                    <name>bintray-plugins</name>
                    <url>http://jcenter.bintray.com</url>
                </pluginRepository>		
            </pluginRepositories>
        </profile>
    </profiles>
</settings>
```