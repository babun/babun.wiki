# Uninstall Windows Context Menu
If you have Cygwin/bash:
```
local keys=("HKCU\Software\Classes\Directory\Background\shell\babun"
"HKCU\Software\Classes\Directory\shell\babun"
"HKCU\Software\Classes\Drive\Background\Shell\babun"
"HKCU\Software\Classes\Drive\shell\babun")

# delete registry keys
for key in ${keys[*]}
do 
  cmd /c "reg" "delete" "${key}" "/f" || echo "Failed deleting ${key}"
done
```
If you don't, use cmd:
```
cmd /c reg delete HKCU\Software\Classes\Directory\Background\shell\babun /f
cmd /c reg delete HKCU\Software\Classes\Directory\shell\babun /f
cmd /c reg delete HKCU\Software\Classes\Drive\Background\Shell\babun /f
cmd /c reg delete HKCU\Software\Classes\Drive\shell\babun /f
```

Credits from [source](https://github.com/babun/babun/blob/master/babun-core/plugins/shell-here/exec.sh#L27-L36)