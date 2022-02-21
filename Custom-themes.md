You can enable custom theme colors from Settings tab: *Only in source code version, not in the latest build yet*<br>
![image](https://user-images.githubusercontent.com/5438317/116921405-9e6f6000-ac5c-11eb-9c55-c748e3cc0a4d.png)<br>
Note: Theme file(s) should be placed in the same folder with the exe.

## How to create your own theme

Copy paste the default colors below into yourtheme.ini<br>
Then modify those html hex colors, and apply theme from Settings tab. <br>
NOTE: colors are in this order #FF112233 > FF = Alpha, 11 = Red, 22 = Green, 33 = Blue

ThemeEditor is being build here: https://github.com/unitycoder/UnityLauncherPro/issues/63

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
ThemeDropDownBorderBorderBrush=#FF171717
ThemeDropDownBorderBackground=#FF2E2E34
```

### Inverted colors
```
# UnityLauncherPro inverted colors
ThemeDarkestBackground=#FFEDEDED
ThemeDarkMenuBar=#FFF3F3F3
ThemeMainBackgroundColor=#FFD9D9D9
ThemeTextBoxBackground=#FFCCCCCC
ThemeButtonBackground=#FFC0C0C0
ThemeButtonForeground=#FF3E3E3E
ThemeDeactiveTabForeground=#FF3E3E3E
ThemeDeactiveTabBackground=#FFE2E2E2
ThemeDatagridHeaderBackground=#4CC0C0C0
ThemeDatagridHeaderForeground=#FF494949
ThemeDatagridHeaderBorder=#4CFFFFFF
ThemeDataGridRowMouseOver=#7FFF8585
ThemeDataGridRowSelectedBackground=#FFFF8585
ThemeScrollArrowPressed=#FF7C7C7C
ThemeScrollArrowForeground=#FFA1A1A1
ThemeScrollBarThumbFill=#FF959696
ThemeScrollBarBackground=#FFEAEAEA
ThemeScrollBarFill=#FFB8B8B8
ThemeButtonForegroundDisabled=#FF8F8F8F
ThemeButtonBackgroundMouseOver=#FFB6B6B6
ThemeButtonWhiteText=#FF000000
ThemeButtonBackgroundPressed=#FFF0F0F0
ThemeMainTitle=#FF474747
ThemeScrollBarEnabledForeground=#FFFFFFFF
ThemeSearchPlaceholder=#7F6E6E6E
ThemeSearchClose=#A33E3E3E
ThemeSearchCaret=#FF1D1D1D
ThemeSearchForeground=#FF383838
ThemeSearchSelection=#FFFFC6C6
ThemeWindowMinClose=#FF3C3C3C
ThemeGridForeground=#FF272727
ThemeGridHorizontalGridLines=#4CFFFFFF
ThemeGridVerticalGridLines=#19FFFFFF
ThemeGridGreenText=#FFFF3A3A
ThemeGridRedText=#FF0AB0B0
ThemeStatusText=#FFA6A6A6
ThemeDropDownBorderBorderBrush=#FFE8E8E8
ThemeDropDownBorderBackground=#FFD1D1D1
```

### Example (inverted colors theme)
![image](https://user-images.githubusercontent.com/5438317/134733319-6add9bf5-cb76-4c5d-a592-2c697da5ed23.png)


### Tools
- Invert HTML colors within text https://jsfiddle.net/unitycoder/chx0gvsm/