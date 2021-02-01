# **[Please read : Nextion - End-of-support](https://github.com/SHWotever/SimHub/wiki/Nextion---End-of-support)**

# How to solve Nextion Missing mapping file error

![](https://i.imgur.com/If34lBm.png)

When installing a template, Simhub requires two files to work properly :
- .hmistruct : describes the content of the nextion template.
- .hmijmap : describes the data used to feed the template

If the `hmijmap` file is missing the `Missing mapping file` will show.
This can be due to :

- **You are currently creating your template**, in this case you may not have created your 'hmijmap' file yet
   - Simply follow the instructions available in the [template creation guide](https://github.com/zegreatclan/SimHub/wiki/Nextion-Display---Template-creation-using-mapping-editor) 

- **You are installing a third party template**
   - **If the hmijmap file is provided**, make sure it's copied along the hmistruct file (files must be stored in the same forler and have the same name : 

    ![](https://i.imgur.com/EnydghT.png)
   - **If the hmijmap file is not provided**, it's likely the template is using the deprecated ".ini" files, in this case you simply need to migrate it using the following method : [Migrating legacy templates to editor templates](https://github.com/zegreatclan/SimHub/wiki/Nextion-Display---Migrating-legacy-templates-to-editor-templates)