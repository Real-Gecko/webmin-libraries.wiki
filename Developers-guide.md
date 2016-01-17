To begin using libraries API you need to complete following steps:

### Add these two lines to your `module.info`
```
library=mymodule-lib.pl
depends=libraries
```

Where mymodule-lib.pl is the name of your primary library.
### Add following function to your primary library:
```perl
sub libraries_require {
    @libraries = (
        {
            'name' => 'jquery',
            'version' => '2.1.4',
            'files' => ['jquery.min.js']
        },
        {
            'name' => 'twitter-bootstrap',
            'version' => '3.3.6',
            'files' => ['js/bootstrap.min.js', 'css/bootstrap.min.css', 'css/bootstrap-theme.min.css']
        },
        {
            'name' => 'font-awesome',
            'version' => '4.5.0',
            'files' => [
                'css/font-awesome.min.css',
                'fonts/fontawesome-webfont.eot',
                'fonts/fontawesome-webfont.woff2',
                'fonts/fontawesome-webfont.woff',
                'fonts/fontawesome-webfont.ttf',
                'fonts/fontawesome-webfont.svg'
            ]
        },
    );
    return @libraries;
}
```

This function must return array of hashes each containing following keys:
* name - short name of the library, primarily it's CDN path like `jquery-contextmenu`
* version - version of library to use
* files - array of file names required for your module to function happily

The order of libraries is important: loading `bootsrap.min.js` before `jquery.min.js` is not a good idea.

So, the Libraries module will be aware of that your module uses Libraries API and will allow system administrators to manage local libraries installation and versioning.

### In your *.cgi scripts providing UI with required libraries you has to call
```perl
@libraries = libraries_require();
$head = libraries::head_libraries(@libraries);
&ui_print_header(undef, "My cool module", "", undef, 0, 1, 0, undef, $head);
```
You can redefine `@libraries` array before calling `libraries::head_libraries` if you don't want to load them all on some specific page.

An so libraries you desired will be included in page's `<head></head>` section.