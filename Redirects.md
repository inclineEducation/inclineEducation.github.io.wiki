# THIS PAGE IS NO LONGER RELEVANT - OLD NETLIFY REDIRECTS INFO

# Redirects and rewrites
This page copied from [netlify docs](https://docs.netlify.com/routing/redirects/)
  
## Syntax for the _redirects file  
In the `_redirects` file, each redirect rule must be listed on a separate line, with the original path followed by the new path or URL. Any line beginning with `#` will be ignored as a comment.  
  
Here is an example:  
```
# Redirects from what the browser requests to what we serve
/home              /
/blog/my-post.php  /blog/my-post
/news              /blog
/cuties            https://www.petsofnetlify.com
```
You can customize and alter the redirect behavior by adding options to the end of each line.  
More information on Netlify docs: [redirect options](https://docs.netlify.com/routing/redirects/redirect-options) and [rewrites and proxies](https://docs.netlify.com/routing/redirects/rewrites-proxies)  
  
## Rule processing order  
The Netlify redirects engine will process the first matching rule it finds, reading from top to bottom. Rules in the `_redirects` file are always processed first, followed by rules in the Netlify configuration file.  
  
The following example uses `_redirects` file syntax:  
```
# This rule will trigger at /blog/my-old-title
/blog/my-old-title   /blog/my-new-title

# This rule will never trigger because the previous rule triggers first
/blog/my-old-title   /blog/an-even-better-title
```

[See Here](https://docs.netlify.com/routing/redirects/)