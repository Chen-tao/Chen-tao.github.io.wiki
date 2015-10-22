该脚本遵循 Microsoft 官方网站的 Troubleshoot 指引、彻底抹除所有在指引当中提示移除的 Office 2011 / 2016 for Mac 相关档案：

[Troubleshoot Office 2016 for Mac issues by completely uninstalling before you reinstall](https://support.office.com/en-us/article/Troubleshoot-Office-2016-for-Mac-issues-by-completely-uninstalling-before-you-reinstall-ec3aa66e-6a76-451f-9d35-cba2e14e94c0)

[Troubleshoot Office 2011 for Mac issues by completely uninstalling before you reinstall](https://support.office.com/en-us/article/Troubleshoot-Office-2011-for-Mac-issues-by-completely-uninstalling-before-you-reinstall-ba8d8d13-0015-4eea-b60b-7719c2cedd17?ui=en-US&rs=en-US&ad=US&fromAR=1)
##注意事项：

该脚本会将用户自订范本等个性化设定一同抹除；
执行该脚本之后，如对 Silverlight 有使用需求的话，请重新安装 Silverlight。
脚本正文如下：

```
#!/bin/bash
#   Microsoft Office for Mac 2011-2016 complete uninstaller.

#============================================
# Remove under "Applications"
#============================================

cd /Applications
rm -rf "Microsoft Excel.app"
rm -rf "Microsoft OneNote.app"
rm -rf "Microsoft Outlook.app"
rm -rf "Microsoft PowerPoint.app"
rm -rf "Microsoft Word.app"
rm -rf "Microsoft Office 2011"

#============================================
# Remove files from your user Library folder
#============================================

# Office 2016

cd "${HOME}/Library/Containers/"
rm -rf com.microsoft.errorreporting
rm -rf com.microsoft.Excel
rm -rf com.microsoft.netlib.shipassertprocess
rm -rf com.microsoft.Office365ServiceV2
rm -rf com.microsoft.Outlook
rm -rf com.microsoft.Powerpoint
rm -rf com.microsoft.RMS-XPCService
rm -rf com.microsoft.Word
rm -rf com.microsoft.onenote.mac

cd "${HOME}/Library/Group Containers/"
rm -rf UBF8T346G9.ms
rm -rf UBF8T346G9.Office
rm -rf UBF8T346G9.OfficeOsfWebHost

# Office 2011

cd "${HOME}/Library/Preferences/"
rm -f com.microsoft.Excel.plist
rm -f com.microsoft.office.plist
rm -f com.microsoft.office.setupassistant.plist
rm -f com.microsoft.outlook.databasedaemon.plist
rm -f com.microsoft.outlook.office_reminders.plist
rm -f com.microsoft.Outlook.plist
rm -f com.microsoft.PowerPoint.plist
rm -f com.microsoft.Word.plist
rm -f com.microsoft.autoupdate2.plist

cd "${HOME}/Library/Preferences/ByHost/"
rm -f com.microsoft.Excel.*
rm -f com.microsoft.Word.*
rm -f com.microsoft.PowerPoint.*
rm -f com.microsoft.Outlook.*
rm -f com.microsoft.Office.*
rm -f com.microsoft.OneNote.*

cd "${HOME}/Library/Application Support/Microsoft/"
rm -rf Office

cd "${HOME}/Documents/"
rm -rf "Microsoft User Data"

#============================================
# Remove files from your Mac Library folder
#============================================

cd /Library/LaunchDaemons
rm -f com.microsoft.office.licensing.helper.plist
rm -f com.microsoft.office.licensingV2.helper.plist

cd /Library/PrivilegedHelperTools
rm -f com.microsoft.office.licensing.helper
rm -f com.microsoft.office.licensingV2.helper

cd /Library/Preferences
rm -f com.microsoft.office.licensing.plist
rm -f com.microsoft.office.licensingV2.plist

rm -rf "/Library/Application Support/Microsoft/"

#============================================
# Remove Font files from Office 2011
#============================================

rm -f "/Library/Fonts/Microsoft/"
```
Enjoy.

P.S.: 我安装了 OS X 10.11.1 更新，安装完毕之后用这个脚本彻底清理 Office for Mac 的全部相关档案，之后下载了微软官方最新的 Office 2016 安装包，安装之后还是没有用、问题依旧，呵呵。

# EOF.