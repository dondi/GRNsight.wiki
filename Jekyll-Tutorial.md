The purpose of this tutorial is threefold:
1. To make sure you have everything you need to run Jekyll
2. To introduce you to the syntax and weirdness of Jekyll by running you through creating a simple site in Jekyll
3. To explain how Jekyll works with github, and what this means for GRNsight. 

Let's begin! 

## Part One: Getting Jekyll

You can't do anything until you have jekyll on your machine. In order to install Jekyll, you need ruby and rubygems! Specifically ruby version 2.0.0 or higher. To get the latest version of ruby, you need homebrew! I'm going to assume you don't have homebrew, so if you have it, just skip this part. However, I suggest you go over it anyways, just to get the latest version of everything you'll need. Onwards we go!

As an aside before we get started, you may need to run the terminal commands with sudo. Some of them required it for me, but some didn't. If in doubt, use sudo!

Now to the tutorial.

### Getting Homebrew:

Homebrew is lovely and you should definitely have it. Now if you go to the homebrew site to install it, you'll notice they give you a ruby command. If you already have ruby (macs come with it standard as long as you have xcode I'm pretty sure), then you can just run the command 
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
in the terminal. If you're on a windows machine, you'll need to go through some extra steps, but we'll just assume that you're not for now.

### Updating Ruby:

Alright, so you've got homebrew! Now just run the command 
    brew install ruby
and you'll automatically download the latest version of ruby! Yay!

### Getting RubyGems:

Alright, so you've got ruby, now you need rubyGems! Download the file rubygems-2.4.8.zip from [here](https://rubygems.org/pages/download) and extract it. Unzip it, then go your snazzy terminal and cd into the directory that you unzipped it to. Run the command
    ruby setup.rb
and you're good!

### The Main Event: Jekyll!

So you've got all the prerequisites and now you're finally ready for to get Jekyll. Well, it's super easy! Just run this command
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
![](https://gm1.ggpht.com/G_ngExCsKGsWlF22_nkGQC_4DGQzIqoPDlAHiHSIWFsJEtl371Y_yyBX-9xdGWrAVKwUSQGcJuWX1OgDgsIpy-5Ey8afBeDhsBhcGYWZKPsYJtJfYL6dhjzOUP4bl3OqvJG-dD9paclH6vVR3nYJo-AGZGUDsl9TE5dek8CxGjKTy9GavlqiPK7ap1cpGTU7VwTSxwmF5PnmatjzmsVObLpY2HogHiX0r4S42dATniuq0tyEUbmvvchOyFvFngAlE0sE5I7jgOAAGlUAx5NU1yCdyfiAoXNnY8WzJcTgg-PgTnGRf82E-VLfFsk3Xed_iOKdSE1KYzHwuPuKCVcnQJWxj_SZg0oHwNo4E9RzNmMP9ACKpm-rgJ1gMVtD83O8FcXa7wCVJK9dsnHgAZoYapM5zHA2fXfoq6HnNfCuUFcW53wpzLR5oc5zuh8QDLABwNngVdLXTbD70HqHG2lIpERWBd7xtlv4flUTSMGw0M-4KVKNVZ1f1EYsEtemUpWmS3_gp3VU7wU4GPq8gvkMwzOcj9l9Ii1y8rDSeDc-OJU_T6exU4k88PJduJmcz9xAp_-nYNM-mZl1p6c3GhbgEpHt1kZzoYdKAe5t0G5bPusWYrWnmowAPVJJpvz9CPM6EQyVd1I30lfHtNV74M4j1UT-pFX6ng=w800-h420-l75-ft)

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