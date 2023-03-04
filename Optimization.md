Since RapydFramework is designed to make things as easy as possible, it also takes care of most boilerplate
that Lighthouse considers relevant. 

To disable optimization (and so most of the Lighthouse related boilerplate generation) you can delete the "app.json"
file. Note that this will disable **ALL** of the optimization, and not just the PWA capabilities.

Other thing: ALWAYS include a head (in all of your .pyml-s), maybe declare dependencies in it. The optimization relies on the head tag,
because that's the place where Lighthouse checks for the "meta" tags

## PWA support
When you compile a project, all the assets that are needed to make your site installable an PWA optimized
are automatically just there. Here's the score of the default "Hello world" app of the PWA section:


![PWA-score](https://github.com/savethekiddes/rapydframework/raw/main/assets/pwascore.png)

This is made possible by tools like pwa-asset-generator and workbox, but they are just orchestrated automatically
by RapydFramework itself.

### Apple-related nonsense
If you are wondering, yes, "apple-touch-icon", "apple-mobile-web-app-capable" and "apple-touch-startup-image" icons
are there too.

## General optimization
Encoding, IE stuff, viewport, etc. it's managed too. That means that considering that they are already generated
it's bad practice having duplicates, so please don't just blindly insert meta tags for the pleasure of doing that.

Here's the list of automatically generated meta tags:

    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="theme-color" content={color indicated by the app.json manifest}/></head>
    <meta name="description" content={description indicated by the app.json manifest}>