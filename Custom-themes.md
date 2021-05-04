You can enable custom theme colors from Settings tab: *Only in source code version, not in the latest build yet*<br>
![image](https://user-images.githubusercontent.com/5438317/116921405-9e6f6000-ac5c-11eb-9c55-c748e3cc0a4d.png)<br>
Note: Theme file(s) should be placed in the same folder with the exe.

## How to create your own theme

Copy paste the default colors below into yourtheme.ini<br>
Then modify those html hex colors, and apply theme from Settings tab. <br>
NOTE: colors are in this order #FF112233 > FF = Alpha, 11 = Red, 22 = Green, 33 = Blue

## Theme file structure

Regular ini ascii file is used.<br>
Line starts with XAML color resource name (invalid color resource names will be skipped)<br>
and is followed with HTML color code. (invalid color codes will be skipped)<br>
Lines with # as first character are skipped as comments<br>

### Default theme colors:
```
# UnityLauncherPro default skin colors
ThemeDarkestBackground=#FF121212
ThemeDarkMenuBar=#FF0C0C0C
ThemeMainBackgroundColor=#FF262626
ThemeTextBoxBackground=#FF333337
ThemeButtonBackground=#FF3F3F46
ThemeButtonForeground=#FFC1C1C1
ThemeDeactiveTabForeground=#FFC1C1C1
ThemeDeactiveTabBackground=#FF1D1D1D
ThemeDatagridHeaderBackground=#4C3F3F46
ThemeDatagridHeaderForeground=#FFB6B6B6
ThemeDatagridHeaderBorder=#4C000000
ThemeDataGridRowMouseOver=#7F007ACC
ThemeDataGridRowSelectedBackground=#FF007ACC
ThemeScrollArrowPressed=#FF838383
ThemeScrollArrowForeground=#FF5E5E64
ThemeScrollBarThumbFill=#FF6A6969
ThemeScrollBarBackground=#FF151515
ThemeScrollBarFill=#FF47474B
ThemeButtonForegroundDisabled=#FF707070
ThemeButtonBackgroundMouseOver=#FF494949
ThemeButtonWhiteText=#FFFFFFFF
ThemeButtonBackgroundPressed=#FF0F0F0F
ThemeMainTitle=#FFB8B8B8
ThemeScrollBarEnabledForeground=#FF000000
ThemeSearchPlaceholder=#7F919191
ThemeSearchClose=#A3C1C1C1
ThemeSearchCaret=#FFE2E2E2
ThemeSearchForeground=#FFC7C7C7
ThemeSearchSelection=#FF003966
ThemeWindowMinClose=#FFC3C3C3
ThemeGridForeground=#FFD8D8D8
ThemeGridHorizontalGridLines=#4C000000
ThemeGridVerticalGridLines=#19000000
ThemeGridGreenText=#FF00C500
ThemeGridRedText=#FFF54F4F
ThemeStatusText=#FF595959
```