# Sign Your Own Copy

If you need to distribute your own copy of Hello IT signed with your own Developer ID, use the following command:

```
git clone git@github.com:ygini/Hello-IT.git
cd Hello-IT
CUSTOM_DEVELOPER_ID_INSTALLER="Developer ID Installer: Abelionni (QGS2L9578J)" CUSTOM_DEVELOPER_ID_APP="Developer ID Application: Abelionni (QGS2L9578J)" ./package/BuildAndPackage.command
```