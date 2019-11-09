This page describes the process to release a new eclipse-cs version.

# Preconditions:
* eclipse-cs Git repo is cloned
* project can be built, make sure [Travis](https://travis-ci.org/checkstyle/eclipse-cs) is green
* Make sure you have the [[bintray profile and API key|Bintray Maven settings]] in your settings.xml.
* Make sure you have permissions on Bintray to the [eclipse-cs organization](https://bintray.com/eclipse-cs)

# Prepare and test release build
1. Execute (takes about 8 min): `./release.sh X.XX.0`

# Still manual but should be automated
2. Go to https://bintray.com/eclipse-cs/eclipse-cs/update-site-archive (Files tab -> go to latest page in pagination, find folder "update-site-archive") , find recent uploaded file and add the update site archive file to the download list (most right column "Actions" -> "Show in download list")

3. close milestone at https://github.com/checkstyle/eclipse-cs/milestones and create new milestone 
4. Open at https://github.com/checkstyle/eclipse-cs/releases latest tag, press "Edit Tag", 
put in Description link `https://checkstyle.org/eclipse-cs/#!/releasenotes`
press "Publish Release".

# Update Eclipse Marketplace listing

**Requires permission for the listing**

This is needed to make the new version visible and installable via the Eclipse Marketplace

1. Go to https://marketplace.eclipse.org/content/checkstyle-plug, Log in
2. Press "Edit", update version number or other information as necessary, press "Save" 

# Test installations

1. Uninstall eclipse-cs from Eclipse and re-install via Eclipse Marketplace
2. Uninstall eclipse-cs and re-install via update site: `https://checkstyle.org/eclipse-cs/update`