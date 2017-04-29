The FairbanksHackathon website is hosted on [Github's static website hosting platform](https://pages.github.com/) and is built using [hugo](https://gohugo.io) static site website framework and generator.

* [High level overview](#high-level-overview)
* [Hacking on content](#hacking-on-content)
* [Easy button editing](#easy-button-editing)

## high level overview

The high level steps to hacking on content locally:

* [Install Hugo](https://gohugo.io/overview/installing/)
* [Clone](https://help.github.com/articles/cloning-a-repository/) the [FairbanksHackathon](https://github.com/FairbanksHackathon/fairbankshackathon.github.io) website repository
* Navigate to the repo and launch a local Hugo server
  * `hugo server`
  * Open your browser to: [http://localhost:1313/](http://localhost:1313/)
* Start [hacking on content](#hacking-on-content) and see your changes rendered live on your local branch and learn how hugo works.

When you are ready to contribute follow the [Github Flow](https://guides.github.com/introduction/flow/) process. 
* fork the website to your own github
* [clone](https://help.github.com/articles/cloning-a-repository/) locally to your machine
* create a new branch
* make changes and review them with your local hugo server
* commit your changes
* push changes up to your github
* create a [Pull Request](https://help.github.com/articles/about-pull-requests/)

## hacking on content

All the key content pages in FairbanksHackathon is written using [Markdown](https://guides.github.com/features/mastering-markdown/).  The content lives in the top level `content` directory hides all the key bits for the banner, content cards, event information, and other content sections.  

The general structure looks like:
```
content/
├── banner
│   └── intro-to-fbxhax.md
├── card
│   ├── connect.md
│   ├── meta.md
│   └── partners.md
├── event
│   └── 2017-04-raspberryjam.md
└── project
    └── fruity-dream-booth.md
```

## easy button editing

GitHub website offers a very powerful interface to all of key collaboration tools for forking, branching, and even editing of code.  See their [hello world](https://guides.github.com/activities/hello-world/) example and know you can do the same thing with the FairbanksHackathon website content.

If you see [website content](https://github.com/FairbanksHackathon/fairbankshackathon.github.io/tree/hugo/content) you want to do a fix or improvement to this can be all done in the Github website GUI.  

* Find the [content page](https://github.com/FairbanksHackathon/fairbankshackathon.github.io/tree/hugo/content) you want to modify
* Click the edit icon (the pencil)
  * This will automatically create a fork of project
* Make your change
* Propose the changes 
  * This action creates a Pull Request for your changes