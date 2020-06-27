### Here you can find some useful tips and hints.

1. If program is executed with command line parameters and _applicationProperties.json_ file at the same time, then setup from command line has higher priority. Unless, `preferredArgSource` is set to `FILE`, then _applicationProperties.json_ has higher priority.

2. Generated file name by default is `year-monthName-week-weekNumber.txt`. If diff is generated with end date set in the past then diff file name is `year-monthName-startDate-endDate.txt`.

3. If parameter _itemFileNamePrefix_ is set then its value is added at the front of the file name. File name (without extension) is used also as the title of the toolkit item, that is created.

4. You can pass some parameters command line way and other _applicationProperties.json_ way. For instance, if you don't want to set your password in _applicationProperties.json_, you can pass it as command line param.

5. When application is executed with `itemType = TOOLKIT_DOCS`, then item file is a _zip_ file. It is because there could be more then one document created or changed by the user.