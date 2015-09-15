The purpose of this tutorial is threefold:  
1. To make sure you have everything you need to run Jekyll.  
2. To introduce you to the syntax and weirdness of Jekyll by running you through creating a simple site in Jekyll.  
3. To explain how Jekyll works with github, and what this means for GRNsight.  

Let's begin! 

## Part One: Getting Jekyll

You can't do anything until you have jekyll on your machine. In order to install Jekyll, you need ruby and rubygems! Specifically ruby version 2.0.0 or higher. To get the latest version of ruby, you need homebrew! I'm going to assume you don't have homebrew, so if you have it, just skip this part. However, I suggest you go over it anyways, just to get the latest version of everything you'll need. Onwards we go!

As an aside before we get started, you may need to run the terminal commands with sudo. Some of them required it for me, but some didn't. If in doubt, use sudo!

Now to the tutorial.

### Getting Homebrew:

Homebrew is lovely and you should definitely have it. Now if you go to the homebrew site to install it, you'll notice they give you a ruby command. If you already have ruby (macs come with it standard as long as you have xcode I'm pretty sure), then you can just run the command:  
    
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

in the terminal. If you're on a windows machine, you'll need to go through some extra steps, but we'll just assume that you're not for now.

### Updating Ruby:

Alright, so you've got homebrew! Now just run the command: 
  
    brew install ruby

and you'll automatically download the latest version of ruby! Yay!

### Getting RubyGems:

Alright, so you've got ruby, now you need rubyGems! Download the file rubygems-2.4.8.zip from [here](https://rubygems.org/pages/download) and extract it. Unzip it, then go your snazzy terminal and cd into the directory that you unzipped it to. Run the command: 
 
    ruby setup.rb

and you're good!

### The Main Event: Jekyll!

So you've got all the prerequisites and now you're finally ready for to get Jekyll. Well, it's super easy! Just run this command:  

    gem install jekyll

and you have jekyll! Whew!

## Part Two: Getting Acquainted with Jekyll

Jekyll is here to make your coding life easy. There are only four things you need to make a snazzy website with Jekyll, and I'll walk you through making a super easy simple site in Jekyll so that you can get down the basics. 

First things first, decide a directory you want to keep your tutorial site in. I made a directory in my Documents directory called "jekylltut", but name it whatever you want. Now in this directory, you need four things to get yourself up and running (yes, the underscores are important!):
1. A _config.yml file
2. A folder called _includes
3. A folder called _layouts
4. An index.html file

Here's what your directory should look like after you get all those made. They can be empty for now:  
![](http://puu.sh/kct4d/e44c89badd.png)

The box in yellow is the important stuff. The stuff on the left is just the main directory and the absolute mess that I call my Documents folder.

Jekyll sees anything that begins with an underscore as a jekyll folder/file. That is, it will look at those folder and files specifically when rendering the static website.

So let's start at the top: _config.yml. 

### Making the Config File: 

The _config.yml is basically - well, a config file for jekyll. It's what tells jekyll what to do and what properties to have. For our basic website, let's set up our _config.yml like this (this configuration was initially taken from [here](http://code.tutsplus.com/tutorials/using-jekyll--cms-20956), and I edited it a bit since it was out of date):

**Dependencies**  
markdown:      rdiscount  
highlighter:      pygments  

**Permalinks**  
permalink:        pretty  

**Server**  
destination:      _gh_pages  
host:                127.0.0.1  
port:                 3000  
baseurl:              
encoding:         UTF-8  

So now that's a lot of random stuff right there, but it's all important, even if not necessarily right now. 

_markdown:_
rdiscount allows jekyll to convert markdown to html, so you can use .md files instead of .html files when making your site! Now that may not be convenient right now, but there's a high chance GRNsight will be moving to markdown, so it's good to have. You can read more about rdiscount [here](http://dafoster.net/projects/rdiscount/), though there's not much to the documentation. This will likely come into play later, so I'll research more about it then.

_highlighter:_
Pygments enables syntax highlighting of code on your webpage! That's pretty cool. There's some special formatting required to highlight syntax, and even though we won't use it now, it's still good to have. You can read more about pygments [here](http://jekyllrb.com/docs/templates/#code-snippet-highlighting).

_permalink:_
Permalink basically just changes how the links on the site look. This is important because it changes how the links on the static site are generated. When set to pretty, the setting will cause links to be formatted like this: [http://dondi.github.io/GRNsight/about/](http://dondi.github.io/GRNsight/about/) instead of [http://dondi.github.io/GRNsight/about.html](http://dondi.github.io/GRNsight/about.html). This will change how you'll need to do links on the page when linking between files, but we'll get more into that later.

_destination:_
Now we're getting into the good stuff. The destination setting specifies where your static site will be generated. I set mine to be the folder "_gh_pages" - Jekyll will automatically create this folder for you, so there is no need to create it yourself.

_host:_
The host should pretty much always be localhost. If you wanted to set it to something else, you could. 

_port:_
This is the port your testing site will be located on! What do I mean by testing site? Well, Jekyll allows you to preview your site live! The preview site, once you set it up, will be at host:port. So our preview site would be at localhost:3000. We'll get more into preview sites in a bit!

_baseurl:_
Oh boy, this one is important. This specifies the base URL where jekyll will generate the site. The base URL by default is set to the main site, so it's blank. For something like GRNsight, it would be /GRNsight instead of blank, becuase we don't want to load dondi.github.io, we want to load [dondi.github.io/GRNsight/](dondi.github.io/GRNsight/). I hope that makes sense. Either way, I love this thing and we'll be using it to death, because you're required to use this to make GRNsight work. And also, it makes linking between files extremely easy. 

_encoding:_
This just specifies the encoding type. UTF-8 for the win!


Now that I've rambled on about the config file for 20 minutes and you've got a config file set up however you want, I'm going to go out of order and move to the _layouts folder. The _layouts and _includes folders are where the magic happens, and it all starts in _layouts.


_Layouts and Includes:_

When you make a website, you have your usual collection of things you add, right? You add your `<!doctype html>` and your `<html>` and your `<head>` and your `<body>`. Then you put in all your content. Well prepare to have your mind blown, because Jekyll will change the way you have coded HTML all your life... sort of. 

Let's make a file in here and call it default.html. 

![](http://puu.sh/kcBlF/d451219fe8.png)

Open up this file and add in the usual:

    <!doctype html>
    <html>
    </html>

NOW STOP HERE. The jekyll magic begins now!
Where you would usually put the `<head>`, put this instead:

    {% include head.html %}

Looks weird, right? Well, this is referring to a file that we're going to make in the _includes folder, called head.html! That file will contain the head section for all of the pages that use this layout! Cool, huh?

So now that the head is taken care of, let's make the body as per usual, except we're going to add one teeny tiny little new thing. 

    <body>
    {{ content }}
    </body>

Content is going to be the unique content for each page. We make this in the html files for each individual page - that is, for example, in the index.html file we created. We'll get to that later though.

That's all you need for now! Here's what my default.html file looked like after doing that:

![](http://puu.sh/kcBqg/44ad1a4e80.png)

Now you may notice something weird about the spacing. When Jekyll creates the static files, the includes and content are injected exactly as you've created them. Now, that may not make a whole lot of sense now, but you'll see what I mean later. Basically, I space it that way so that the spacing of the html of the static site isn't weird. 

Now to make our include file for head.html! Go to the _includes folder and make a file called "head.html".

![](http://puu.sh/kcDrv/e9df05ccb9.png)