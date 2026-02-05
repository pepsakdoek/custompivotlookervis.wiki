# Background

It started off with the default looker studio pivot not being able to support "Show measures as rows"

So I thought me and AI can write it. Many hours later, a lot of frustrations, I finally got my manifest to load.

## Step 1

You have to have a credit / debit card linked to the GCP console. Then you have to create a PUBLIC bucket. allUsers should have read rights (don't give them write rights!). I found it easier to just do bucket level access management, but you can probably do fine grain too.

Give allUsers the permission: `Environment and Storage Object Viewer`

Then you must open the terminal (in cloud console is easiest) and edit the CORS for the bucket:

first save a small json file that looks like this:
```
[
  {
    "origin": ["https://lookerstudio.google.com", "https://datastudio.google.com"],
    "method": ["GET", "OPTIONS", "HEAD"],
    "responseHeader": ["Content-Type"],
    "maxAgeSeconds": 3600
  }
]
```

Then run `gcloud auth login` (and copy and paste the code that the website gives you back in the terminal)

Then run `gsutil cors set cors.json gs://<<yourbucketpath>>`

## Links

https://codelabs.developers.google.com/codelabs/community-visualization/ This seems to be the first sort of definitive source. I'm following it now.

## Structure

manifest.json
This file is the file that points to all your other file and the only one that specifically need to be there.

I called mine viz.json (config file - sort of the UI layout)
and then viz.js (the script file)
and you can have a .css file too.

After many hours I got a manifest to read, and successfully load 'something' into a dashboard. But it failed to actually show things, and I believe it's because dscc javascript library used to be allowed to just be imported, and now it seems you have to 'provide it yourself' (download it) and the codelab recommend you run a bash script to essentially insert the code into. (???!!)  I would probably recommend if you have decent file editor to just insert the library, and then just codefold it. 

EDIT: Some time later, when I was into the 4 different layouts of pivoting where it was difficult for the AI's to work with, I split it into separate files. I still think it's bad, and looker should just allow importing multiple files in your manifest. Anyway, I am a bit frustrated with choices Google / looker studio has made.

### Linux/Mac OS concatenation script

     cat dscc.min.js > viz-codelab.js
     echo >> viz-codelab.js
     cat viz-codelab-src.js >> viz-codelab.js

### Windows concatenation script

     del viz-codelab.js
     type nul > viz-codelab.js
     type dscc.min.js >> viz-codelab.js
     echo.>> viz-codelab.js
     type viz-codelab-src.js >> viz-codelab.js


## Further in the codelab

This is the example manifest they give in the codelab. They use gs:// links, and I found that using the https:// links that the bucket gives when you click on the file worked better / more reliable. I'll update this if I get the whole thing to work. I wish I knew which of these fields have to have *Valid* entries in it, or if its just a string. But I'm not going to go on testing it.

    {
        "name": "Community Visualization",
        "logoUrl": "https://raw.githubusercontent.com/googledatastudio/community-visualizations/master/docs/codelab/img/table-chart.png",
        "organization": "Looker Studio Codelab",
        "organizationUrl": "https://url",
        "termsOfServiceUrl": "https://url",
        "supportUrl": "https://url",
        "packageUrl": "https://url",
        "privacyPolicyUrl": "https://url",
        "description": "Community Visualization Codelab",
        "devMode": true,
        "components": [
            {
                "id": "tableChart",
                "name": "Table",
                "iconUrl": "https://raw.githubusercontent.com/googledatastudio/community-visualizations/master/docs/codelab/img/table-chart.png",
                "description": "A simple table chart.",
                "resource": {
                    "js": "gs://MY_GOOGLE_CLOUD_STORAGE_BUCKET/viz-codelab.js",
                    "config": "gs://MY_GOOGLE_CLOUD_STORAGE_BUCKET/viz-codelab.json",
                    "css": "gs://MY_GOOGLE_CLOUD_STORAGE_BUCKET/viz-codelab.css"
                }
            }
        ]
    }

## Step 2

I highly recommend getting something VERY basical running first. A table etc. (5c686c1a13527cb7c2f1eec88f232023781021df code branch in this repo).
