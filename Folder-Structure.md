## public/

This folder has assets that are specified by manifest to make extension work


## src/

### components/

has generic primitive components

- typography/
- ui/ - stores all shadcn/ui components
- layouts/ - some basic layouts, but I would recommend just using tailwindcss to position elements

## content/

has functions that parse and format initial page content

## features/

contains general features, for example `router`, `fileDownload`, etc.

if you want to add some feature, create new folder here and keep all feature related code in there

## lib/ 

utility functions (cn to combine class name and some other thigs that probably should have been built in js)

## pages/

pages that are composed from `features/` and `components/`

### content/ and content/pages

pages that replace(or add) content on page using content script.

### popup/

popup related pages(Popup, PopupFallback)