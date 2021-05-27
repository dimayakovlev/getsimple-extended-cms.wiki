**GetSimple Extended CMS** supports different languages for the administration panel. [Download](#) the latest language files from repository.

Once you've downloaded the language file of your choosing, save it to the */admin/lang/* folder of your new installation of **GetSimple Extended CMS**. If you've already gone through the setup of **GetSimple Extended CMS**, you can change your language preference within your "Settings" page.

## Creating a New Language File

1. Download the latest [en_US.php](https://github.com/dimayakovlev/getsimple-extended-cms/blob/master/admin/lang/en_US.php) from repository;
1. Change the header information and filename to match the language you are translating;
1. Translate the text;
1. Save the new file *UTF-8 Without BOM*. If you get an error saying *"Headers already sent"*, it is probably because you did not save the file in this format.

## Slug Transliteration

**GetSimple Extended CMS** also provides a way to convert international characters in the page's *slug* attribute. By default, we strip out all non-English characters to create the page's *slug*. You can create your own transliteration array named `TRANSLITERATION` within the specific language file.

## Plugin Language Files

There are functions and standards to internationalize (i18n) plugins. Check them out [here](#).