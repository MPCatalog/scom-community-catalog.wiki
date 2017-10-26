## Welcome to the Community Management Pack Catalog (CMPC) wiki!

## Contributing to the MP Catalog
The best part!  The Management Pack Catalog consists of packs from throughout the authoring community, to keep the catalog's collection full and updated, **we need your help.**  The MPs included in the catalog cover a wide range, from simple sample packs, up to fully functional monitoring solutions, both free and paid MPs are included, from authors around the world.

### Updates and Corrections

### Adding New MPs

## Catalog Contents
The CMPC catalog consists of JSON structure files and is used to populate the views of the [Catalog UI](https://github.com/squaredup/scom-community-catalog-ui/wiki).  Powered by git source control, the catalog is a community effort and can be improved by anyone.

### [Management Pack Index (index.json)](https://github.com/squaredup/scom-community-catalog/wiki/Management-Pack-Index-JSON)
The index.json file provides a list of community management packs that are present in the catalog.  Both the CMPC UI and the updated pack monitor rely on this file to locate the details.json file for each pack.

### [Management Pack Details (details.json)](https://github.com/squaredup/scom-community-catalog/wiki/Management-Pack-Detail-JSON)
Consisting of a simple set of Key/Value pairs, the details.json file is the source of management pack details used to populate the CMPC UI.

### Additional Details (ReadMe.md)
While the details.json file provides essential data for the CMPC to operate; it does not provide a flexible method for an author to elaborate on the benefits and uses of the management pack.  To provide a better user experience, authors and community members have the option of providing a markdown formatted file tilted ReadMe.md within the MP's folder.  This file displays within the SCOM Console under the 'Additional Details' expandable header.

### Catalog Moderation
Sharing what the community has to offer is a major focus of the catalog, and it thrives from community feedback.  GitHub offers very robust contribution opportunities through the [git process](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics), to benefit most from the community's contribution five moderators have volunteered to assist.

#### Meet the Moderators
* Daniele Grandini
* Martin Ehrnst
* Nathan Foreman
* Peter Svensson
* Shawn Williams
