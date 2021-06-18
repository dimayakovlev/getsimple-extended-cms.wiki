About themes.

## Theme Development Tips

These are some tips to help development of themes for **GetSimple Extended CMS**.

- include a file named *editor.css* in your theme folder and write in it basic style declarations so that the display in the CKEditor panel closely matches the web page;
- there are many optional settings located in the *gsconfig.php* file. Start to build theme from enabling [Debug Mode](https://github.com/dimayakovlev/getsimple-extended-cms/wiki/Debug-Mode). This helps you to catch any problems with PHP logic in you templates. If you want to see all PHP errors written to a log, check out */data/other/logs/errorlog.txt*;
- add the PHP file */theme/your-theme/functions.php* into your theme to add custom functions that can be used within your theme;
- add an image of your theme as */theme/your-theme/images/screenshot.png* to enable the theme image that shows when it is activated in the **Administrator Panel**. Иe sure to name it that exact name or else **GetSimple Extended CMS** system will not pick it up. Lowercase and in the folder */images/* and named *screenshot.png*;
- add the code below to the top of any PHP file within your theme. This will stop any unwanted direct access to that particular file.
  ```php
  <?php if (!defined('IN_GS')) { die('you cannot load this page directly.'); } ?>
  ```