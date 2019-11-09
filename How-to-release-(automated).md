This page describes the process to release a new eclipse-cs version.

# Preconditions:
* eclipse-cs Git repo is cloned
* project can be built, make sure [Travis](https://travis-ci.org/checkstyle/eclipse-cs) is green
* Make sure you have the [[bintray profile and API key|Bintray Maven settings]] in your settings.xml.
* Make sure you have permissions on Bintray to the [eclipse-cs organization](https://bintray.com/eclipse-cs)

# Prepare and test release build
1. Execute (takes about 8 min): `./release.sh X.XX.0`

# Still manual but should be automated
2. Go to https://bintray.com/eclipse-cs/eclipse-cs/update-site-archive (Files tab -> go to latest page in pagination, find folder "update-site-archive") , find recent uploaded file and add the update site archive file to the download list (most right column "Actions" -> "Show in download list").
API: https://bintray.com/docs/api/#_file_in_download_list

3. close milestone at https://github.com/checkstyle/eclipse-cs/milestones and create new milestone 
Open at https://github.com/checkstyle/eclipse-cs/releases latest tag, press "Edit Tag", 
put in Description link `https://checkstyle.org/eclipse-cs/#!/releasenotes`
press "Publish Release".

```
RELEASE=???
FUTURE_RELEASE=???
TKN=$(cat ~/.m2/token-checkstyle.txt)

# undraft release
curl -i -H "Authorization: token $TKN" \
  -d "{ \"tag_name\": \"$RELEASE\", \
        \"target_commitish\": \"master\", \
        \"name\": \"\", \
        \"body\": \"https://checkstyle.org/eclipse-cs/#!/releasenotes\", \
        \"draft\": false,   \"prerelease\": false }" \
  -X POST https://api.github.com/repos/checkstyle/eclipse-cs/releases

# close previos milestone
MILESTONE_ID=$(curl -s -X GET https://api.github.com/repos/checkstyle/eclipse-cs/milestones/$RELEASE | jq ".id")
curl -i -H "Authorization: token $TKN" \
  -d "{ \"title\": \"$RELEASE\", \
        \"state\": \"open\", \
        \"description\": \"\", \
        \"due_on\": \"\", \
        }" \
  -X PATCH https://api.github.com/repos/checkstyle/eclipse-cs/milestones/MILESTONE_ID


# create new milestone 
curl -i -H "Authorization: token $TKN" \
  -d "{ \"title\": \"$FUTURE_RELEASE\", \
        \"state\": \"open\", \
        \"description\": \"\", \
        \"due_on\": \"\", \
        }" \
  -X POST https://api.github.com/repos/checkstyle/eclipse-cs/milestones

```

# Update Eclipse Marketplace listing

**Requires permission for the listing**

This is needed to make the new version visible and installable via the Eclipse Marketplace

1. Go to https://marketplace.eclipse.org/content/checkstyle-plug, Log in
2. Press "Edit", update version number or other information as necessary, press "Save" 

# Test installations

1. Uninstall eclipse-cs from Eclipse and re-install via Eclipse Marketplace
2. Uninstall eclipse-cs and re-install via update site: `https://checkstyle.org/eclipse-cs/update`