### On this page you can find some basic examples how to use Gipter.

**For all examples toolkit parameters (_toolkitUsername_ & _toolkitPassword_) has to be set.** 

**Toolkit docs Case**<br />
The user is Yoda. Documents are located in 2 folders: _Deliverables_ and _DocumentLibrary_. We want to generate item for date range `now - 30 days` and `now`. The history of documents is as follows:<br/>
<br/>Deliverable-doc:<br/>

Modified by | Date | Version
----------- | ---- | -------
Yoda | now - 40 days | 1.0
Kit Fisto | now - 35 days | 2.0
Yoda | now - 25 days | 3.0
Yoda | now - 15 days | 4.0
Obi-Wan Kenobi | now - 13 days | 5.0
Obi-Wan Kenobi | now - 12 days | 6.0
Yoda | now - 2 days | 7.0
Ashoka Tano | now - 1 days | 9.0

<br/>DocumentLibrary-doc:<br/>

Modified by | Date | Version
----------- | ---- | -------
Mace Windu | now - 15 days | 1.0
Kit Fisto | now - 14 days | 2.0
Ashoka Tano | now - 6 days | 3.0
Anakin Skywalker| now - 5 days | 4.0
Shak Ti | now - 4 days | 5.0
Obi-Wan Kenobi | now - 3 days | 6.0
Yoda | now - 2 days | 7.0

The item will contains following documents:
_Deliverable-doc-2.0, Deliverable-doc-4.0, Deliverable-doc-6.0, Deliverable-doc-7.0_ - all document before change and Yoda's last change.<br/>
_DocumentLibrary-doc-6.0, DocumentLibrary-doc-7.0_ - document before Yoda's change and the last change made by Yoda.
All these files will be zipped into one file and uploaded as one item.
#####
**Case 1**<br />
It may be that owner of the code forbids to share the code in anyway but you are allowed to put headers of the changes in the diff.
In that case user should set parameter *itemType* to `PROTECTED`.
For `GIT` the `PROTECTED` protection will contain entries as follows:<br />
```
a42212890 Cleaning code.
5cfc248ad Fixing that balck hole.
```
No code! Just:
 - who - optional,
 - when - optional,
 - commit hash - mandatory,
 - branch name - optional,
 - commit message - mandatory.
#####
**Case 2**<br />
It also may be that owner of the code forbids to share any kind of information about the code and changes, even headers.
If so then user should upload to SharePoint file with the statement. Application can do it for user if only *itemType* parameter is set as `STATEMENT`.
### Toolkit
To setup toolkit details only two parameters has to be set: _toolkitUsername_ and _toolkitPassword_. If parameters are not set the application will generate diff file and report an error.
Popup window will be displayed and in the logs there will be relevant entry. If parameters are set then new item in the toolkit will be created. New item will contain attachment, which is generated
file with diffs from repositories. Below are details of that item:<br />
**Title**: _diff file name_<br />
**Submission date**: _endDate + LocalTime.now()_<br />
**Classification**: Changeset (repository change report)<br />
**Body**: _vcsName_ diff file     or     STATEMENT diff<br />
### Sample of setups
**Example 1**<br />
If you want to create diff for _Smeagol Golum_ and _Project1_ from last 7 days then create following setup in your _applicationProperties.json_:<br />
```
"runConfigs": [
    {
      "author": "Smeagol Gollum",
      "itemPath": "c:\\Path\\to\\git\\diff\\item",
      "projectPath": "c:\\Git\\Project1",
      "configurationName": "configName",
    }
  ]
```
*Remember:* Java + Windows == double backslash in the paths! There is no need for double backslashes in Linux. In linux it could be like this `projectPath=/home/Gollum/Git/Project1`
#####
**Example 2**<br />
If you want to create diff for _Project1_ and _Project2_ from last 12 days and for author _Anakin Skywalker_, create following setup in your _applicationProperties.json_:<br />
```
"runConfigs": [
    {
      "author": "Anakin Skywalker",
      "itemPath": "c:\\Path\\to\\git\\diff\\item",
      "projectPath": "c:\\Git\\Project1,c:\\Git\\Project2",
      "periodInDays": 12,
      "configurationName": "configName",
    }
  ]
```
#####
**Example 3**<br />
If you want to create diff for _Project1_, _Project2_ and _Project3_ from _1st of June 2018_ to _30th of June 2018_ for authors _Ezra Bridger_ and _Kanan Jarrus_, create following setup in your _applicationProperties.json_:<br />
```
"runConfigs": [
    {
      "author": "Ezra Bridger,Kanan Jarrus",
      "itemPath": "c:\\Path\\to\\git\\diff\\item",
      "projectPath": "c:\\Git\\Project1,c:\\Svn\\Project2,c:\\hg\\Project3",
      "startDate": "2018-06-01",
      "endDate":"2018-06-30",
      "configurationName": "configName",
      "itemFileNamePrefix":"june"
    }
  ]
```
*Explanation:* set _itemFileNamePrefix=june_ in order to have file name starts with _june_.<br />
#####
**Example 4**<br />
If you want to create diff for _Git-Project_ with author _Shak Ti_, _Svn-Project_ with author _Starkiller_ and _Hg-Project_ with author _Juno_ from _1st of June 2018_ to _30th of June 2018_ for authors _Ezra Bridger_ and _Kanan Jarrus_, create following setup in your _applicationProperties.json_:<br />
```
"runConfigs": [
    {
      "gitAuthor":"Shak Ti",
      "svnAuthor":"Starkiller",
      "mercurialAuthor":"Juno",
      "itemPath": "c:\\Path\\to\\git\\diff\\item",
      "projectPath": "c:\\Git-Project,c:\\Svn-Project,c:\\Hg-Project",
      "startDate": "2018-06-01",
      "endDate":"2018-06-30",
      "configurationName": "configName",
      "itemFileNamePrefix":"june"
    }
  ]
```
#####
**Example 5**<br />
If you want to create SVN diff for author _Kit Fisto_ and _Project1_ which is protected by the owner, but you are allowed to use headers of the changes,
create following setup in your _applicationProperties.json_:<br />
```
"runConfigs": [
    {
      "svnAuthor":"Kit Fisto",
      "itemPath": "/home/Vader/Path/to/diff/item",
      "projectPath": "/home/Vader/SVN/Project1",
      "configurationName": "configName",
      "itemType":"PROTECTED"
    }
  ]
```
*Explanation:* Java + Linux == simple paths with slashes!<br />
**Example 6**<br />
If you want to create SVN diff for Project1 that is fully protected by the owner, then create following setup in your _applicationProperties.json_:<br />
```
"runConfigs": [
    {
      "itemPath": "/home/Vader/Path/to/statement/my-statement.docx",
      "projectPath": "/home/Vader/SVN/Project1",
      "configurationName": "configName",
      "itemType":"STATEMENT"
    }
  ]
```
