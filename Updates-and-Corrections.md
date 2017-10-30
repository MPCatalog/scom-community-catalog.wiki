Community contributions keep the catalog updated and relevant.  If you have found a bug or omission in the MP catalog the below steps can help you quickly submit a fix and keep the community operating at its best.

## Updating the MP Catalog Online
1. [Login](#login)
1. [Locate the Error](#locate-the-error)
1. [Make Corrections](#make-corrections)
1. [Propose Changes](#propose-changes)
1. [Submit Pull Requests](#submit-pull-request)
1. [Wait for Approval / Changes](#wait-for-approval--changes)

### Login
To submit any changes or updates to the catalog, you need to be logged into GitHub.  If you do not yet have a GitHub account you can quickly [join here.](https://github.com/join)

### Locate the Error
The MP Catalog has a basic structure, with each management pack's details existing in a dedicated folder.  If you cannot find what you are looking for [GitHub's search](https://help.github.com/articles/about-searching-on-github/) functionality can also be used to locate items throughout the repository.

In this example, we make corrections to the Community.DataOnDemand MP details.  The following steps cover how to add a Description property within the details.json.

### Make Corrections
Once you have located the file, you are presented with a view similar to the screenshot below.  To start making edits, click the pencil in the upper left corner of the document.  
![Start Editing](https://github.com/MPCatalog/scom-community-catalog/raw/P2P-Nathan-How-To-Images/wiki_images/How-To-Start-Editing.png)

The document becomes editable, at which point you can make the required changes.
![Make the Edits](https://github.com/MPCatalog/scom-community-catalog/raw/P2P-Nathan-How-To-Images/wiki_images/How-To-Make-The-Edits.png)

_If this is the first edit you have made, GitHub may show a message similar to the below, automatically creating a fork and branch for the edits._
![New Fork Notice](https://github.com/MPCatalog/scom-community-catalog/raw/P2P-Nathan-How-To-Images/wiki_images/How-To-New-Fork-Notice.png)

### Propose Changes
Once you have completed the edits, it is time to propose the file change and commit the changes.  On the bottom of the document, fields are available to provide a title and comments.  Similar to the example below, providing any details available can assist the moderators in approving the changes.

![Propose Changes](https://github.com/MPCatalog/scom-community-catalog/raw/P2P-Nathan-How-To-Images/wiki_images/How-To-Add-Details-Propose-Change.png)

### Submit Pull Requests
After clicking 'Propose Changes', GitHub directs you to a page that compares the submitted changes to the current repository.  If everything looks correct, click the 'Create pull request' button, this creates a new Pull Request (PR) that will be sent over to the moderators for approval.

![Create a Pull Request](https://github.com/MPCatalog/scom-community-catalog/raw/P2P-Nathan-How-To-Images/wiki_images/How-To-Create-Pull-Request.png)

### Wait for Approval / Changes
That is about it, all that is left to do is confirm that the Continous Integration checks pass and await feedback from the moderators.  If changes are requested GitHub notifies you at the registered e-mail by default.

Immediately after the Pull Request (PR) is submitted, a status of pending may show on the Continous Integration check(s).  Wait until this status changed to "All checks have passed" before considering the PR complete.
![Status pending](https://github.com/MPCatalog/scom-community-catalog/raw/P2P-Nathan-How-To-Images/wiki_images/How-To-PR-Submitted.png)

The snippet below shows that all of the required checks have passed.  If the checks have failed, you can view additional details by clicking the 'Details' link.  Modifying the files in your PR re-starts the checks, please make the needed corrections, or place a note in the comments as to why it should remain in the current format.
![Checks Passed](https://github.com/MPCatalog/scom-community-catalog/raw/P2P-Nathan-How-To-Images/wiki_images/How-To-Tests-Passed.png)

