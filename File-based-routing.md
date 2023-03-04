While being a frontend tool, RapydFramework has some reserved filenames to allow basic file-routing features.

## Layouts
You can create a "@layout.pyml" to make a folder-wide layout. You can then use the "layout" keyword to 
inside the layout to tell the template where to conceal the other pages code.

E.G:

The "@layout.pyml" content:

    html(lang="en"):
    	head:
    		link(rel="stylesheet", src="/styles/index.sass")
    		script(src="/scripts/main.pyj")
		title:
    			"Document"

    	body:
    		layout

The "app.pyml" content:

    p:
	    "hello world"

The output of "app.pyml":

    html(lang="en"):
    	head:
    		link(rel="stylesheet", src="/styles/index.sass")
    		script(src="/scripts/main.pyj")
		title:
    			"Document"

    	body:
            p:
	            "hello world"

### Notes about layouts:
- If you don't include the layout function, the raw content of the layout is just going to be pasted
without preserving the original content (no type checking)
- The layout isn't recursive. It's going to apply only in its directory, not in the subdirectories

## Errors

TBA. It's suggested not to create a "@error.pyml" file, as it could be reserved in the feature.

