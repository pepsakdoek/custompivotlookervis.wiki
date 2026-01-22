# Background

It started off with the default looker studio pivot not being able to support "Show measures as rows"

So I thought me and AI can write it. Many hours later, a lot of frustrations, I finally got my manifest to load.

## Step 1

You have to have a credit / debit card linked to the GCP console. Then you have to create a PUBLIC bucket. allUsers should have read rights (don't give them write rights!). I found it easier to just do bucket level access management, but you can probably do fine grain too.

## Links

https://codelabs.developers.google.com/codelabs/community-visualization/ This seems to be the first sort of definitive source. I'm following it now.

## Structure

manifest.json
This file is the file that points to all your other file and the only one that specifically need to be there.

I called mine viz.json (config file - sort of the UI layout)
and then viz.js (the script file)
and you can have a .css file too.

After many hours I got a manifest to read, and successfully load 'something' into a dashboard. But it failed to actually show things, and I believe it's because dscc javascript library used to be allowed to just be imported, and now it seems you have to 'provide it yourself' (download it) and the codelab recommend you run a bash script to essentially insert the code into. (???!!)  I would probably recommend if you have decent file editor to just insert the library, and then just codefold it. 

### Linux/Mac OS concatenation script

     cat dscc.min.js > viz-codelab.js`
     echo >> viz-codelab.js`
     cat viz-codelab-src.js >> viz-codelab.js`

### Windows concatenation script

     del viz-codelab.js
     type nul > viz-codelab.js
     type dscc.min.js >> viz-codelab.js
     echo.>> viz-codelab.js
     type viz-codelab-src.js >> viz-codelab.js