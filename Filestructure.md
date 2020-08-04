# file structure and asset locations

```
\ -> homepage and main webpage files
├───admin -> inclineAdmin pages
│   ├───api -> API calls
│   ├───blogcms -> Blog content management code
│   └───components -> inclineAdmin components
├───blog
│   ├───i
│   │   ├───1 -> assets for blog #1 (actually 0, because numbering was screwed up in ye early days of inclineBlog)
│   │   ├───2 -> assets for blog #2 (actually 1, because numbering was screwed up in ye early days of inclineBlog)
│   │   ├───3 -> assets for blog #3
│   │   ├───4 -> assets for blog #4
│   │   └───etc ...
│   └───p
│       └───css -> css and custom classes for blog pages
├───components -> reused php and html components
├───css -> main css
├───documents -> documents for quick download and viewing
├───essentials -> IEssentials (WIP)
├───events -> Events pages
├───fonts -> fonts... duh
├───images
│   ├───advisors -> advisor images
│   │   └───300_80 -> 300x300, 80% quality jpgs
│   ├───blog -> old blog resources
│   ├───brand_space -> brand space resources (logos, banners, etc)
│   ├───color -> color, gradients, background resources
│   ├───event -> pictures of events
│   │   └───[event]
│   │       └───[%downsize]
│   ├───icons -> icons
│   ├───misc -> other less website related assets
│   │   ├───email -> email assets
│   │   └───memes -> fun pictures of fun people
│   ├───partners -> partner and sponsor logos and assets
│   ├───people -> external (not team or advisor) people photos
│   │   ├───300_80 -> 300x300, 80% quality jpgs
│   │   └───original -> original quality (may be cropped) images
│   └───team -> team photos
│       ├───300_80 -> 300x300, 80% quality jpgs
│       └───original -> original quality (may be cropped) images
├───js -> main javascript files
├───misc -> misc stuff that will not be linked to anywhere (variables and the like)
│   └───forms -> any forms that are made... not likely to ever be made though
├───panels -> panels page or something, to be expanded on
├───scss -> main scss, not really useful anymore unless we start compiling scss
├───src -> some stufffor backend magic and wizardry (nothing working yet) 
├───tests -> tests
├───updates -> react scripts
└───vendor -> php libraries (composer)
```