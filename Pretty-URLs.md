**GetSimple Extended CMS** allows you to create better looking, and more SEO friendly URLs. In order for this feature to work, your Apache server needs to have the **mod_rewrite** module installed.

You also have the ability to edit the structure of the URLs by setting a **Custom Permalink Structure**. Certain custom structures need the **mod_rewrite** module, but not all.

# Custom Permalink Structure

Create custom permalinks via the "Settings" page in your **GetSimple Extended CMS** installation. Permalinks help define the URL structure of your site. If you put a value in the **Custom Permalink Structure** input box, your **Pretty URLs** setting may be overridden by the string you put in.

The defaults URL structures for **Pretty URLs**:

- **on** is `%parent%/%slug%/`
- **off** is `index.php?id=%slug%`

## Syntax

You are not limited to the default structure. Use these tags to build your **Custom Permalink Structure**:

- `%slug%` - *slug* of the page;
- `%parent%` - *direct parent* of the page;
- `%parents%` - *all parents* of the page;
- `%lang%` - *language code* of the page content language,
- `%year%` - *year* when page was created, four digits;
- `%month%` - *month* when page was created, two digits with leading zeros;
- `%date%` - *date* when page was created, two digits with leading zeros.

You don't need include domain or beginning slash in **Custom Permalink Structure**.

## Per Page Custom Permalink Structure

After you set **Custom Permalink Structure** on "Settings" page, all pages will have URLs followed that structure. If you want some pages with different permalinks, you can define **Custom Permalink Structure** for these pages individually in page editor.

By default `index` page has **Custom Permalink Structure** defined as `/`. Don't change it if you don't know why you need to change it.

## Examples

### Create structured URLs for posts in blog

```
%parent%/%year%/%month%/%date%/%slug%/
```

### Replace `subdirectory` with your own virtual directory (this folder does not need to exist)

```
subdirectory/%parent%/%slug%/
```

### Removes the *index.php* from URL

```
?id=%slug%
```

### Adding `.html`, `.htm` or `.php` extension to URLs

If you want to add an extension (`.html`, `.htm` or `.php`) to your website's pages, you first need turn on Use **Fancy URLs**, then set the **Custom Permalink Structure** to (example for pages that will end in `.html`):

```
%slug%.html
```

Next, you need to make a small change to your root level *.htaccess* file. Change the Rewrite Rule to this:

```
RewriteRule /?([A-Za-z0-9_-]+).html$ index.php?id=$1 [QSA,L]
```

Change `.html` to `.php` (or `.htm`) in both the Rewrite Rule above and the permalink structure, if you are using that extension instead.