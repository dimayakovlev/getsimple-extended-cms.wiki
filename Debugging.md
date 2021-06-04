There are several things that can cause errors on your site. Before requesting assistance, it is helpful to understand and them and attempt to narrow down the issue.

## Enabling Debug Mode

1. Open file *gsconfig.php*, this file should be in the root of your **GetSimple Extended CMS** installation;
1. Search for line with commented define constant `GSDEBUG`: `#define('GSDEBUG', TRUE);`;
1. Uncomment it by removing `#` sign: `define('GSDEBUG', TRUE);`

Now **Debug Mode** enabled.

### How do You know if Debug Mode is enabled?

When you are logged in to your administration panel it will display a notice **Debug Mode** in the top-right corner.

### When should you enable Debug Mode?

If you want to see PHP errors displayed on the website you will need to enable **Debug Mode**. This would apply to you if you are working with PHP, for instance when developing a theme or plugin.

## Disabling Debug Mode

1. Find and comment line `define('GSDEBUG', TRUE);` in the file *gsconfig.php* by adding sign `#` in front of the line: `#define('GSDEBUG', TRUE);`;
2. Check if **Debug Mode** notice is disappeared in the administration panel.

All PHP errors are also written to a log, regardless of the `GSDEBUG` setting, check */path/to/getsimple/data/other/logs/errorlog.txt*.