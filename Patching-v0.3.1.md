# Patching  
## Replace icon  
Delete torbrowser.ico and copy jondobrowser.ico.  

## Change strings  
We need to change some brand-related strings inside installer script.  
```bash
git grep -l 'torbrowser.ico' | xargs sed -i 's/torbrowser.ico/jondobrowser.ico/g'
git grep -l 'TorBrowser' | xargs sed -i 's/TorBrowser/JonDoBrowser/g'
git grep -l 'Tor Browser' | xargs sed -i 's/Tor Browser/JonDoBrowser/g'
```

## Change RequestExecutionLevel to admin
We need administrator execution level to install JRE.
Find the following lines in torbrowser.nsi and change the execution level to admin.
```
  ;Request application privileges for Windows Vista
  RequestExecutionLevel admin
```
## Add JRE install section
Copy following lines to torbrowser.nsi before `Function CreateShortcuts`.
This will make the installer check installed JRE version and update/install/skip latest JRE.
```
Function VersionCompare
  !define VersionCompare `!insertmacro VersionCompareCall`
  !macro VersionCompareCall _VER1 _VER2 _RESULT
    Push `${_VER1}`
    Push `${_VER2}`
    Call VersionCompare
    Pop ${_RESULT}
  !macroend
  Exch $1
  Exch
  Exch $0
  Exch
  Push $2
  Push $3
  Push $4
  Push $5
  Push $6
  Push $7
  begin:
  StrCpy $2 -1
  IntOp $2 $2 + 1
  StrCpy $3 $0 1 $2
  StrCmp $3 '' +2
  StrCmp $3 '.' 0 -3
  StrCpy $4 $0 $2
  IntOp $2 $2 + 1
  StrCpy $0 $0 '' $2
  StrCpy $2 -1
  IntOp $2 $2 + 1
  StrCpy $3 $1 1 $2
  StrCmp $3 '' +2
  StrCmp $3 '.' 0 -3
  StrCpy $5 $1 $2
  IntOp $2 $2 + 1
  StrCpy $1 $1 '' $2
  StrCmp $4$5 '' equal
  StrCpy $6 -1
  IntOp $6 $6 + 1
  StrCpy $3 $4 1 $6
  StrCmp $3 '0' -2
  StrCmp $3 '' 0 +2
  StrCpy $4 0
  StrCpy $7 -1
  IntOp $7 $7 + 1
  StrCpy $3 $5 1 $7
  StrCmp $3 '0' -2
  StrCmp $3 '' 0 +2
  StrCpy $5 0
  StrCmp $4 0 0 +2
  StrCmp $5 0 begin newer2
  StrCmp $5 0 newer1
  IntCmp $6 $7 0 newer1 newer2
  StrCpy $4 '1$4'
  StrCpy $5 '1$5'
  IntCmp $4 $5 begin newer2 newer1
  equal:
  StrCpy $0 0
  goto end
  newer1:
  StrCpy $0 1
  goto end
  newer2:
  StrCpy $0 2
  end:
  Pop $7
  Pop $6
  Pop $5
  Pop $4
  Pop $3
  Pop $2
  Pop $1
  Exch $0
FunctionEnd
Section "Install Java SE Runtime Environment" INSTALLJAVA
  Var /GLOBAL JRE_REG_DIR
  Var /GLOBAL JRE_CUR_VERSION
  Var /GLOBAL JRE_HOME_DIR
  Var /GLOBAL JRE_CHK_VERSION
  ; check 32-bit JRE
  SetRegView 32
  StrCpy $JRE_REG_DIR "SOFTWARE\Wow6432Node\JavaSoft\Java Runtime Environment"
  StrCpy $JRE_CUR_VERSION 0
  ReadRegStr $JRE_CUR_VERSION HKLM "$JRE_REG_DIR" "CurrentVersion"
  StrCmp $JRE_CUR_VERSION "" DetectJRE64
  ReadRegStr $JRE_HOME_DIR HKLM "$JRE_REG_DIR\$JRE_CUR_VERSION" "JavaHome"
  StrCmp $JRE_HOME_DIR "" DetectJRE64
  Goto JREVersionCompare
  ; check 64-bit JRE
  DetectJRE64:
  SetRegView 64
  StrCpy $JRE_REG_DIR "SOFTWARE\JavaSoft\Java Runtime Environment"
  StrCpy $JRE_CUR_VERSION 0
  ReadRegStr $JRE_CUR_VERSION HKLM "$JRE_REG_DIR" "CurrentVersion"
  StrCmp $JRE_CUR_VERSION "" DetectJDK32
  ReadRegStr $JRE_HOME_DIR HKLM "$JRE_REG_DIR\$JRE_CUR_VERSION" "JavaHome"
  StrCmp $JRE_HOME_DIR "" DetectJDK32
  Goto JREVersionCompare
  DetectJDK32:
  SetRegView 32
  ReadRegStr $JRE_CUR_VERSION HKLM "SOFTWARE\Wow6432Node\JavaSoft\Java Development Kit" "CurrentVersion"
  StrCmp $JRE_CUR_VERSION "" DetectJDK64
  ReadRegStr $JRE_HOME_DIR HKLM "SOFTWARE\Wow6432Node\JavaSoft\Java Development Kit\$JRE_CUR_VERSION" "JavaHome"
  StrCmp $JRE_HOME_DIR "" DetectJDK64
  Goto JREVersionCompare
  DetectJDK64:
  SetRegView 64
  ReadRegStr $JRE_CUR_VERSION HKLM "SOFTWARE\JavaSoft\Java Development Kit" "CurrentVersion"
  StrCmp $JRE_CUR_VERSION "" NoJava
  ReadRegStr $JRE_HOME_DIR HKLM "SOFTWARE\JavaSoft\Java Development Kit\$JRE_CUR_VERSION" "JavaHome"
  StrCmp $JRE_HOME_DIR "" NoJava
  Goto JREVersionCompare
  JREVersionCompare:
    StrCpy $JRE_CHK_VERSION 0
    ${VersionCompare} "1.8" "$JRE_CUR_VERSION" $JRE_CHK_VERSION
    ${If} $JRE_CHK_VERSION == "1"
      Goto NoJava
    ${Else}
      RETURN
    ${EndIf}
  NoJava:
    MessageBox MB_OK|MB_ICONINFORMATION "Installer will now install Java SE Runtime Environment"
    File "${TBBSOURCE}\Browser\JonDo\jre.exe"
    ExecWait "$INSTDIR\Browser\JonDo\jre.exe"
    RETURN
SectionEnd
```
