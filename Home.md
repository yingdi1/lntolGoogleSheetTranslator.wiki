# Introduction
Lntol Google Sheet Translator is used to convert texts between different languages using google native translation inside google sheet. First time translation cell will contain `=GOOGLETRANSLATE(D7,"en","zh-CN")` , but second time will convert it to actual text. Feel tree to update the translation in cell if if you feel it is not accurate. Translate button will not override it.

Select a block of text and try our translate button. It will append the translation to the end of project file.
This tool is currently supporting 104 different languages.
It can create as many as projects as you like.
Each projects supports one source language and multiple target languages. 
## Create & Delete Project

You can create any many as projects as you like. But you cannot create 2 projects with same name since new sheet name is based on project.
Sheet name = "lntol " + projectName

Delete a project, if you would like to delete a project, just delete the corresponding sheet, next time translate it will detect the change and update the sidebar automatically.